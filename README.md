# Checkmk TAA: n8n workflow for Jira

An n8n workflow that answers **new** Jira Service Management tickets as a Checkmk consultant.
It reads the ticket and the customer's attachments, loads the matching skills from the skills
repository, has a model write the reply, checks it, and posts it to the ticket, publicly or as
an internal comment. When something in the ticket did not reach the model, or was cut, it
also posts an internal note that says what and why. When no werk explains the problem, the
note can also point Checkmk support to places in Checkmk's source code (see *Code*).

The skills and their reply rules live in a separate repository,
[`cmkcmkc/checkmk-troubleshoot-auto-assist`](https://github.com/cmkcmkc/checkmk-troubleshoot-auto-assist).
This workflow reads that repository's `dist/skills_bundle.json` at a tag (`SKILLS_REF`); change
the skills there, not here. The same repository gives chat users the skill
`checkmk-troubleshoot-auto-assist`, to import into Claude, ChatGPT, Gemini or a self-hosted
LLM: see *Skills: one repository, two uses*.

```
checkmk-taa-n8n/
├── checkmk-taa-n8n.json   ← the workflow; import it in n8n with Workflows → Import from file
└── README.md
```

The workflow file holds only references to n8n credentials (their IDs and names), no secrets.
After importing, select your own credentials in the nodes listed under *Credentials*.

## Skills: one repository, two uses

The skills repository builds two outputs from the same source on every change. Both carry the
same reply rules, topics and `content_hash`:

| | This workflow | Chat users |
|---|---|---|
| File | `dist/skills_bundle.json`, read at `SKILLS_REF` on every run | `checkmk-troubleshoot-auto-assist.zip` (one skill), or `checkmk-troubleshoot-auto-assist.md` with `system_prompt.md`, downloaded at the same tag |
| Where | n8n | Claude, ChatGPT, Gemini, a self-hosted LLM: imported once per release |
| Reply rules | First in the system prompt, always | In the skill's SKILL.md, used whenever the skill is |
| Topics | The router picks up to `MAX_SKILLS` by description | The model picks them from the topic list in SKILL.md |
| Skills for every ticket | `always_skills` from the bundle (`package.yml` in the skills repository) | The same list |
| How a request arrives | Stated by **Assemble Skill Context** (*How this request reaches you*): a Jira ticket, attachments as excerpts, `NO_REPLY` | The person chatting: the customer, or an engineer who pastes a ticket |
| Questions before troubleshooting | None before the reply: the ticket form gives version, edition and platform. The reply asks for the rest it lacks, such as what exactly the customer observes, since when and what changed (reply rule 2) | `INTAKE.md` (chat only): the model asks for the version to the patch level, edition, product, platform, the problem statement and the rest it lacks |
| Data requested per reply | Every relevant item at once: the customer answers later (reply rule 5; **Assemble Skill Context** says so) | At most two per reply in a live chat; every relevant item at once in a reply to a pasted ticket |
| No source answers | The model writes no reply but `NO_REPLY` and a note for the agent: each part of the request answered or unknown, the evidence, a draft reply (reply rule 6). The note goes into the internal note; the ticket gets `taa-needs-agent` and `taa-skills-<hash>` | The hand-off goes to the engineer; a customer is told plainly what the model cannot answer |
| Reply language | English, whatever language the customer writes in (the reply rules and **Assemble Skill Context** say so; **Format Reply** does not post a reply in another language) | English, whatever language anyone writes in: replies to the customer, also in a live chat, and answers to the support engineer |
| Werks | **Find Werks** downloads Checkmk's werk list and finds candidates: from the customer's major version on, for their edition and product, each with the version that brings the fix; **Pick References** keeps those that fit (see *Werks*, *References*) | The model looks them up on werks.checkmk.com with the app's web access, by the same filters; it asks for any it lacks. Without web access it cites none and still troubleshoots; asked whether a fix exists, it gives the person the werks.checkmk.com steps |
| KB links | **Find KB** reads the live Checkmk Knowledge Base and finds candidate sections, each link checked in the run; **Pick References** keeps those that fit; **Format Reply** refuses a reply with any other KB link (see *KB*) | The model links only a KB page it opened, a section anchor only from that page's table of contents; without web access, no KB link |
| Docs links | **Find Docs** reads the search index of the latest User Guide and finds candidate pages and sections, each link checked in the run; **Pick References** keeps those that fit; **Format Reply** refuses a reply with any other docs link (see *Docs*) | The model links only a page of the latest User Guide it opened, a section anchor only from that page's table of contents; without web access, only the support diagnostics guide and the version lifecycle overview that the skills write out |
| Catalog links | **Find Integrations** reads the live index of Checkmk's catalog of check plug-ins (checkmk.com/integrations) and opens the best-matching pages, each link checked in the run; **Pick References** keeps the page of the plug-in the request is about; **Format Reply** refuses a reply with any other checkmk.com/integrations link (see *Catalog*) | The model links only a catalog page it opened that shows "Check manual page of <name>"; without web access, no catalog link |
| Lifecycle status | **Find Code** reads the table of support periods on every run with a Checkmk version and gives the answer model the status of the customer's major version as `<lifecycle>`; not readable or unclear: none, and the internal note says so (see *Code*) | The model reads the same table with the app's web access; without it, no lifecycle notice |
| Source code | Only for Checkmk support, in the internal note: when Pick References kept no werk and the customer's major version is in active maintenance, **Find Code**, **Pick Code Files**, **Read Code** and **Pick Code** find up to two places at the newest patch release of that major version; **Format Reply** refuses a reply that links the source code (see *Code*) | Only for an engineer who pasted a ticket, after the reply and apart from it, with web access; never for a customer |
| Version | `SKILLS_REF`; label `taa-skills-<hash>` on the ticket | The downloaded release; the version line at the top of SKILL.md shows the hash |
| Update | Set `SKILLS_REF` to the new tag | Download the new zip, replace the skill |

So that both keep working:

- Change skill text only in the skills repository, and keep n8n out of it: chat users get the
  same text. Instructions only for this workflow belong in **Assemble Skill Context**.
- Change the list of skills for every ticket only in `package.yml` of the skills repository
  (its INTERNAL.md, *`always_skills`*), then tag a new version and set `SKILLS_REF`. Only for a
  test, a Config field `ALWAYS_SKILLS` (comma-separated skill names) overrides that list in
  this workflow; remove it after the test.
- Version with a `skills-v*` tag: this workflow reads the bundle at the tag, and chat users
  download the zip at the same tag. A release page is optional and made only by hand. Use a
  `draft-v*` tag to test this workflow first.
- Before a release, test both: this workflow with `REPLY_PUBLICLY = false` on a few test
  tickets, and the zip in one chat app (skills repository README, *Import the skill*).

**Check that the skills are used in n8n:**

1. The ticket has the label `taa-skills-<hash>`: the bundle with that `content_hash` was
   loaded.
2. In the execution, the output of **Assemble Skill Context**: `pickedSkills` lists the loaded
   skills (the router's topic skills first, then those for every ticket), `alwaysFrom` says
   where that list came from (`skills bundle always_skills`; `Config ALWAYS_SKILLS` during a test override), and
   `routerReason` says why the router picked its topics.
3. The internal note's *Skills* part lists skills that were picked but not loaded, and says so
   when no skill was loaded for every ticket.
4. If **Fetch Skills Bundle** fails, `SKILLS_REF` does not exist in the skills repository or
   the GitHub credential has no access.

**Check the chat skill:** import the zip of the same tag into a chat app (steps in the skills
repository README) and ask "Which skill and version do you use for Checkmk requests?". It
names `checkmk-troubleshoot-auto-assist` and a hash; the same hash as in a ticket's
`taa-skills-<hash>` label means the same skills as this workflow.

## Setup

The workflow answers **new tickets only**: one reply per ticket. Later comments from the customer are not answered.

**Flow:** Jira Automation → Config → Wait for Attachments → Get Issue → Normalize Ticket → Should Reply? → Route Ticket → Has Attachments? → Split Attachments → Download Attachment → Read Attachments → Fetch Skills Bundle → Build Router Prompt → Skill Router → four lookups side by side (Fetch Releases → Fetch Werks → Find Werks; Fetch KB → Find KB; Find Docs; Find Integrations) → Merge References → Build Pick Prompt → Pick References → Find Code → Search Code? → (only when it searches: Pick Code Files → Read Code → Pick Code) → Assemble Skill Context → Write Reply → Format Reply → Post Reply? → Post Reply → Post Note? → Post Note → Add Labels → Set Status? → (only after a public data request was posted: Get Transitions → Pick Transition → Set Status).

**Config node.** Every setting of the workflow is here; a note next to the node lists the same values.

| Field | Values | Meaning |
|---|---|---|
| `issueKey` | expression, do not change | `{{ $json.body?.key \|\| ($json.body ? '' : 'SUP-12345') }}`: the issue from the Jira Automation body `key`; **Manual Test** uses the issue key at the end of the expression (change the test issue there). **Get Issue** reads it with `{{ $('Config').first().json.issueKey }}` |
| `isManual` | expression, do not change | `true` when started by **Manual Test**: no waiting |
| `JIRA_BASE_URL` | URL | Your Jira base URL |
| `GITHUB_OWNER`, `GITHUB_REPO` | text | The skills repository |
| `SKILLS_REF` | tag, branch or commit | Which version of the skills: a `skills-v*` tag for production, a `draft-v*` tag, branch or `main` for testing |
| `SKILLS_BUNDLE_PATH` | path | `dist/skills_bundle.json`; do not change |
| `WERKS_URL` | URL, or empty | Checkmk's werk list, downloaded on every run: `https://download.checkmk.com/all_werks.json` (about 17 MB, updated daily). A mirror if n8n cannot reach download.checkmk.com. Empty = no werks: the model cites none. See *Werks* |
| `RELEASES_URL` | URL, or empty | Released Checkmk and appliance versions, read on every run: `https://download.checkmk.com/stable_downloads.json` (60 KB). Marks a fixing version that is not yet released. Empty or not readable: werks are still searched, without that mark. See *Werks* |
| `KB_URL` | URL, or empty | The Checkmk Knowledge Base, read on every run through the Confluence REST API, no login: `https://checkmk.atlassian.net/wiki/api/v2/spaces/9470121/pages?limit=250&status=current&body-format=atlas_doc_format` (about 250 pages, 5.5 MB). Empty = no KB links. See *KB* |
| `DOCS_URL` | URL, or empty | The Checkmk User Guide, in English, latest: `https://docs.checkmk.com/latest/en/`. **Find Docs** reads the docs' own search index on every run (`latest/lunr.index.en.js`, about 2 MB; also `master` for pages only the version in development has; `saas` instead for a Checkmk Cloud customer) and links only pages and sections it checked. Empty, or any other value: no docs links, and the internal note says so. See *Docs* |
| `INTEGRATIONS_URL` | URL, or empty | Checkmk's catalog of check plug-ins: `https://checkmk.com/integrations`. **Find Integrations** reads its index on every run (about 0.5 MB, about 2,400 pages) and links only pages it opened and checked. Empty, or any other value: no catalog links, and the internal note says so. See *Catalog* |
| `CODE_REPO` | `owner/name`, or empty | Checkmk's source code on GitHub: `Checkmk/checkmk`. Searched only when Pick References kept no werk and the customer's major version is in active maintenance; the places found go only into the internal note, never into the reply. Empty = no code search, and the internal note says so. See *Code* |
| `LIFECYCLE_URL` | URL, or empty | The table of support periods: `https://docs.checkmk.com/latest/en/cmk_versions.html#support_periods`, read on every run that has a Checkmk version. Gives the answer model the lifecycle status of the customer's major version, and decides whether the code is searched (only in active maintenance). Empty or not readable: no lifecycle notice and no code search; the internal note says so. See *Code* |
| `COMMENT_MODE` | `servicedesk` / any other value, e.g. `plain` | `servicedesk`: Jira Service Management API (`/rest/servicedeskapi/request/{key}/comment`), public or internal comments. Other: plain Jira API (`/rest/api/2/issue/{key}/comment`), public comments only; with `REPLY_PUBLICLY = false` nothing is posted, and the internal note never is |
| `REPLY_PUBLICLY` | `true` / `false` | `true`: the reply is a public comment for the customer. `false`: an internal comment, for an agent to review and send |
| `PUBLIC_REPLY_LABEL` | label, no spaces | Added after a public reply. Default `taa-replied-publicly` |
| `HANDOFF_LABEL` | label, no spaces | Added when an agent must act: an internal reply, a model handoff, a failed check, or a support diagnostics dump over `MAX_SDDUMP_MB` to review (then together with `PUBLIC_REPLY_LABEL`). Default `taa-needs-agent` |
| `MAX_SKILLS` | `0`, `1`, `2`, ... | Topic skills the router may add. Default `3` |
| `MAX_SKILL_CHARS` | number | Limit on the skills' text in one prompt; skills over it are not loaded. Default `300000`; lower it for models with a small context window |
| `WAIT_MINUTES` | `0`, `0.1`, `0.5`, `1`, ... | Minutes to wait after the ticket is created, so files added in a first comment are included (`0.1` = 6 seconds). `0` = no wait. Manual Test never waits |
| `MAX_ATTACHMENT_MB` | `0`, `1`, ... | Larger files are not downloaded. `0` = download nothing. Default `100`, Jira's upload limit: `GET /rest/api/2/attachment/meta` returns it as `uploadLimit` in bytes (104857600 = 100 MB) |
| `MAX_SDDUMP_MB` | `0`, `15`, `100`, ... | A support diagnostics dump larger than this (the uploaded file) is not read; a Checkmk support engineer reviews it. See *Support diagnostics dumps*. `0` = no dump is read; `100` (as `MAX_ATTACHMENT_MB`) = every dump is. Default `15` |
| `MAX_IMAGES` | `0`, `1`, ... | Images shown to the model. `0` = none. Default `8` |
| `MAX_COMMENTS` | `all` / `0` / `1` / `2` / ... | The reporter's comments the model sees, oldest first. `all` (or empty) = every one; `0` = the description only. Agents' comments are never included. When comments are left out, the model is told how many |
| `ROUTING_MODE` | `off` / `dry-run` / `on` | Routing by facts the workflow counts, never by the model. `off` (or empty): no routing, the flow as before. `dry-run`: the internal note says how each ticket would be routed; nothing changes. `on`: applied. See *Routing* |
| `ROUTING_RULES` | JSON list | The rules, checked from top to bottom; the first rule that matches decides; `"off": true` skips one. Default: a description under 200 characters with no attachment and no pasted evidence gets a public data request; everything else takes the current flow. See *Routing* |
| `PASTED_EVIDENCE_PATTERNS` | JSON list | `{ "name", "pattern" }`: regular expressions for evidence pasted as text, such as log lines, stack traces, JSON or configuration. `"off": true` skips one. See *Routing* |
| `ROUTE_PUBLIC_INSTRUCTION` | text, or empty | Added to the model's instructions for a ticket routed to a public data request: write a data request, no solution, and no `NO_REPLY`. Empty = nothing added. See *Routing* |
| `ROUTE_PUBLIC_STATUS` | status name, or empty | The status a ticket moves to after its public data request is posted, for example `Waiting for customer` (as Jira shows it; case ignored). Empty = the status stays. See *Routing* |

**Reply, note and labels.** **Format Reply** checks the reply, converts it for Jira and outputs `postReply` (post the reply or not), `postNote` (post the internal note or not, see *Internal note*), `labels` (which labels to add), `statusTarget` (the status to move the ticket to, or empty) and `problems` (why the reply was not posted). Then **Post Reply?** → **Post Reply** → **Post Note?** → **Post Note** → **Add Labels**; a false branch skips the next node. Add Labels always runs, so every processed ticket gets a label. Then **Set Status?** → **Get Transitions** → **Pick Transition** → **Set Status** move a ticket whose public data request was posted to `ROUTE_PUBLIC_STATUS` (see *Routing*).

| Reply | `REPLY_PUBLICLY = true` | `REPLY_PUBLICLY = false` |
|---|---|---|
| Passes its checks | Public comment; labels `taa-replied-publicly`, `taa-skills-<hash>` | Internal comment; labels `taa-needs-agent`, `taa-skills-<hash>` |
| Passes its checks; a dump over `MAX_SDDUMP_MB` was not read | Public comment; labels `taa-replied-publicly`, `taa-needs-agent`, `taa-skills-<hash>` | Internal comment; labels `taa-needs-agent`, `taa-skills-<hash>` |
| Model hands off (`NO_REPLY`) or a check fails | No reply; the internal note has the model's hand-off note or the draft reply; labels `taa-needs-agent`, `taa-skills-<hash>` | No reply; the internal note has the model's hand-off note or the draft reply; labels `taa-needs-agent`, `taa-skills-<hash>` |
| Routed to `agent`, or a routing error (`ROUTING_MODE = on`) | Internal comment; labels `taa-needs-agent`, `taa-skills-<hash>` | Internal comment; labels `taa-needs-agent`, `taa-skills-<hash>` |

With `ROUTING_MODE = on` (see *Routing*), the route `public` adds `ROUTE_PUBLIC_INSTRUCTION` to the model's instructions and is then the rows above; `current` is the rows above.

To test, set `REPLY_PUBLICLY = false`: replies arrive as internal comments. Remove the labels from a ticket to run it again.

**No n8n server settings are needed.** **Read Attachments** unpacks archives with its own code, so the workflow runs on an n8n instance where you can only edit workflows and credentials. It handles attachments up to Jira's 100 MB limit (support diagnostics dumps up to `MAX_SDDUMP_MB`): archives are unpacked file by file while they stream, long files are cut to excerpts on the way, and the code pauses about once a second, because n8n stops a task runner that does not answer its heartbeat for 30 seconds. A 99.6 MB support diagnostics dump (572 MB unpacked, 3012 files) took 75 seconds in Read Attachments: about 60 to load the file from n8n's binary data, 15 to unpack and read it. Two dumps of a distributed setup (one 1.29 GB unpacked, one 58 MB) took 85 seconds together.

**Credentials**

| Node | Credential |
|---|---|
| Jira Automation | n8n *Header Auth* credential: a header name and a long random value, the same as in the Automation rule |
| Get Issue | Jira Server/DC PAT |
| Download Attachment, Post Reply, Post Note, Add Labels, Get Transitions, Set Status | HTTP Bearer Auth with a Jira PAT (the bot account; it must be an agent on the service desk, and for Set Status have the permission Transition Issues) |
| Fetch Skills Bundle | n8n *GitHub API* credential with a fine-grained token: read-only *Contents* on the skills repo |
| Vertex Router Model, Vertex Pick Model, Vertex Answer Model | The credential of the LLM vendor you chose for each node |

The n8n host must be able to reach `api.github.com`, `download.checkmk.com` for the werks (see `WERKS_URL` and `RELEASES_URL`), `checkmk.atlassian.net` for the KB (see `KB_URL`), `docs.checkmk.com` for the User Guide and the support periods (see `DOCS_URL` and `LIFECYCLE_URL`), `checkmk.com` for the catalog of check plug-ins (see `INTEGRATIONS_URL`), and `github.com` and `raw.githubusercontent.com` for the source code (see `CODE_REPO`). If it cannot, mirror the repo to GCS or an internal Git server and change only the URL in **Fetch Skills Bundle**.

**Models.** The three models are set in their own nodes and can be switched independently. Use a small, fast model for the router and for **Vertex Pick Model**, which serves **Pick References**, **Pick Code Files** and **Pick Code** (Pick Code Files reads a file list of 30,000 to 40,000 tokens, so its context window must be well above 50,000 tokens), and the strongest available model that reads images for the answer. **Write Reply** is an AI Agent node without tools: it makes one model call and passes every image on its input to the model. See *Switching models*.

**Trigger: a Jira Automation rule.** In the SUP project, create a rule:

1. Trigger: *Issue created*.
2. Action: *Send web request*.
   - URL: the production URL of the **Jira Automation** node.
   - HTTP method: `POST`.
   - Headers: the header name and value from the n8n Header Auth credential.
   - Web request body: *Custom data*, `{"key": "{{issue.key}}"}`. Config reads `body.key`.
3. Activate the workflow in n8n, then enable the rule.

**Manual Test** starts the workflow with the test issue in `issueKey`; connect it to **Config**.

## Routing

**Route Ticket**, right after Should Reply?, decides from facts it counts, never from the model, how the reply goes out. A wrong judgment or a change of model cannot change where a reply goes. The default rules give an unclear ticket (a short description, nothing attached, nothing pasted) a public data request, and leave every other ticket to the current flow, where the skills decide.

**Facts.**
- `attachments`: the reporter's files on the ticket, also those too large to read. Files of other users do not count.
- `descriptionChars`: the description's characters without Jira markup (`{code}`, `{noformat}`, `{quote}`, `{panel}`, `{color}` and `{anchor}` tags, embedded images, link targets, heading marks), white space collapsed. Greetings and signatures count; the title does not.
- `pastedEvidence`: the names of the `PASTED_EVIDENCE_PATTERNS` that match the description or a reporter comment the model reads (`MAX_COMMENTS`).

**Rules** (`ROUTING_RULES`, a JSON list). The default:

```json
[
  { "rule": "short, nothing attached or pasted", "attachments": "none", "pastedEvidence": false, "descriptionShorterThan": 200, "route": "public" },
  { "rule": "everything else", "route": "current" }
]
```

- The rules are checked from top to bottom. The first rule whose conditions all hold decides; the rules after it are not checked.
- `"off": true` skips a rule; its conditions are not checked.
- A rule without conditions matches every ticket: put it last, as the catch-all. When no rule matches, the ticket takes the current flow.

| Condition | Values | Holds when |
|---|---|---|
| `attachments` | `"none"` / `"some"` | the reporter has attached 0 / at least 1 file |
| `pastedEvidence` | `true` / `false` | a pattern matches / none matches |
| `descriptionShorterThan` | a number | `descriptionChars` is below it (a description of exactly 200 characters is not below 200) |

| Route | What happens |
|---|---|
| `public` | A public data request: the model gets `ROUTE_PUBLIC_INSTRUCTION` after its hand-off rule. The reply is posted publicly when it passes its checks, and the ticket then moves to the status `ROUTE_PUBLIC_STATUS` |
| `current` | The flow as without routing: the skills decide (an answer, a data request or a hand-off) |
| `agent` | An internal comment and `HANDOFF_LABEL`, as with `REPLY_PUBLICLY = false` |

**`ROUTING_MODE`.** `off` (or empty): the rules are not read; the flow and the internal note are as before. `dry-run`: the rules are checked and the internal note says `Would route: …`, but nothing changes; use it to try new rules on real tickets. `on`: applied.

**Above the rules, always.**
- A reply that fails a check (an unchecked link, not in English, …) is never posted. The internal note has it as a draft, and the ticket gets `HANDOFF_LABEL`.
- A hand-off (`NO_REPLY`) posts nothing, also on the route `public`.
- `REPLY_PUBLICLY = false` keeps every reply internal.
- A routing error (invalid JSON, an unknown condition, value or route, a pattern that does not compile, an empty list, another `ROUTING_MODE`) sends the ticket to an agent: the reply goes out as an internal comment, and the internal note starts with the error. `ROUTING_MODE = off` ignores the rules, so a broken list can be switched off.

**The internal note** starts with one line on every ticket while `ROUTING_MODE` is `on` or `dry-run`, for example:

    Routed: public data request (rule "short, nothing attached or pasted", rules 7080bb99). Facts: 0 attachments, 46 characters in the description, no pasted evidence.

`rules <fingerprint>` changes when `ROUTING_RULES` or `PASTED_EVIDENCE_PATTERNS` change (not for spacing), so you can tell which rules routed an older ticket. No label records the route.

**To check how a ticket was routed:**
- The rule: the name in quotes is the `"rule"` of an entry in `ROUTING_RULES` (Config). The facts in the line show why its conditions held.
- The run: in n8n, open the ticket's execution (Executions) and click **Route Ticket**. Its output has `routing` with `mode`, `applied`, `route`, `rule`, `facts`, `rulesHash` and `error`.
- The rules: `rulesHash` is the fingerprint in the line. When a ticket routed now shows the same `rulesHash`, the Config you see today routed the older ticket. When it differs, the rules or patterns have changed since; the fingerprint does not say what they were, so the older rules are in n8n's workflow history or in the git history of the workflow file.

**`PASTED_EVIDENCE_PATTERNS`** (`{ "name", "pattern" }`; `"off": true` skips one) are JavaScript regular expressions, case-sensitive, matched line by line (`^` is the start of a line). In the JSON, `\\` stands for one backslash. The default list catches code blocks, Checkmk log lines (`2026-12-09 04:58:08,123 [20] …`), other timestamped log lines, syslog lines, agent output (`<<<…>>>`), Python stack traces and exceptions, JSON, XML, Apache configuration, key-value configuration (an INI section, or three `key = value` lines) and YAML. Plain prose, times in prose, "Error: …" and signature lines such as `Phone: …` do not match. A pattern that matches too much sends a short ticket to the current flow; one that misses sends it to a public data request.

**`ROUTE_PUBLIC_INSTRUCTION`** names reply rule 5, cmk-data-gathering and `NO_REPLY` from the skills: change it if the skills rename them. Empty: nothing is added, and the route `public` changes only the note and the status.

**`ROUTE_PUBLIC_STATUS`** (for example `Waiting for customer`, the status name as Jira shows it, case ignored) is the status a ticket moves to after its public data request is posted: not after a hand-off, a failed check or with `REPLY_PUBLICLY = false`, and never on the routes `current` and `agent`. Empty: the status stays. After **Add Labels**, **Set Status?** → **Get Transitions** (the ticket's status and the transitions it can take) → **Pick Transition** (the one that leads to this status; a ticket already in it is left alone) → **Set Status**. When no transition leads there (a wrong name, the Jira workflow does not allow it, the bot account lacks the permission Transition Issues), the run fails at Pick Transition, and its error names the statuses the ticket can reach; the reply, the internal note and the labels are posted by then.

**A new condition**, for example on the platform or the priority: compute its fact in `facts` and add one line to `CONDITIONS` at the top of Route Ticket. Only facts the workflow counts belong there, never a judgment of the model.

## What the model sees

- The ticket description, and the reporter's comments as set by `MAX_COMMENTS` (with `WAIT_MINUTES`, often comments that only attach files). If comments are left out, the model is told how many, and asks for data without implying the customer did not send it.
- The reporter's attachments, all of them, whatever `MAX_COMMENTS` is: Jira lists attachments per issue, not per comment. They are read before the skills are picked.
  - PNG, JPEG and WebP images are passed to the model as images.
  - Text files, in UTF-8 or UTF-16, go into the prompt. Long files are cut to excerpts: their end, their lines that mention errors or warnings, and their start. Error lines that differ only in numbers (timestamps, IDs) are shown once, at their first appearance, with their count and the time of the last one: `[N similar lines, last at 2026-11-11 17:10:52]`. The model sees when an error started and whether it still happens, and a rare error is not crowded out by a frequent one.
  - Archives (.tar.gz, .tgz, .tar, .gz, .zip, and archives inside them) show their file list, and the most useful text files in them are read: logs first, then files about versions, status and errors. Of files with the same name (such as `hosts.mk` in every folder), five are read in their turn and the rest only after all other files. Only the first 4000 MB of an archive's unpacked content is read; the model is told when the list is incomplete. A file that unpacking stopped inside is marked in the file list, in its own note and in the internal note, so its last lines are not taken for the end of the file.
  - Each attachment gets an equal share of `MAX_TEXT_CHARS_TOTAL`; what one does not need goes to the others, so a second dump (a remote site, for example) is not left without room by the first. Within an attachment the room is given in this order: the file list; key files (crash.info, file_size.csv, version and site files); the file lists of nested archives; the last 8000 characters of each current log; the error lines of current logs; rotated logs (`.1`, `-20261101`): their error lines and their end; other files that fit whole; more of each log's end; other files as excerpts; the start of each log.
  - Two archives are told apart by file name. A crash report (`Checkmk_Crash*.tar.gz`) contains `crash.info`, which is read first; the base64 `local_vars` in it (the crashed function's variables) are decoded and shown as a file of their own. A support diagnostics dump has `sddump` in its name (customers may rename it, so `sddump` is matched anywhere in the name, in any case) or, renamed, the dump's own files; see *Support diagnostics dumps* below. With the GUI's default ticks it also holds the latest crash report of each type, nested under `var/check_mk/crashes/`. Its `file_size.csv`, the list of every file in the site, is shown as a digest: the files and folders in `tmp/`, the files under `local/`, the most recently changed files under `etc/`, and the largest files.
  - PDFs, other image formats, binaries, .xz/.bz2/.7z/.rar archives and files above `MAX_ATTACHMENT_MB` are listed by name, marked as not readable. The model never asks for them again.

Nothing else goes in: no internal comments, no attachments added by agents, no other issues and no ticket history. Everything the limits leave out or cut is listed in the internal note.

### Support diagnostics dumps

A dump up to `MAX_SDDUMP_MB` (default 15 MB, the uploaded `.tar.gz`) is read and analyzed right away. A larger one is not read: a few hundred thousand characters from a dump of several hundred MB unpacked cost many tokens, seldom show the cause, and can make the model sure of a cause the unread part contradicts. A Checkmk support engineer reviews it instead.

| The dump | How it is recognized | What happens |
|---|---|---|
| Up to `MAX_SDDUMP_MB` | `sddump` in the name, or its files (below) | Read and analyzed. It is read as a selection (see the order above), and the internal note lists only what went wrong with it (damaged, cut off, time ran out), not what the selection left out |
| Larger, `sddump` in the name | By Jira's file name and size, before download | Not downloaded |
| Larger, renamed | By its files: `general.json` next to `file_size.csv`, `parameters_<time>.json` or `console_<time>.log`, as Checkmk 2.2 and later write them. Only the file names in its first `SDDUMP_PEEK_MB` (16) unpacked are looked at | Downloaded, not unpacked |
| Larger, inside another archive (a .zip with the dump and logs) | By `sddump` in its name only | Not unpacked; the rest of the archive is read |

For every dump that is not read:
- The model is told that a Checkmk support engineer reviews it. The reply rules (`cmk-diagnostics-request`, *An attached dump you cannot read*) make it answer from everything else, such as the description, the screenshots and a smaller dump of another site; request nothing the dump holds; guess nothing about it; and say by file name that a Checkmk support engineer reviews it. The model does not hand off (`NO_REPLY`) because of it.
- The internal note lists it first, under *Needs Checkmk support*.
- A public reply gets both `taa-replied-publicly` and `taa-needs-agent`. Filter on `taa-needs-agent` to find every ticket an agent must look at.

What each value does, for a ticket with a 20 MB and a 10 MB dump (sizes as uploaded):

| Value | 20 MB dump | 10 MB dump | Public reply | Internal note | Labels |
|---|---|---|---|---|---|
| `0` | not read | not read | answers from the rest; names both dumps for a Checkmk support engineer | *Needs Checkmk support*: both dumps | `taa-replied-publicly`, `taa-needs-agent` |
| `15` (default) | not read | read and analyzed | analysis from the 10 MB dump; names the 20 MB dump for a Checkmk support engineer | *Needs Checkmk support*: the 20 MB dump | `taa-replied-publicly`, `taa-needs-agent` |
| `100` | read and analyzed | read and analyzed | analysis from both | nothing about the dumps (only real problems, such as a damaged dump) | `taa-replied-publicly` |

A dump that is not read is never downloaded (`sddump` in its name) or never unpacked (renamed, or inside another archive). With REPLY_PUBLICLY = false the reply is internal and the label is `taa-needs-agent` either way.

The rule *An attached dump you cannot read* is in the skills from content hash `347a2f232070`. Point `SKILLS_REF` to that version or later; with an older one, the model still gets the short instruction in the reply prompt (**Assemble Skill Context**), but not the rule.

To change the limit, set `MAX_SDDUMP_MB` in Config. Base it on real tickets: Jira shows each dump's size, and the internal note of a dump that was read shows how much of it reached the prompt.

## Werks

**Fetch Releases** reads which Checkmk and appliance versions are released (`RELEASES_URL`, 60 KB). **Fetch Werks** downloads Checkmk's werk list from `WERKS_URL` on every run, so the werks are as current as checkmk.com (the list is updated daily). Checkmk offers only the whole list, not one per version, and does not compress it. The download costs time (a few seconds) but no tokens: only the werks put into the prompt do. **Find Werks** keeps only the werks that apply to the customer, in this order:

| Filter | Taken from, first found | When it is not known |
|---|---|---|
| 1. Version: the werk is in the customer's major version or a later one; for 2.3 that is 2.3, 2.4, 2.5 and 3.0. A werk only in older major versions is left out | A dump's `general.json`, the Jira field *Checkmk version*, the request text | No werks; the internal note says so |
| 2. Edition: the customer's and the editions it includes, as the werk pages on checkmk.com list them. Community werks apply to every edition. Pro werks apply to Pro, Ultimate, Ultimate with Multi-Tenancy and Cloud. Ultimate werks apply to Ultimate, Ultimate with Multi-Tenancy and Cloud. Ultimate with Multi-Tenancy werks and Cloud werks apply only to that edition | A dump's `general.json` (codes `cre`, `cee`, `cce`, `cme`, `cse` up to 2.4; `community`, `pro`, `ultimate`, `ultimatemt`, `cloud` from 2.5), the request text | Werks of every edition; the prompt gives each werk's edition, and the model says which editions a cited werk is for |
| 3. Product: Checkmk; on an appliance also appliance werks, by its firmware version (1.7.20 gets 1.7 werks and later) | The Jira field *Platform*, the request text | Checkmk werks only (also on an appliance without its firmware version) |

The version alone is enough to search. The edition and the product narrow the search when they are known; when they are not, the internal note does not mention it.

**Skill Router** reads the version, edition, product and firmware from the request (`environment`; never guessed, `unknown` if not stated), and up to eight keywords (`keywords`, see *References*). The keywords rank the filtered werks: rare words count more, a keyword found as written counts most, and a werk that touches more of the keywords ranks higher. At most `MAX_WERKS` (6) become candidates, each with its text (up to `MAX_WERK_CHARS`); **Pick References** keeps those that fit. Matches below `MIN_SCORE`, or below half the best match, are left out. If two werks match equally well, the one with a fix the customer does not have yet comes first.

Each werk has a note that compares it with the customer's version:

| Customer | Werk in | Note in the prompt |
|---|---|---|
| 2.5.0p20 | 2.5.0p12 | already in the customer's 2.5.0p20 |
| 2.5.0p20 | 2.5.0p22 | fixed in 2.5.0p22, a later patch release of the customer's major version 2.5 |
| 2.3.0p50 | 2.4.0p39, 2.5.0p16 | not in the customer's major version 2.3; first in 2.4.0p39, a later major version |
| 2.2.0p10 | 2.5.0b1 | not in 2.2; first in 2.5.0 (a werk first in a beta is in every release of that major version) |
| 2.5.0p20 | 2.5.0p24 | fixed in 2.5.0p24 (not yet released) |
| 2.4.0p40 | 2.4.0p44, 2.5.0p22 | fixed in 2.4.0p44 (not yet released); the first released version with it is 2.5.0p22 |
| 2.5.0 | 2.5.0p22 | whether the customer's version has it depends on its patch level, which is not known |

A version counts as released if it is at or below the latest release of its major version in `RELEASES_URL` (for example 2.5.0p22). A major version missing from that list counts as released if it is older than the newest one there, and as not yet released if it is newer, such as 3.0.0b1. Appliance firmware is checked the same way against the appliance releases.

The model gets the werks that Pick References kept as a `<werks>` list, each with its reason, and cites one only if its text explains this exact behavior. It gives the werk's URL and says what the note says: the customer already has it, or the update that brings it. For a version that is not yet released, it says the fix comes with that version and names the first released version with the fix, if there is one. Without a list it cites no werk numbers. **Format Reply** refuses a reply that links a werk not in the list.

- **Only relevant by version, edition and product**: these filters are exact. **By topic**, the keywords find werks that name the problem in the same words; a werk worded differently may be missed. A werk that only shares words is dropped by Pick References, which judges by meaning, and by the model's rule above.
- Products in the list: `cmk` (Checkmk) and `cma` (appliance). The werks of the *Cloud (SaaS Platform)* product that werks.checkmk.com shows are not in the list; a SaaS customer gets Checkmk werks for the edition Cloud.
- The keywords never go to checkmk.com: the whole list is downloaded and searched here.
- About 3 to 5 seconds per ticket, mostly the download.
- What was not known, and a failed download, are listed in the internal note under *Werks*. If `RELEASES_URL` is empty or cannot be read, the werks are still searched, without "not yet released".
- The werks of the Kubernetes agent (product `checkmk_kube_agent`, its own version numbers) are not searched.

## KB

The Checkmk Knowledge Base (https://checkmk.atlassian.net/wiki/spaces/KB/overview) changes often, so neither n8n nor the skills keep a list of its articles. **Fetch KB** reads every live page of the space on every run through the Confluence REST API, without a login (`KB_URL`; about 250 pages and 5.5 MB in about 2 seconds; more than 250 pages come in several requests). New and changed articles count at once; archived ones are never in the list. The download costs no tokens.

**Find KB** splits each page into sections at its headings (a section holds everything up to the next heading of its level or higher) and finds two kinds of candidates, by the keywords from **Skill Router** (see *References*):

| Kind | Keywords | Candidates |
|---|---|---|
| problem | `keywords`: up to 8 phrases that name the problem | The best `MAX_KB_SECTIONS` (3) sections, ranked like the werks; at least `MIN_KB_SCORE` and half the best match; never two overlapping sections of one page |
| data | `data_keywords`: up to 2 kinds of data a reply would likely request, such as *agent output* or *SNMP walk* | For each kind, one section whose page title and headings hold every word of "collect agent output"; the closest heading first. *agent output* gives *How to collect troubleshooting data for various issue types > Collecting Agent Output* |

**No KB URL is built, by n8n or by the model.** Find KB checks each candidate section on the page itself, in the same run:

1. The page is in the API's list of current pages, it opens, and Confluence marks it current. An archived page still opens, with a banner; it is left out.
2. A section anchor is used only if the page's own table of contents has that exact link, for example `https://checkmk.atlassian.net/wiki/spaces/KB/pages/9473296/How+to+collect+troubleshooting+data+for+various+issue+types#Collecting-Agent-Output`. A page without a table of contents, a heading that appears twice, or one with a line break: the link is the page, and the prompt names the section in words.

**Pick References** keeps the sections that fit the request (see *References*). The model gets those as a `<kb>` list (each up to `MAX_KB_CHARS`, without any URLs from their text, with Pick References' reason) and may cite one only if it solves this exact problem, or gives the steps for data the reply requests; at most two, and most replies have none. **Format Reply** then takes each URL of that list out of the reply where it stands whole; any checkmk.atlassian.net link left, including a changed anchor or one the customer sent, means the reply is not posted: the ticket gets `taa-needs-agent` and the internal note names the link under *Reply*.

- The internal note lists under *KB* only what failed: `KB_URL` empty, the KB not readable, no keywords, a page left out (archived or not opening).
- Ranking matches words, so an article worded differently from the keywords may be missed; Pick References and the model's rule keep an unfitting one out of the reply.
- About 2 to 5 seconds per ticket: the download and opening up to five pages.

## Docs

The Checkmk User Guide (https://docs.checkmk.com/latest/en/) changes with every release, so neither n8n nor the skills keep a list of its pages. **Find Docs** downloads the docs' own search index on every run, from the site in `DOCS_URL`: `latest` for every customer, plus `master` for the pages that only the version in development has; `saas` instead for a Checkmk Cloud customer (product `saas`, or edition Cloud). The docs rebuild that index with every change, so new and changed pages count at once. Every link is on `/latest/en/` (or `/master/en/`, `/saas/en/`) whatever the customer's version: never a version path, never another language. The index stays inside the node and costs no tokens.

Find Docs ranks the pages by the keywords the way the docs' own search box does (the same stemming and weights; a page whose title the keywords name counts up to double), opens the best ones, splits them at their headings and finds two kinds of candidates:

| Kind | Keywords | Candidates |
|---|---|---|
| problem | `keywords` | The best `MAX_DOCS_PAGES` (4) pages, at least `MIN_DOCS_SCORE` and a third of the best page: each page itself, plus up to `MAX_NAMED_SECTIONS` (2) of its sections whose own heading names part of the request. *ports to open in the firewall* gives `ports.html` |
| data | `data_keywords` | For each kind, the section whose page title and headings name it; the closest heading first. *agent output* gives `agent_linux.html#script_output` |

**No docs URL is built, by n8n or by the model.** Find Docs checks each candidate on the page itself, in the same run:

1. The page opens, and its title is the one in the index.
2. A section anchor is used only if the page's own table of contents ("On this page") links it and the heading carries it, for example `https://docs.checkmk.com/latest/en/agent_linux.html#registration`. Otherwise the link is the page, and the prompt names the section in words.

**Pick References** keeps the candidates that fit the request (see *References*). The model gets those as a `<docs>` list (each up to `MAX_DOCS_CHARS`, with Pick References' reason) and may cite one only if it answers what the customer asks, documents the feature the reply relies on, or gives the steps for data the reply requests. A `master` link documents the version in development, and the reply says so. **Format Reply** refuses a reply with any other docs.checkmk.com link: a version path, another language, a changed or added anchor, or a page not in this run's index. A plain link to a page in this run's index passes, so the support diagnostics guide that the skills write into a dump request is allowed. For a Checkmk Cloud customer, whose run reads only the `saas` index, Format Reply first turns a plain `/latest/en/<page>` link into `/saas/en/<page>` when the saas docs have that page. If the index could not be read, the model gets no `<docs>` list and writes no docs link at all.

- The internal note lists under *Docs* only what failed: `DOCS_URL` empty or not the latest English docs, the index not readable, no keywords, pages only in `master` not searched, a page left out (not opening, or another title).
- Ranking matches words, and the index holds no table text, so a page that answers only in a table may rank lower; Pick References and the model's rule keep an unfitting one out of the reply.
- About 1 to 4 seconds per ticket: the index download and opening up to six pages.

## Catalog

Checkmk's catalog of check plug-ins (https://checkmk.com/integrations) has one page per check plug-in, active check and special agent, titled "Check manual page of <name>" (for example https://checkmk.com/integrations/check_cert, the active check for certificates). Checkmk adds plug-ins almost every week, so neither n8n nor the skills keep a list of them. **Find Integrations** downloads the catalog's index on every run (`INTEGRATIONS_URL`; about 0.5 MB with about 2,400 pages): every page with its title and the categories it is listed under. New and changed pages count at once. The index stays inside the node and costs no tokens.

Find Integrations ranks the entries by the keywords from **Skill Router** (see *References*): a word in the title counts most, then in the plug-in's name, then in its categories; rare words count more, and an entry whose title the keywords name counts up to double. It opens the best `MAX_CATALOG_PAGES` (5), at least `MIN_CATALOG_SCORE` and a third of the best. Each opened page is a candidate with its text (up to `MAX_CATALOG_CHARS`), the editions that include it and its data source. The pages on running one's own scripts, `local` (local checks) and `mrpe` (MRPE), are never candidates (`OWN_SCRIPT_PAGES`): the User Guide documents both, and a reply links the User Guide where it covers a topic.

**No catalog URL is built, by n8n or by the model.** Each link is one the index lists, checked on its page in the same run:

1. The page opens. A name that does not exist answers 404 "Page Not Found".
2. Its heading is "Check manual page of <name>" for the name in the link.

**Pick References** keeps only the page of the plug-in Checkmk has for what the customer wants to monitor, or the one whose service shows the problem, on the customer's kind of device or application. It judges a plug-in by what it monitors, not by whether the request already shows how the plug-in will reach it (a host, a port, an agent). The model gets those as a `<catalog>` list and cites one only where its reply recommends that plug-in or relies on its page. The catalog describes the plug-ins of the current Checkmk, some only of the version in development ("You might have to update Checkmk in order to be able to use them", says the catalog), so the model says that the customer's version has a plug-in only when a werk, a docs section or the customer's data shows it; otherwise it points to *Setup > Services > Catalog of check plug-ins* in the customer's own Checkmk, which lists the plug-ins of their version. **Format Reply** refuses a reply with any other checkmk.com/integrations link (with or without `www.` or a trailing slash): it is not posted, and the internal note names the link under *Reply*. If the index could not be read, the model gets no `<catalog>` list and writes no catalog link.

- The internal note lists under *Catalog* only what failed: `INTEGRATIONS_URL` empty or not the catalog, the index not readable, no keywords, a page left out (not opening, or not the manual page of its plug-in).
- Ranking matches words, so pages of other vendors' devices that share a word come up too (for *certificate expiry*: Citrix Netscaler SSL certificates next to check_cert); Pick References and the model's rule keep them out of the reply.
- About 3 to 8 seconds per ticket: the index download and opening up to five pages.

## References

**Skill Router** writes one list of keywords per request, shared by every reference source: `keywords` (up to 8 phrases that name the problem by meaning: the distinctive part of an error message, the component, the feature or task, the symptom; in the customer's and in Checkmk's words) and `data_keywords` (up to 2 kinds of data the reply will likely request, such as *agent output*). The four lookups, **Find Werks**, **Find KB**, **Find Docs** and **Find Integrations**, do not depend on each other: one failing leaves the others (n8n runs them one after another). **Merge References** waits for all four.

The lookups match words, not meaning. **Pick References** (its own model, **Vertex Pick Model**; a small, fast one is enough) reads the request (up to `MAX_PICK_REQUEST_CHARS`) and a short excerpt of every candidate (`MAX_EXCERPT_CHARS`), and keeps only those that fit by meaning: the same problem of the same component, the feature or procedure the request asks about, or the steps for data the reply will request. At most `MAX_PICKED` (3) of each kind, and often none. **Assemble Skill Context** gives the answer model only those, each with Pick References' reason, and **Format Reply** refuses a reply with a werk, KB, docs or catalog link that was not picked (a plain link to a page in the docs index also passes, see *Docs*).

- If Pick References fails or gives no usable answer, no werk, KB, docs or catalog link reaches the model; the reply is still written, and the internal note says so under *References*.
- Pick References decides what the customer may be sent a link to. Check its choices with `REPLY_PUBLICLY = false` on a few test tickets, in the output of **Assemble Skill Context** (`werkIds`, `kbUrls`, `docsUrls`, `catalogUrls`) and in the `why` of each entry in its user prompt.
- Another source later: a lookup between **Skill Router** and **Merge References** (one more input) that returns candidates like the others, and a line in `kinds` in **Build Pick Prompt**.

## Code

Checkmk's source code is public (`https://github.com/Checkmk/checkmk`), and sometimes it shows why a problem happens when no werk explains it. The workflow gives it only to Checkmk support, in the internal note under *Code*: the answer model never sees it, and **Format Reply** refuses a reply that links github.com/Checkmk/checkmk or raw.githubusercontent.com/Checkmk/checkmk (not posted; the ticket gets `HANDOFF_LABEL`, and the note names the link under *Reply*).

**Find Code** runs after **Pick References**. It searches only if all of these hold, checked in this order:

| Check | If not |
|---|---|
| `CODE_REPO` is set, as `owner/name` | No search; the note says so |
| Pick References kept no werk. If it gave no usable answer, no werk reached the reply, so the search goes ahead | No search and no note: the werk explains the problem |
| The customer's version is known: a dump's `general.json`, the Jira field *Checkmk version*, the request text (as for the werks) | No search; the note says so |
| The customer's major version is in active maintenance today, read from `LIFECYCLE_URL` (see *Lifecycle* below) | No search; the note gives the date active maintenance ended and the page, or why the status is not known |

When it searches:

1. **Find Code** takes the newest patch release of the customer's major version, not their own: a fix may be in a later patch release. It reads the tags with git's HTTP protocol (`https://github.com/<CODE_REPO>.git/info/refs?service=git-upload-pack`, about 220 KB, outside GitHub's API quota) and takes the highest `v<major>p<n>` without `-rc`, for example v2.4.0p42 for a customer on 2.4.0p30. It lists the files at that tag through the GitHub API (`https://api.github.com/repos/<CODE_REPO>/git/trees/<tag>?recursive=1`, one call, about 9 MB) and keeps only code files that can decide how Checkmk behaves: tests, build and packaging files, documentation, translations, third-party code, werks (`.werks`) and the browser front end (`packages/cmk-frontend`, `packages/cmk-frontend-vue`, `packages/cmk-shared-typing`) are left out. About 5,700 files remain for 2.4 and 6,500 for 2.5, listed by folder (30,000 to 40,000 tokens). Files that a traceback or crash report in the request names are taken directly, up to `MAX_TRACEBACK_FILES`.
2. **Pick Code Files** (Vertex Pick Model) reads the request and the file list and picks up to `MAX_CODE_FILES` files by meaning. There is no word search, because code rarely uses the customer's words, and no list of files to maintain.
3. **Read Code** opens the traceback's files and the picked ones at the tag (`raw.githubusercontent.com`, outside the API quota) and makes an outline of each: classes and functions with their line numbers and the first line of their docstrings, for Python also the errors it raises, and the agent's section headers (`<<<...>>>`). It reads Python, shell, PowerShell, Rust, Go, C and C++, VBScript, Perl and batch files; a file without definitions shows its first lines.
4. **Pick Code** (Vertex Pick Model) picks up to `MAX_CODE_LINKS` places from the outlines. **Format Reply** keeps only a line that is in an outline, and links it as `https://github.com/<CODE_REPO>/blob/<tag>/<path>#L<line>`.

The note's *Code* part then looks like this:

```
Code:
- For Checkmk support, not in the reply: Checkmk's source code at v2.4.0p42, the newest patch release of Checkmk 2.4.0; the customer has 2.4.0p30.
- cmk/gui/userdb/ldap_connector.py, line 517 (def _bind(self, user_dn: str, password_id: password_store.PasswordId, catch: ...): the bind to the LDAP server, where the traceback in the request ends with SERVER_DOWN https://github.com/Checkmk/checkmk/blob/v2.4.0p42/cmk/gui/userdb/ldap_connector.py#L517
```

**Lifecycle.** Find Code reads the table "Product lifecycle of stable versions" at `LIFECYCLE_URL` on every run that has a Checkmk version, whether or not it searches code, and keeps nothing from it: the status changes with the date, so neither the workflow nor the skills list it. It compares today's date with the dates of the customer's major version: before *End of active maintenance*, active maintenance; after that and before *End of passive maintenance*, passive maintenance (only versions up to 2.3.0 have one); after that, or when the table shows no passive date (n/a, from 2.4.0 on), or for a version older than every version in the table, end of life. **Assemble Skill Context** gives the answer model this status with its dates as `<lifecycle>`, for the lifecycle notice of topic `cmk-version-lifecycle`; it replaces any status written in older skills. If `LIFECYCLE_URL` is empty, the page cannot be read, or the table does not make the status clear (for example, a version newer than every version listed), the model gets no `<lifecycle>` and gives no lifecycle notice, no code is searched, and the note says so under *Code*, even when a werk was kept.

- The commercial editions' own components are not in the public repository: the CMC, the Livestatus proxy, DCD and reporting. For them, the note usually says that no file fits.
- Find Code uses no GitHub credential. GitHub allows 60 API calls an hour per IP address without a token, shared with everything else on that address; each search makes one. Over the limit, the note says the files could not be listed; the reply is not affected.
- If Pick Code Files or Pick Code fails, or names a file or line that does not exist, the note says so and gives no link for it. The reply is not affected.
- Check the places with `REPLY_PUBLICLY = false` on a few test tickets: in the note, and in the output of **Find Code** (`tag`, `traceback`, `listedFiles`), **Read Code** (`opened`) and **Pick Code**.

## Internal note

When something in the ticket did not reach the model, or reached it only in part, when the code search found places for Checkmk support (see *Code*), when the reply was not posted, or on every ticket while `ROUTING_MODE` is `on` or `dry-run` (see *Routing*), **Post Note** adds an internal comment for the agents. It starts with `[taa-internal-comment]`, has up to fourteen parts, and ends with the skills version after a line `---` (`taa-skills-<hash> (SKILLS_REF = <tag> in Config)`). The parts:

- **Routing**, first: while `ROUTING_MODE` is `on` or `dry-run`, one line with the route, the rule that decided, the fingerprint of the rules and the facts; or the routing error (see *Routing*).
- **Hand-off**: when the model handed off, its note for the agent who takes over, as the model wrote it (command lines in `{noformat}`): each part of the request answered (with the quoted source and its link) or unknown (what is missing or contradicts it, and what would settle it), the evidence, and a draft reply for the parts it can answer. Below it, any link in the note that was not checked in this run (*Check before you use it*), and a note that is not in English.
- **Needs Checkmk support**: support diagnostics dumps over `MAX_SDDUMP_MB`, not read; an agent reviews them.
- **Messages**: comments left out by `MAX_COMMENTS` or because another user wrote them, and a description or comment cut to its first characters.
- **Attachments**: files not downloaded, not read or not shown, and archives or logs read only in part.
- **Skills**: skills the router picked but that were not loaded, and a request too long for the router to see whole.
- **Werks**: werks not searched (no version, `WERKS_URL` empty, download failed, no keywords), or released versions not checked (`RELEASES_URL` empty or not readable).
- **KB**: the KB not searched (`KB_URL` empty, not readable, no keywords), or a page left out because it is archived or did not open.
- **Docs**: the docs not searched (`DOCS_URL` empty or not the latest English docs, the index not readable, no keywords), pages only in `master` not searched, or a page left out because it did not open or has another title.
- **Catalog**: the catalog of check plug-ins not searched (`INTEGRATIONS_URL` empty or not the catalog, the index not readable, no keywords), or a page left out because it did not open or is not the manual page of its plug-in.
- **References**: Pick References gave no usable answer, so no werk, KB, docs or catalog link was offered; or it saw only the start of a long request.
- **Code**: for Checkmk support only, never in the reply: up to `MAX_CODE_LINKS` places in Checkmk's source code, each with its link; or why the code was not searched (`CODE_REPO` empty, no version, the version not in active maintenance, GitHub not readable) or why no place was found; and a lifecycle status that could not be read. Nothing when a werk was kept and the status was read. See *Code*.
- **Reply**: why the reply was not posted (a handoff or a failed check).
- **Draft reply (not posted)**, last: a reply that failed a check, as the model wrote it, for the agent to correct and send.

Each line names the setting that caused it, as `NAME = value in Config` or `NAME = value in <node>`. Config fields are in the table above; the other limits are constants at the top of the named Code node:

| Constant | Node | Value | What it limits |
|---|---|---|---|
| `MAX_DESCRIPTION_CHARS` | Normalize Ticket | 30000 | The description; the rest is cut |
| `MAX_COMMENT_CHARS` | Normalize Ticket | 15000 | Each comment; the rest is cut |
| `MAX_ROUTER_REQUEST_CHARS` | Build Router Prompt | 15000 | Request text the router sees to pick skills (the reply model sees all of it) |
| `MAX_IMAGE_MB` | Read Attachments | 7 | One image; Gemini rejects larger ones |
| `MAX_TEXT_CHARS_TOTAL` | Read Attachments | 600000 | File content in the prompt, all attachments together (roughly 150k to 200k tokens), shared equally between the attachments |
| `MAX_TEXT_CHARS_PER_FILE` | Read Attachments | 40000 | One text file or archive member; longer ones become excerpts. A log: up to half for its end, 30% for error lines, 20% for its start |
| `MAX_TEXT_CHARS_PER_ARCHIVE` | Read Attachments | 350000 | One archive, its file list included, even when it is the only attachment |
| `MAX_FILE_LIST_CHARS` | Read Attachments | 30000 | The file list of one archive |
| `MAX_LISTED_FILES` | Read Attachments | 500 | Files shown in the file list of one archive |
| `MAX_UNPACKED_MB` | Read Attachments | 4000 | Unpacked size of one archive (a 100 MB dump unpacks to 0.6 to 1.5 GB). A file cut off by it is marked as cut off |
| `MAX_KEPT_MB` | Read Attachments | 200 | File content held in memory while an archive is unpacked, before the most useful files are chosen |
| `MAX_NESTED_ARCHIVE_MB` | Read Attachments | 50 | An archive inside an archive; larger ones are not unpacked |
| `MAX_ARCHIVE_DEPTH` | Read Attachments | 2 | Archives inside archives: one level is unpacked, deeper ones are not |
| `SDDUMP_PEEK_MB` | Read Attachments | 16 | A renamed archive over `MAX_SDDUMP_MB` is unpacked this far, only to see whether its file names are a dump's |
| `MAX_WERKS` | Find Werks | 6 | Candidate werks for Pick References, the best matches |
| `MAX_WERK_CHARS` | Find Werks | 1500 | Text of one werk; the rest is on its page |
| `MIN_SCORE` | Find Werks | 6 | Weaker matches are left out, and so is anything below half the best match |
| `MAX_KB_SECTIONS` | Find KB | 3 | Candidate KB sections for Pick References that may describe the problem |
| `MAX_KB_DATA` | Find KB | 2 | Kinds of requested data with the KB section that gives their steps, one section each |
| `MAX_KB_CHARS` | Find KB | 1500 | Text of one KB section; the rest is on its page |
| `MIN_KB_SCORE` | Find KB | 6 | Weaker problem matches are left out, and so is anything below half the best match |
| `MAX_DOCS_PAGES` | Find Docs | 4 | Docs pages opened for the keywords; each page is a candidate itself |
| `MAX_NAMED_SECTIONS` | Find Docs | 2 | Sections of each such page, whose own heading names part of the request |
| `MAX_DOCS_DATA` | Find Docs | 2 | Kinds of requested data with the docs section that gives their steps, one section each |
| `MAX_DOCS_CHARS` | Find Docs | 1500 | Text of one docs section; the rest is on its page |
| `MIN_DOCS_SCORE` | Find Docs | 6 | Pages scoring less, or less than a third of the best page, are not opened |
| `MIN_SECTION_SCORE` | Find Docs | 2 | A section scoring less is not a candidate on its own; its page still is |
| `MAX_CATALOG_PAGES` | Find Integrations | 5 | Pages of the catalog of check plug-ins opened for the keywords; each page is a candidate |
| `MAX_CATALOG_CHARS` | Find Integrations | 1500 | Text of one catalog page; the rest is on its page |
| `MIN_CATALOG_SCORE` | Find Integrations | 4 | Entries scoring less, or less than a third of the best, are not opened |
| `OWN_SCRIPT_PAGES` | Find Integrations | `local`, `mrpe` | Catalog pages never offered: the User Guide documents local checks and MRPE |
| `MAX_PICK_REQUEST_CHARS` | Build Pick Prompt | 15000 | Request text Pick References reads |
| `MAX_EXCERPT_CHARS` | Build Pick Prompt | 400 | Excerpt of each candidate Pick References reads |
| `MAX_PICKED` | Build Pick Prompt | 3 | Picked references of each kind (werks, KB, docs, catalog pages) |
| `MAX_CODE_FILES` | Find Code | 5 | Files Pick Code Files may pick; files a traceback names are opened as well |
| `MAX_TRACEBACK_FILES` | Find Code | 3 | Files named in a traceback in the request, opened in any case |
| `MAX_CODE_REQUEST_CHARS` | Find Code | 15000 | Request text Pick Code Files and Pick Code read |
| `MAX_CODE_LINKS` | Read Code | 2 | Places in the code Pick Code may pick, for the internal note |
| `MAX_FILE_OUTLINE_CHARS` | Read Code | 16000 | Outline of one file; a longer one loses its docstrings, then its end (functions a traceback names stay) |
| `MAX_OUTLINE_CHARS` | Read Code | 48000 | Outlines of all files together: an equal share each; what one does not need goes to the others |
| `MAX_PLAIN_LINES` | Read Code | 40 | A file without definitions (a script or a configuration example) shows its first lines |
| `MAX_READ_SECONDS` | Read Attachments | 240 | Time Read Attachments spends loading and unpacking all attachments; n8n stops a Code node after 300 seconds |

An example:

```
[taa-internal-comment] Internal comment from AI, I hope it is useful:

Needs Checkmk support:
- sddump_master_site.tar.gz (56.4 MB): support diagnostics dump larger than MAX_SDDUMP_MB = 15 in Config, not downloaded. Please review it; the AI reply was written without it.

Messages:
- 1 later comment of the reporter: not used (MAX_COMMENTS = 1 in Config).

Attachments:
- report.pdf (310 KB): not read, PDF text is not extracted.
- web.log (251 KB): shown in part, 28443 of 256942 characters (the end first, then error lines, then the start, as room allowed). Limits reached: MAX_TEXT_CHARS_PER_FILE = 40000 in Read Attachments.

Werks:
- Werks not searched: no Checkmk version in a dump, in the Jira field Checkmk version or in the request text.

---
taa-skills-9ed56562513c (SKILLS_REF = draft-v0.0.2 in Config)
```

In Jira, setting names show in monospace; nothing is bold. The `---` line is stored escaped (`\-\-\-`), because Jira turns three dashes into an em dash. The comment body stores the prefix as `\[taa-internal-comment]`, because `[` starts a link in Jira markup; Jira displays it as `[taa-internal-comment]`, and a search for `taa-internal-comment` finds it.

The note is posted only when there is something to list, and only with `COMMENT_MODE = servicedesk`: the plain Jira API has no internal comments. Each node collects its lines in a `notProcessed` output field; **Format Reply** puts them together.

### Limitation: requests raised on behalf of a customer

**Normalize Ticket** decides what belongs to the customer by author: it keeps only comments and attachments whose author is the issue's reporter.

When an agent raises a request on behalf of a customer (for example from an email or a phone call), the customer is the reporter, but Jira records the agent as the author of everything added during creation:

- the attachments uploaded in the create form,
- the comment that Service Desk adds at creation to show those attachments (it contains only Jira attachment markup such as `[^file.tar.gz]` and `!image.png|thumbnail!`).

The workflow therefore drops all of them. The model sees the description only, reports no attachments, and may ask for files that are already on the ticket. `MAX_COMMENTS` does not help, because the creation comment is not by the reporter either.

Tickets the customer creates in the portal or by email are not affected.

**How to recognize it.** The internal note lists each of those attachments as "not used, added by <agent>, not by the reporter". In the **Get Issue** output, `fields.reporter.name` differs from `fields.creator.name`, and the `author.name` of the attachments is the creator.

**Possible fix (not applied).** In **Normalize Ticket**, also accept comments and attachments whose author is the issue's creator, when they were added within about a minute of the issue's `created` time. Anything an agent adds later, such as files in internal comments, stays excluded. Jira writes timestamps with a `+0100` offset, so convert it to `+01:00` before `Date.parse`.

Until then, test with tickets the reporter creates, or attach the files as the reporter.

## Duplicate protection and handoff

- A ticket that already has `PUBLIC_REPLY_LABEL` or `HANDOFF_LABEL` is skipped.
- A support diagnostics dump over `MAX_SDDUMP_MB` is not read. The reply is still posted, and the ticket gets `HANDOFF_LABEL` as well (see *Support diagnostics dumps*).
- Before posting, **Format Reply** blocks a reply that is empty, looks like JSON, is not in English (under 15% of its prose words are common English words such as *the*, *and*, *you*; English text has about a third, German or French almost none), mentions another ticket number, refers to other customers or internal notes, links Checkmk's source code (see *Code*), or promises a next step (escalation to the development team, "once we have ..."). Nothing is posted and the ticket gets `HANDOFF_LABEL`.
- The model hands off rather than guess (reply rule 6): when no source answers a part of the request (whether something is supported, how it works on the customer's product), when it cannot say what the data it would request will show, or when a correct reply needs content it cannot see, such as a PDF (never because of a dump over `MAX_SDDUMP_MB`; see above). It then writes `NO_REPLY: <why>` and a note for the agent; one part that needs a hand-off hands off the whole request. Nothing is posted, the ticket gets `HANDOFF_LABEL`, so an agent picks it up, and the note goes into the internal note under *Hand-off*.
- A ticket routed to a public data request (see *Routing*) is told to write one and not to hand off. If the model hands off anyway, or the reply fails a check, nothing is posted, as above.
- A reply that fails a check is not lost: the internal note gives it under *Draft reply (not posted)*.

## How skills are loaded

Most models do not understand skill folders, so the workflow reproduces progressive disclosure in two steps:

1. **Router.** The router also reads the customer's version, edition, product and firmware, and the keywords for the werks, the KB and the docs (see *References*). The skills for every ticket are always loaded: the bundle's `always_skills`, set in `package.yml` of the skills repository (the reply rules with their examples, the dump and data-request policy, the data-gathering commands, attachment handling and version lifecycle). The router model sees only the name and description of the other skills and picks up to `MAX_SKILLS` topic skills. Use a cheap, fast model here.
2. **Answer.** The reply rules go first in the answer model's system prompt, once. Then come the full `SKILL.md` of the topic skills and the always-loaded skills, each without its copy of the rules, plus any files that SKILL.md mentions by path or file name.

The router chooses by each skill's `description`, so how well it picks depends on the descriptions in the skills repository.

Scripts inside skills (`.py`, `.sh`) are not executed. The bundle lists them, and the model is told not to mention them.

## Switching models

- The router model sees only each skill's name and description; the pick model sees the
  request and short excerpts of the reference candidates, and for the code search the file
  list and the outlines of the opened files; the answer model gets the selected
  skills. All three are set in their own nodes and can be switched independently, to any
  vendor n8n supports. The skills stay the same.
- The workflow takes the reply rules from `cmk-consultant-reply` in the bundle (newer bundles
  also hold them as `reply_rules`) and puts them first in the answer model's system prompt; the
  selected skills follow.
- Set `MAX_SKILL_CHARS` to fit the answer model's context window, and use an answer model
  that reads images: screenshots reach it as images.
- Gemini 3 models: keep the temperature at 1, as Google recommends. Other models: use a low
  temperature (0 to 0.3) for the answer model, and 0 for the router and the pick model.
- Before a new model answers customers, run it with `REPLY_PUBLICLY = false` against a few test
  tickets and check its replies with the checklist in the skills repository's INTERNAL.md
  (*Before you trust a new setup*).

## Updating the skills version

The skills are versioned with tags in the skills repository (its INTERNAL.md, *Make a new
version*, has the steps). To use a new version, set `SKILLS_REF` in **Config** to the new tag.
If the tag was moved rather than created, nothing needs to change here: the next run reads the
new commit.

`SKILLS_REF` must point to a bundle built with `package.yml` (`format_version` 2 or newer):
older bundles have no `always_skills`, so no skill is loaded for every ticket and the internal
note says so. To check a run, `alwaysFrom` in the output of **Assemble Skill Context** must be
`skills bundle always_skills`.

## Trace a reply to its skills

Every processed ticket gets the label `taa-skills-<hash>`, where `<hash>` is the
`content_hash` of the skills bundle that wrote the reply. The same hash always means the same
skills; the chat skill shows it in its version line. To find the commit and tag for a hash,
run this in a clone of the skills repository:

```bash
git fetch --tags --force
{ echo "DATE COMMIT CONTENT_HASH TAGS"; for c in $(git rev-list --all); do echo "$(git log -1 --format='%ad %h' --date=short $c) $(git show $c:dist/skills_bundle.json 2>/dev/null | grep -m1 -o '"content_hash": *"[^"]*"' | cut -d'"' -f4) $(git tag --points-at $c | paste -sd, -)"; done; } | column -t
```

Find the row with the label's hash; its commit holds the skills that wrote the reply.

## Later stages

- **Follow-up comments.** Answer later customer comments with a second rule on *Issue commented*. The workflow then also needs public-comment filtering and a check that the bot never answers itself.
- **Requests raised on behalf of a customer.** Include the creator's attachments and creation comment (see *Limitation: requests raised on behalf of a customer*).
- **PDFs.** Extract their text, for example with n8n's *Extract from File* node, and add it to **Read Attachments**.
- **Quality loop.** Have agents rate posted replies, for example with a label `ai-reply-good` or `ai-reply-bad`, and review the bad ones alongside the recorded skills hash to see which skill needs work.
