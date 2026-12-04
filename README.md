# Checkmk TAA: n8n workflow for Jira

An n8n workflow that answers **new** Jira Service Management tickets as a Checkmk consultant.
It reads the ticket and the customer's attachments, loads the matching skills from the skills
repository, has a model write the reply, checks it, and posts it to the ticket, publicly or as
an internal comment.

The skills and their reply rules live in a separate repository,
[`cmkcmkc/checkmk-troubleshoot-auto-assist`](https://github.com/cmkcmkc/checkmk-troubleshoot-auto-assist).
This workflow reads that repository's `dist/skills_bundle.json` at a tag (`SKILLS_REF`); change
the skills there, not here.

```
checkmk-taa-n8n/
├── checkmk-taa-n8n.json   ← the workflow; import it in n8n with Workflows → Import from file
└── README.md
```

The workflow file holds only references to n8n credentials (their IDs and names), no secrets.
After importing, select your own credentials in the nodes listed under *Credentials*.

## Setup

The workflow answers **new tickets only**: one reply per ticket. Later comments from the customer are not answered.

**Flow:** Jira Automation → Config → Wait for Attachments → Get Issue → Normalize Ticket → Should Reply? → Fetch Skills Bundle → Build Router Prompt → Skill Router → Plan Attachments → Has Attachments? → Download Attachment → Read Attachments → Assemble Skill Context → Write Reply → Format Reply → Post Comment? → Post Reply → Add Labels.

**Config node.** Every setting of the workflow is here; a note next to the node lists the same values.

| Field | Values | Meaning |
|---|---|---|
| `issueKey` | expression, do not change | `{{ $json.body?.key \|\| ($json.body ? '' : 'SUP-30935') }}`: the issue from the Jira Automation body `key`; **Manual Test** uses `SUP-30935` (change the test issue here). **Get Issue** reads it with `{{ $('Config').first().json.issueKey }}` |
| `isManual` | expression, do not change | `true` when started by **Manual Test**: no waiting |
| `JIRA_BASE_URL` | URL | Your Jira base URL |
| `GITHUB_OWNER`, `GITHUB_REPO` | text | The skills repository |
| `SKILLS_REF` | tag, branch or commit | Which version of the skills: a tag for production, `main` for testing |
| `SKILLS_BUNDLE_PATH` | path | `dist/skills_bundle.json`; do not change |
| `COMMENT_MODE` | `servicedesk` / any other value, e.g. `plain` | `servicedesk`: Jira Service Management API (`/rest/servicedeskapi/request/{key}/comment`), public or internal comments. Other: plain Jira API (`/rest/api/2/issue/{key}/comment`), public comments only; with `REPLY_PUBLICLY = false` nothing is posted |
| `REPLY_PUBLICLY` | `true` / `false` | `true`: the reply is a public comment for the customer. `false`: an internal comment, for an agent to review and send |
| `PUBLIC_REPLY_LABEL` | label, no spaces | Added after a public reply. Default `taa-replied-publicly` |
| `HANDOFF_LABEL` | label, no spaces | Added when an agent must reply: an internal reply, a model handoff or a failed check. Default `taa-needs-agent` |
| `ALWAYS_SKILLS` | skill names, comma-separated | Loaded for every ticket. Default `cmk-consultant-reply,cmk-diagnostics-request,cmk-data-gathering,cmk-attachments,cmk-version-lifecycle` |
| `MAX_SKILLS` | `0`, `1`, `2`, ... | Topic skills the router may add. Default `3` |
| `MAX_CONTEXT_CHARS` | number | Limit on skill text in one prompt. Default `300000`; lower it for models with a small context window |
| `WAIT_MINUTES` | `0`, `1`, `2`, ... | Minutes to wait after the ticket is created, so files added in a first comment are included. `0` = no wait. Manual Test never waits |
| `MAX_ATTACHMENT_MB` | `0`, `1`, ... | Larger files are not downloaded. `0` = download nothing. Default `50` |
| `MAX_IMAGES` | `0`, `1`, ... | Images shown to the model. `0` = none. Default `8` |
| `MAX_COMMENTS` | `all` / `0` / `1` / `2` / ... | The reporter's comments the model sees, oldest first. `all` (or empty) = every one; `0` = the description only. Agents' comments are never included. When comments are left out, the model is told how many |

**Reply and labels.** **Format Reply** checks the reply, converts it for Jira and outputs `postComment` (post a comment or not), `labels` (which labels to add) and `problems` (why nothing was posted). **Post Comment?** checks `postComment`: if true, **Post Reply** and then **Add Labels**; if false, straight to **Add Labels**. Add Labels always runs, so every processed ticket gets a label.

| Reply | `REPLY_PUBLICLY = true` | `REPLY_PUBLICLY = false` |
|---|---|---|
| Passes its checks | Public comment; labels `taa-replied-publicly`, `taa-skills-<hash>` | Internal comment; labels `taa-needs-agent`, `taa-skills-<hash>` |
| Model hands off (`NO_REPLY`) or a check fails | No comment; label `taa-needs-agent` | No comment; label `taa-needs-agent` |

To test, set `REPLY_PUBLICLY = false`: replies arrive as internal comments. Remove the labels from a ticket to run it again.

**No n8n server settings are needed.** **Read Attachments** unpacks archives with its own code, so the workflow runs on an n8n instance where you can only edit workflows and credentials.

**Credentials**

| Node | Credential |
|---|---|
| Jira Automation | n8n *Header Auth* credential: a header name and a long random value, the same as in the Automation rule |
| Get Issue | Jira Server/DC PAT |
| Download Attachment, Post Reply, Add Labels | HTTP Bearer Auth with a Jira PAT (the bot account; it must be an agent on the service desk) |
| Fetch Skills Bundle | n8n *GitHub API* credential with a fine-grained token: read-only *Contents* on the skills repo |
| Vertex Router Model, Vertex Answer Model | The credential of the LLM vendor you chose for each node |

The n8n host must be able to reach `api.github.com`. If it cannot, mirror the repo to GCS or an internal Git server and change only the URL in **Fetch Skills Bundle**.

**Models.** Both models are set in their own nodes and can be switched independently. Use a small, fast model for the router and the strongest available model that reads images for the answer. **Write Reply** is an AI Agent node without tools: it makes one model call and passes every image on its input to the model. See *Switching models*.

**Trigger: a Jira Automation rule.** In the SUP project, create a rule:

1. Trigger: *Issue created*.
2. Action: *Send web request*.
   - URL: the production URL of the **Jira Automation** node.
   - HTTP method: `POST`.
   - Headers: the header name and value from the n8n Header Auth credential.
   - Web request body: *Custom data*, `{"key": "{{issue.key}}"}`. Config reads `body.key`.
3. Activate the workflow in n8n, then enable the rule.

**Manual Test** starts the workflow with the test issue in `issueKey`; connect it to **Config**.

## What the model sees

- The ticket description, and the reporter's comments as set by `MAX_COMMENTS` (with `WAIT_MINUTES`, often comments that only attach files). If comments are left out, the model is told how many, and asks for data without implying the customer did not send it.
- The reporter's attachments, all of them, whatever `MAX_COMMENTS` is: Jira lists attachments per issue, not per comment.
  - PNG, JPEG and WebP images are passed to the model as images.
  - Text files, in UTF-8 or UTF-16, go into the prompt. Long files are cut to their start, their lines that mention errors or warnings, and their end.
  - Archives (.tar.gz, .tgz, .tar, .gz, .zip, and archives inside them) show their file list, and the most useful text files in them are read: logs first, then files about versions, status and errors. Only the first 200 MB of an archive's unpacked content is read; the model is told when the list is incomplete.
  - Two archives are told apart by file name. A crash report (`Checkmk_Crash*.tar.gz`) contains `crash.info`, which is read first. A support diagnostics dump has `sddump` in its name (customers may rename it, so `sddump` is matched anywhere in the name, in any case). With the GUI's default ticks it also holds the latest crash report of each type, nested under `var/check_mk/crashes/`. Its `file_size.csv`, the list of every file in the site, is shown as a digest: the files and folders in `tmp/`, the files under `local/`, the most recently changed files under `etc/`, and the largest files.
  - PDFs, other image formats, binaries, .xz/.bz2/.7z/.rar archives and files above `MAX_ATTACHMENT_MB` are listed by name, marked as not readable. The model never asks for them again.

Nothing else goes in: no internal comments, no attachments added by agents, no other issues and no ticket history.

## Problem statement before the support diagnostics dump

A support diagnostics dump is analyzed only against a clear problem statement. The **Skill Router** checks the title, description and the reporter's comments for what happens, where and in which environment, since when, how to reproduce it and what was expected. If the statement is not clear and an sddump is attached, **Plan Attachments** does not download the dump, and the reply confirms that we received it and asks only for the missing parts of the problem statement, with no other data request. If the router returns no verdict, the statement counts as clear. The same rule is in `cmk-diagnostics-request`, so it also applies outside n8n.

## Duplicate protection and handoff

- A ticket that already has `PUBLIC_REPLY_LABEL` or `HANDOFF_LABEL` is skipped.
- Before posting, **Format Reply** blocks a reply that is empty, looks like JSON, mentions another ticket number, refers to other customers or internal notes, or promises a next step (escalation to the development team, "once we have ..."). Nothing is posted and the ticket gets `HANDOFF_LABEL`.
- When the model cannot answer correctly without content it cannot see, such as a PDF, it answers `NO_REPLY`. Then nothing is posted and the ticket gets `HANDOFF_LABEL`, so an agent picks it up.

## How skills are loaded

Most models do not understand skill folders, so the workflow reproduces progressive disclosure in two steps:

1. **Router.** The skills in `ALWAYS_SKILLS` (the reply rules with their examples, the dump and data-request policy, the data-gathering commands, attachment handling and version lifecycle) are always loaded. The router model sees only the name and description of the other skills and picks up to `MAX_SKILLS` topic skills. Use a cheap, fast model here.
2. **Answer.** The reply rules go first in the answer model's system prompt, once. Then come the full `SKILL.md` of the topic skills and the always-loaded skills, each without its copy of the rules, plus any files that SKILL.md mentions by path or file name.

The router chooses by each skill's `description`, so how well it picks depends on the descriptions in the skills repository.

Scripts inside skills (`.py`, `.sh`) are not executed. The bundle lists them, and the model is told not to mention them.

## Switching models

- The router model sees only each skill's name and description; the answer model gets the
  selected skills. Both are set in their own nodes and can be switched independently, to any
  vendor n8n supports. The skills stay the same.
- The workflow takes the reply rules from `cmk-consultant-reply` in the bundle (the same text
  as `dist/system_prompt.md`) and puts them first in the answer model's system prompt; the
  selected skills follow.
- Set `MAX_CONTEXT_CHARS` to fit the answer model's context window, and use an answer model
  that reads images: screenshots reach it as images.
- Gemini 3 models: keep the temperature at 1, as Google recommends. Other models: use a low
  temperature (0 to 0.3) for the answer model, and 0 for the router.
- Before a new model answers customers, run it with `REPLY_PUBLICLY = false` against a few test
  tickets and check its replies with the checklist in the skills repository's README
  (*Checking a model's replies*).

## Updating the skills version

The skills are versioned with tags in the skills repository (its README, *Updating skills*, has
the steps). To use a new version, set `SKILLS_REF` in **Config** to the new tag. If the tag was
moved rather than created, nothing needs to change here: the next run reads the new commit.

## Trace a reply to its skills

Every processed ticket gets the label `taa-skills-<hash>`, where `<hash>` is the
`content_hash` of the skills bundle that wrote the reply. The same hash always means the same
skills. To find the commit and tag for a hash, run this in a clone of the skills repository:

```bash
git fetch --tags --force
{ echo "DATE COMMIT CONTENT_HASH TAGS"; for c in $(git rev-list --all); do echo "$(git log -1 --format='%ad %h' --date=short $c) $(git show $c:dist/skills_bundle.json 2>/dev/null | grep -m1 -o '"content_hash": *"[^"]*"' | cut -d'"' -f4) $(git tag --points-at $c | paste -sd, -)"; done; } | column -t
```

Find the row with the label's hash; its commit holds the skills that wrote the reply.

## Later stages

- **Follow-up comments.** Answer later customer comments with a second rule on *Issue commented*. The workflow then also needs public-comment filtering and a check that the bot never answers itself.
- **PDFs.** Extract their text, for example with n8n's *Extract from File* node, and add it to **Read Attachments**.
- **Quality loop.** Have agents rate posted replies, for example with a label `ai-reply-good` or `ai-reply-bad`, and review the bad ones alongside the recorded skills hash to see which skill needs work.
