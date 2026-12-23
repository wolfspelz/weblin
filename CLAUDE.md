# Claude Code Guidelines

## Hard Rule: No Undocumented Area Is Edited

This rule takes precedence over every other instruction in this file and over the user's request itself.

- It applies to **every** edit of product code under `n3qExt/` or `nine3q/`: code that determines what the running program does, and everything under `nine3q/Deployment/` (Dockerfiles, k8s manifests, ECS task definitions, `buildAll.sh`). No matter how small: commenting out a line, changing a constant, renaming something all count. There is no "trivial change" exception. "The user asked for exactly this" is not an exception either.
- It does **not** apply to edits that leave the program's behaviour unchanged: tests and test tooling, the build process (project files, `tsconfig.json`, webpack, npm scripts), and local or development configuration (`appsettings.Development.json`, launch settings, editor and linter config). If an edit in one of these files changes what the shipped program does, the rule applies.
- **Mandatory first step** of any task that may change code: list `docs/` and report, in the first message of the task, which document covers the affected area, or state explicitly that none does. Do not open, read or edit any source file before this report is made.
- If no document covers the affected area: **stop**. Do not edit. Say that the area is undocumented, then analyze the existing system together with the user and write the document in `docs/` first. Only after the document exists may the code change begin.
- Skipping the check, or editing undocumented code because the change "looks harmless", is a violation of this rule, not a judgement call. If it happens anyway, say so immediately and unprompted.
- **The only exception** is an explicit override by the user, in their own message, that names a reason. Form: "override the documentation requirement because <reason>". The reason is mandatory; an override without one, or a vague "just do it", does not count and the rule stands. The override applies to that single request only, never to later requests in the same session. When acting under an override, state in the reply that the rule was overridden and quote the reason, and the mandatory first step (reporting which document covers the area, or that none does) is still performed.
- Purpose: a shared, written understanding of the current architecture before it is changed.

## Commits
- **Never commit or push in any of the four repos (n3qExt, nine3q, docs, review) or in this root repo without an explicit instruction from the user in the current request.** An earlier instruction does not carry over to later changes.
- Do NOT add "Co-Authored-By: Claude" to commit messages
- Keep commit messages short: max 2 lines
- Do not ask whether to commit or push; never offer it as a next step. The user says when to commit or push.

## Hints
- in the folder, do not ask for these commands: wc, grep, ls, find

## Project Structure
-  there are 4 sub-repos, each with its own git (all under github.com/lupuslabs):
	- n3qExt: client: a browser extension that show avatars on web pages
	- nine3q: server: all the server code for 
		- the base services (config, url-mapping, meeting, chat) 
		- advanced features like item inventory and product web site
	- docs: repo n3qDocs: architecture documentation (see Documentation below)
	- review: repo n3qReview: AI-assisted code review workspace (see Code Review Workspace below)

## Running
- The extension is compiled by "npm run watch" and executed by reloading the browser extension in Chrome
  - do not run npm build except for compileability and for unit testing
  - tell me to run in (it usually runs anyway)
- The Server is run using the Visual Studio Solutions
	- n3q.sln for the Orleans silo
	- Web.ln for the 2 web projects
	- The Silo solution needs azurite to be running
	- Storage: Azure Table Storage holds grain state, item state and the silo log; in development this is azurite (UseDevelopmentStorage=true)
	- Clustering: production silos cluster via Redis (redis.n3q-prod:6379); development uses localhost clustering (Redis optional via Cluster.DevelopmentUseRedisClustering)
	- tell me to run/compile/retart the projects in MS Visual Studio
	- ompile and run only for compileability and for unit testing

### General Purpose
- **Social Web Layer:** Overlays avatars and interaction UI on any web page
- **Real-time Presence:** See other users browsing the same page
- **Rooms:** Each web page becomes a virtual room where users can meet

### Communication
- **Chat:** Real-time text chat within rooms
- **Direct Messages:** Private messaging between users
- **Video Conferencing:** Built-in video calls (VidconfWindow)
- **XMPP Integration:** Prosody server for messaging infrastructure

### Platform Support
- **Chrome Extension:** Manifest v3 compatible
- **Firefox Extension:** Separate build target

