---
name: setup
description: First-time setup of the AI Kanban OS. Interviews the owner one question at a time, then fills in the board (vision, the Infrastructure business area, their own business areas with definitions of success, optional context, a first project and a few tasks), creates one folder per business area, and fills in the placeholders in AGENTS.md. Use when the owner says "set up", "setup", "get me started", "first-time setup" or "fill in my board", or has just copied the repo and duplicated the board template. Do NOT use to add one business area to a board that's already set up (that is new-area).
---

> AI Kanban OS (solo), created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com).

# Setup

Takes the owner from an empty board to a working one in one session. Ask one question at a time. There is no time limit: go at the owner's pace, and let people who know their answers move faster.

**The board's structure is fixed.** Fill in pages and add rows only. Never add, rename or delete a database, list, field, property or status option. If something seems to need a structure change, stop and tell the owner instead. ClickUp and Asana are the exceptions: setup builds their structure (see "ClickUp layout" and "Asana layout").

## 1. Connect the board

1. Ask which board tool they use: Notion, Asana or ClickUp.
2. Ask for the link to their own board. Work only on that board; never on the public template or anyone else's copy. A link on nickmillermarketing.notion.site is the public template, not their copy: ask them to duplicate it and send the link to the copy.
3. **Notion:** they should have duplicated the AI Kanban OS Notion template (link in `README.md`). If not, send them the link and wait for the link to their copy. Check that Claude Code's Notion connector can open that page and its Vision page and Business areas, Projects, Tasks and Context databases. If it can't: with Notion's hosted connector, ask them to sign in again through `/mcp` and pick the workspace where they duplicated the template; with a Notion API integration, ask them to add the integration under the page's ••• menu > Connections. Then check again.
4. **ClickUp:** check that Claude Code's ClickUp connector is signed in to their workspace; if not, ask them to sign in through `/mcp`. Ask which Space to use, and suggest an empty one. Create a new Space only with their yes. Setup builds everything there (see "ClickUp layout"), so don't ask them to build anything by hand. Tell them the Docs setup creates start private; to share one with a team, they open it, choose Share, then Share entire Doc, and set Access Level to Entire Workspace (this works on the free plan).
5. **Asana:** the layout needs Asana Advanced or above, because it uses portfolios, goals and tables. Ask which plan they're on. On Personal or Starter, stop: say the Asana setup needs Advanced (Asana's free trial starts on Advanced). Then check two connections:
   - **Asana connector (MCP):** builds projects, tasks and the Context tables. Check it's signed in to their workspace. If not, they register an "MCP app" in the Asana developer console (Asana doesn't register Claude Code by itself), set its redirect URL to exactly `http://localhost:8765/callback`, click Save, then sign in through `/mcp`. If the browser shows "connection refused" on the callback page, paste that address into the `/mcp` box straight away, before the sign-in times out.
   - **Asana personal access token:** builds what the connector can't: portfolios, goals, and adding projects to portfolios. They create one in the same Asana developer console ("Create new token") and save it themselves as `ASANA_ACCESS_TOKEN` in `.env`, or outside this folder. Never ask them to paste it into the chat. Read it only to call `app.asana.com`, and never print it. Check it with a read-only call before building anything.
   Ask which team the projects go in. Setup builds everything else (see "Asana layout").
   Portfolios, goals and tables belong to the whole workspace, not to a team, so a new team doesn't keep a board apart. Before the interview, search the workspace for a portfolio named "Business areas" (or "Domains", its name in older versions) and a goal starting "Vision:". If either exists, stop and ask the owner: this may already be set up (adding a business area is `new-area`), or it's an old board they want removed first (delete only with their yes).

Use the board tool's connector, not the browser.

### ClickUp layout