## Architecture Deep Dive

### Extension Architecture (n3qExt)

**Three-layer message passing:**
```
[Web Page DOM] ←→ [Content Script] ←→ [Background Service Worker]
                      ↑                        ↑
                  contentscript/           background/
                  (69 TS files)           (21 TS files)
```

**Key communication classes:**
- `BackgroundMessage.ts` / `ContentMessage.ts` - Message type definitions
- `BackgroundToContentCommunicator.ts` - Background → Content messaging
- `ContentToBackgroundCommunicator.ts` - Content → Background messaging
- `SimpleRpc.ts` - RPC framework for cross-context calls

**Content script key files:**
- `Room.ts` - Manages the virtual room state for current page
- `Avatar.ts` - Renders and animates user avatars
- `Entity.ts` - Base class for all visible entities
- `ChatConsole.ts` - Handles chat input/output
- `*Window.ts` files - UI windows (settings, chat, vidconf, etc.)

**Background script key files:**
- `background.ts` - Service worker entry point
- `Backpack.ts` - User inventory state
- `WebsocketManager.ts` - Server connection handling
- `RoomPresenceManager.ts` - Tracks which rooms user is in
- `ItemProvider.ts` - Fetches and caches item data

**Configuration:**
- `lib/Config.ts` - Central configuration (large file, ~2000+ lines)
- Settings stored via browser.storage API

### Backend Architecture (nine3q)

## Services
- `n3q.WebEx` (Base/) - Runtime configuration for the extension (port 80)
- `n3q.WebIt` (Items/) - Project web site, item management web service, item GUI iframes, WebSocket for real-time item updates (port 80)
- `n3q.Silo` (Items/) - Orleans Silo: distributed computing for stateful grains (ports 11111 silo-to-silo, 30000 client gateway)

**Deployment (nine3q/Deployment/):**
- `docker/` - Dockerfiles for silo, webit, webex, Redis and the prosody XMPP server
- `k8s/` - Kubernetes manifests (deployments, ingresses, Redis, secrets) for namespace n3q-prod
- `ecs/` - AWS ECS task definition for webex
- `buildAll.sh` - builds and pushes images, then rolls the k8s deployments

**Orleans Virtual Actor Model:**
```
[Web Services]  →  [Orleans Client]  →  [Orleans Silo]  →  [Storage]
(WebIt)                                 (Grains)           (Azure)
```

**Key Grains (Items/n3q.Grains/):**
- `UserGrain` - User profile and state
- `RoomGrain` - Room/page state and participants
- `InventoryGrain` - User's item collection
- `BlobGrain` - Binary data storage
- `PartnerGrain` - User partnerships
- `TextGrain` / `BlogGrain` - Content storage

### Data Flow Patterns

**User enters a page:**
1. Content script detects page load
2. Sends room URL to background
3. Background connects to XMPP for presence
4. Background notifies content of other participants
5. Content script renders avatars

**Item interaction:**
1. User action in content script
2. Message to background via ContentToBackgroundCommunicator
3. Background calls WebIt via WebSocket/HTTP
4. WebIt invokes Orleans grain
5. Grain updates state, persists to storage
6. Response flows back through chain & item updates via websocket

## Code Review Workspace

- `review/` holds the AI-assisted review setup for pull requests and branches of both code repos: criteria, lenses, the runbook, and the saved reports
- Trigger: `review <ext|server> <PR-number-or-branch> [lens] [modifiers]`; the agent rules are in [review/AGENTS.md](review/AGENTS.md), the human overview in [review/README.md](review/README.md)
- A review runs in a disposable clone under `review/work/` and only fetches into `n3qExt/` and `nine3q/`; it never checks out, edits or commits there
- A finished report is posted to the PR with `gh pr comment` and kept only locally under `review/reports/`, which is gitignored; reports are never committed

## Documentation

- Located in `docs/` at project root
- All documentation must be written in **English**
- Follow the writing conventions in [docs/README.md](docs/README.md), in particular one sentence per line with semantic line breaks
- The architecture gate for code changes is defined at the top of this file under "Hard Rule: No Undocumented Area Is Edited"
- The list of available documents is the index in [docs/architecture/README.md](docs/architecture/README.md#index)