- **Statuses:** the Space uses to do, ready, in progress, blocked, done. Show the change as a dry run in step 3, and make it only after the yes. Rename the existing statuses rather than removing them. ClickUp saves status names in lower case and shows them capitalised.
- **Vision:** a Doc called "Vision" at Space level, pinned to the sidebar.
- **Business area:** a Folder, Infrastructure included. Folders can't hold a description, so each business area gets a Doc "<Area> - Context" in its Folder. The main page holds a "Definition of success" heading with the definition, then a "Context" heading with one line: "One sub-page per fact, under about 300 words, named 'Topic - Fact'." Each fact is a sub-page.
- **Project:** a List in its business area's Folder, with its definition of done in the List description under "Done when".
- **Task:** a ClickUp task in its project's List, status to do. Its description holds the current-state block and the done-when.
- **Docs:** create them as PERSONAL and pin them to the sidebar. Other settings fail with "Access denied" on the free plan. Create each Doc without a first page, then add a named page, so no blank page is left.
- There's no Context database and no sample in ClickUp.

### Asana layout

- **Vision:** a goal named "Vision: <one line>", with the full vision text in its description. Asana won't create a goal without a time period: ask the owner which one to use. An estimate is fine, and a long one is fine; they change it by hand later. The "Our mission" box on Asana's strategy map can't be read or written by the connector or the API, so it isn't used. The owner may paste the vision there by hand, but the Vision goal is the copy agents read.
- **Business area:** a portfolio named after the business area, inside a top-level portfolio "Business areas" that lists every business area. Create every portfolio public to the workspace, so the whole team can find the business areas.
- **Definition of success:** a goal named "<Area>: <definition of success>", a sub-goal of the Vision goal, with the business area's portfolio linked to it as supporting work. Same time-period question as the Vision goal. Create the Vision goal and every business area goal as workspace-level (company) goals, so everyone can see the definition of success.
- **Project:** an Asana project named "<Area> - <Project>" in its business area's portfolio, board view, sections To do, Ready, In Progress, Blocked, Done, with its definition of done in the project description under "Done when". Every project starts with its business area name, so it sorts next to its business area. Create it with privacy "private to team" (the team from step 1.5). After creating it, read it back and fix what Asana gets wrong (seen 2026-12-07):
  - Asana adds an empty "Untitled section" and can put the columns out of order. Check the sections read To do, Ready, In Progress, Blocked, Done; reorder them with the API (`POST /projects/<project>/sections/insert`) and delete the empty "Untitled section" (check it has no tasks first).
  - The privacy setting can stay "private" even when you ask for "private to team". If it reads "private", add it to the owner's by-hand list: open the project, choose Share, and give the team access.
- **Task:** an Asana task in its project's To do section. Its description holds the current-state block and the done-when. Check the tasks read back in the planned order; if not, move them with `POST /sections/<section>/addTask` and `insert_after`.
- **Context:** a table "<Area> - Context" (Knowledge > Tables) with a text field "Detail" and a Status field (Current, Archived). Create the two fields with the first table, then add those same fields to every other table; don't create new ones per table. One record per fact, under about 300 words, named "Topic - Fact" (for example "Customers - Who they are"); a topic is the group of records that share its name, so only records have a length limit. When a record passes 300 words, split it. When a fact goes out of date, set it to Archived rather than deleting it; agents can still read archived records. Big source documents go on their record as an attachment or a link, next to a short summary.
- **Not used:** Asana Pages (no connector or API access, so agents can't read them) and teams per business area (portfolios already group by business area; teams are only for access, and the owner can add them later).
- **By hand, after setup:** the API can't star things, so the owner stars the Business areas portfolio, the Vision goal and each Context table. Asana's default "first project" with placeholder tasks: offer to delete it, and delete it only with the owner's yes.
- **Links:** the API gives a link for projects (`permalink_url`) but not for goals or tables. Use these forms: goal `https://app.asana.com/0/goal/<goal>`, portfolio `https://app.asana.com/0/portfolio/<portfolio>/list`, table `https://app.asana.com/1/<workspace>/table/<table>`, team `https://app.asana.com/0/<team>/overview`.
- There's no sample in Asana.

## 2. Interview

Ask these in order, one at a time. Write down the owner's answers in their own words.

1. **About you.** Your name, and what you do in one line.
2. **The business.** Its name, and in a line or two what it sells and to whom.
3. **Vision.** Ask the four vision prompts (in Notion they're on the Vision page): what you're building and why; an ordinary great day 12 to 24 months from now; two or three signs you'll know it's working (ideally with numbers); what you won't do. Skip any they don't want to answer yet: in Notion, leave its prompt in place; in ClickUp and Asana, leave it out and list it in the report as left for later.
4. **Infrastructure business area.** Every setup has it (folder `areas/infrastructure`): the system itself (this repo, the board, the agents and tools). Offer the suggested definition of success, "An always-optimized system that keeps evolving and improving itself", and ask whether to keep it or change it.
5. **Your business areas.** What are the big areas of your work? (A brand, a product line, a client, your own marketing, finance.) For each one:
   - its name, plus a short folder name in lower-case with hyphens (suggest one and confirm it)
   - one line on what it covers, for the Business areas list in `AGENTS.md` (suggest one from what they said and confirm it)
   - its definition of success, ideally with a number and a timeframe. Check it serves the vision; if it seems to pull against it, say so.
6. **Context.** For each business area ask: "Anything else an agent should know about this business area?" (offers, customers, voice, key links, anything off-limits). Take whatever they give; don't push for everything. In ClickUp, the answers become fact sub-pages in the business area's Context Doc. In Asana, they become records in the business area's Context table. In Notion, ask whether they also want the Context database: separate pages for extra facts per business area, useful once a business area has more than fits on its page. Last, ask where they keep files for each business area (a folder or drive link); skipping is fine.
7. **First project.** Which business area needs attention first, and what is the first body of work there? Get the project's name and its definition of done.
8. **First tasks.** Break that project into two to four tasks, each small enough to finish, each with a one-line done-when. Suggest them from what the owner said and let them edit.
9. **The sample (Notion only).** The Notion template ships with a sample (the Newsletter business area, one project and two tasks). Ask whether to keep it for reference or delete it once their own rows are in.

## 3. Show the plan and get a yes

Show, in a short list:

- the Vision page text
- each business area (Infrastructure first) with its definition of success and status "Active"
- each business area's context, and whether it goes on the business area page or in Context database pages
- the first project, with its business area, definition of done and status "Planned", and its tasks, each with its project, business area and done-when, status "To do"
- one folder per business area: `areas/<folder-name>/` with `AGENTS.md`, `CLAUDE.md` and `context.md`
- the placeholders to fill in the top-level `AGENTS.md`
- what happens to the sample: kept, or deleted (deleting needs this yes)

For ClickUp, show the "ClickUp layout" with the owner's names instead, plus the status dry run. The "Active" and "Planned" statuses are Notion only, because ClickUp Folders and Lists have no status.

For Asana, show the "Asana layout" with the owner's names instead: the Vision goal and its time period (workspace-level), the Business areas portfolio, each business area's portfolio (public to the workspace) and goal, the Context tables with their first records, the first project and its tasks. Say which parts need Advanced, and list what the owner does by hand afterwards (starring, and the default project if they keep it).

Create nothing until the owner says yes. A yes covers only what was shown.

## 4. Create

**ClickUp:** instead of items 1 to 5, build the "ClickUp layout" in this order: statuses, Vision Doc, each business area's Folder and Context Doc with its fact sub-pages, the project List, the tasks. Write "Created with [owner]'s yes, YYYY-MM-DD" on each Context Doc's main page, the List description and each task. Items 6 and 7 are the same for every tool, with two ClickUp changes: in item 6, the business area's link and the context link are both its Context Doc; in item 7, the board link is the Space, and for Business areas, Projects, Tasks and Context write where they live (a Folder per business area, a List per project in its Folder, tasks in the List, a Context Doc in each Folder).

**Asana:** instead of items 1 to 5, build the "Asana layout" in this order: Vision goal, Business areas portfolio, each business area's portfolio and its goal (sub-goal of the Vision goal, portfolio linked as supporting work), each business area's Context table and records, the first project (added to its business area's portfolio) and its tasks. Use the personal access token for portfolios, goals and adding projects to portfolios; use the connector for everything else. Read each one back after creating it. Write "Created with [owner]'s yes, YYYY-MM-DD" in each goal description, the project description and each task. Delete the default project only if the owner said yes to that in step 3. Items 6 and 7 are the same for every tool, with these Asana links (forms under "Asana layout"): in item 6, the definition-of-success link is the business area's goal, the business area card is its portfolio, and the context link is its Context table; in item 7, the board link is the team, Business areas is the Business areas portfolio, and for Projects, Tasks and Context write where they live (an Asana project for each project, named "<Area> - <Project>", in its business area's portfolio, tasks in the project, a "<Area> - Context" table per business area).

1. **Vision:** replace the bracketed prompts on the Vision page with the owner's answers. Leave any prompt they skipped. If none are left, remove the intro line that says to replace the prompts in brackets.
2. **Business areas:** each business area page follows the layout of the Infrastructure and sample pages: a "Definition of success" heading, then a "Context" heading.
   - Infrastructure already exists. Under its "Definition of success" heading, put the owner's version if they changed it; if they kept it, remove only the "(Suggested. Change it to fit you.)" note. Then add "Set up with [owner]'s yes, YYYY-MM-DD" at the end of the page.
   - Add a row for each other business area, Status "Active", with its definition of success and its context under those headings, and "Created with [owner]'s yes, YYYY-MM-DD".
3. **Context database:** if they want it, add one page per business area with Status "Current", linked to its business area, holding the context answers that don't fit on the business area page, and link to it from the business area page. If they don't want it, leave it empty and tell them they can delete it themselves; nothing else depends on it. Never delete it for them.
4. **Project and tasks:** follow the layout of the sample project and tasks. Add the project (linked to its business area, Status "Planned", its definition of done under a "Done when" heading) and its tasks (linked to the project and the business area, Status "To do", done-when in the page body). Start each task with a short current-state block: not started, next step, no blockers, and one line on why it helps the project. Write "Created with [owner]'s yes, YYYY-MM-DD" in each.
5. **Sample:** delete the sample business area, project and tasks only if the owner said yes to that in step 3.
6. **Folders:** for each business area, Infrastructure included, copy `areas/_template/` to `areas/<folder-name>/`. Fill in its `AGENTS.md` (business area name, link to the business area's page, and the context link: the business area's Context page, or the business area page itself if they don't use the Context database) and `context.md` (the same context link, and the files location from the interview, or "None yet." if they skipped it). Under "Rules for this business area", add any rule the owner gave for that business area (for example from its off-limits answer). If there are none, write "None yet." under the heading instead of leaving it empty. In `context.md`, replace the example note with "YYYY-MM-DD Set up with the setup skill." Leave its `CLAUDE.md` as it is.
7. **`AGENTS.md`:** fill in "Who this is for" (owner, business, board tool and the links to the board, Business areas, Projects, Tasks and Context, and the Vision page; write "None" for Context if they don't use one). Replace the placeholder line under "Business areas" with one line per business area: name (`areas/<folder-name>`) - the one line from the interview.

If a step fails, stop, say what was and wasn't created, and don't retry anything that could make duplicates.

## 5. Check

Open the board and confirm: the Vision page is filled in, every business area has a definition of success, the project and tasks link to the right business area and project, and the tasks show on the board under To do. For ClickUp: the Vision Doc, each Context Doc with a definition of success, the project List and the tasks under "to do" are all there. For Asana: the Vision goal with the business area goals under it, each business area portfolio inside Business areas and linked to its goal, each Context table with its records, the first project in its business area's portfolio and its tasks under To do. Check the project's sections and task order, and its privacy. Then remind the owner to star the Business areas portfolio, the Vision goal and the Context tables, and, if the project still reads "private", to share it with the team. Confirm every folder exists and no `[placeholder]` is left in the top-level `AGENTS.md` or the new business area folders, except ones the owner chose to skip. Report anything that doesn't match.

## 6. Report and close

1. List what was created, with links, and any placeholders or vision prompts left for later.
2. Suggest the next step: say "Start work on my top priority items", or open the first task (give a clickable link to its page). Then close the session with `end-session`.
3. Offer to commit the new folders and `AGENTS.md` (show the files first; commit only with the owner's yes). If the folder isn't a git repo (for example it came from a ZIP), skip this and say so. Before any push, follow "Keep your copy private" in `AGENTS.md`.
4. Ask: "How did setup go?" Point them to [Nick Miller Marketing](https://nickmillermarketing.com) to leave feedback or get in touch.
