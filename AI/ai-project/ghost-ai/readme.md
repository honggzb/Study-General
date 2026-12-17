
[Ghost-AI study](#top)

- [Project setup](#project-setup)
- [Prepare context \&\& feature-specs](#prepare-context--feature-specs)
- [Project coding](#project-coding)
- [Tools](#tools)
----------------------------------------------------------------------------------

- Architecture-first workflow, proper context management for AI agents, and a real app shipped with Next.js, Prisma, Postgres, TypeScript, and Tailwind
- liveblocks: realtime workflow
  - Liveblocks is a real-time collaboration infrastructure that enables developers to build multiplayer experiences. It provides robust APIs for presence, shared state, and text synchronization, allowing you to easily add collaborative features like cursors, whiteboard tools, and shared document editing to your apps
- Trigger.dev: AI design agent work on backend: so a user prompt results in real-time updates on the collaborative canvas, with visible AI presence and status
  - Trigger.dev is an open-source platform for orchestrating long-running background jobs and workflows. It allows developers to define jobs directly in their code that respond to webhooks, schedules, or events, handling retries, delays, and state management without the need for complex infrastructure
- https://github.com/adrianhajdin/ghost-ai

## Project setup

- `create next-app@latest .`
- cleanup this nextjs boilerplate. Strip globals.css down to just the Tailwind directives. Delete all SVGs in the public folder, but keep the favicon. Remove page.module.css. Replace page.tsx with a minimal component that just renders a centered div saying Ghost AI

## Prepare context && feature-specs

```
├── 📂 context/
│   ├── 📂 current-issues/
│   ├── 📂 feature-specs/
│   ├── 📄 ai-workflow-rules.md
│   ├── 📄 architecture-context.md
│   ├── 📄 code-standards.md
│   ├── 📄 progress-tracker.md
│   ├── 📄 project-overview.md
│   └── 📄 ui-context.md
├── 📄AGENTS.md
```

## Project coding

1. UI Primitive Components
   - read '\context\feature-specs\xxx.md', update 'progress-tracker.md' to mark this as in progress, then implement exactly as specified
   - ...
   - using these two components within a root layout
   - read this file and update the progress-tracker.md accordingly. Then implement feature exactly as specified in 03-auth.md
   - Review the screenshot and update the UI of the current application to align more closely with the provided design. The layout should use a 50/50 split between the left and right sections, with the left side featuring a distinct background color to differentiate it from the main page background. Additionally, update the typography to match the fonts specified in the UI guidelines.
   - Read current-issue.md and check the issue and fix it. After fix it marked it as pending to test.
2. auth
3. prisma+postgres
   1. `npm i prisma tsx @types/pg -D`
   2. `npm i dotenv pg @prisma/adapter-pg @prisma/client`
   3. `npx prisma init --output .../app/generated/prisma`
   4. add `DATABASE_URL` to `.env.local`
   5. edit 'prisma.config.ts'
   6. read this file and update the progress-tracker.md accordingly. Then implement auth feature exactly as specified in 05-prisma.md
4. access control
   1. 07, 08
5. liveblock(Realtime and sync for the agentic web) control
   - [Get started with React Flow using Liveblocks and Next.js](https://liveblocks.io/docs/get-started/nextjs-react-flow),
     - `npm install @liveblocks/client @liveblocks/react @liveblocks/react-ui @liveblocks/react-flow @xyflow/react`
     - Initialize the 'liveblocks.config.ts' file:   `npx create-liveblocks-app@latest --init --framework react`
     - `npx skills add liveblocks/skills`
   - [official prompt](https://liveblocks.io/docs/get-started)
6. Canvas UI(feature): 11-18
   - I'll pass along a screenshot of the current template layout. At the moment, it appears a bit too vertical, and the actual elements are not clearly visible. I'll also share another screenshot of the finished product so you can see how each card uses its space and displays the entire diagram or template that will be opened when selected. Please make the layout more similar to that version.
7. Avatar fueature: 19
8. ai Chat in right sidebar & Auto Save: 20-21
   - [use Vercel blob storage in NextJs](https://www.youtube.com/watch?v=-HSFV9ILFuk&t=286s)
   1. Install the SDK:  `npm i @vercel/blob` in your project.
   2. Create a Blob store:
	   - Dashboard: Open your project's Storage tab, click Create Storage, select Blob, choose Private or Public access, name the store, and check Add a read-write token env var to this connection before creating.
	   - go to '.env.local' tab --> click 'Copy Snippet' button
	   - https://vercel.com/honggzbs-projects/~/stores/blob/store_2oDa64KxPpKTC1Uy/manage-blobs
9. backend flow for design generation using `Trigger.dev`: 22
   1.  https://cloud.trigger.dev/orgs/personal-68d2/projects/ghost-ai-Lstl/env/dev
   2.  `npx trigger.dev@latest init -p proj_sxulvjcpxiwoqtarmgom`
   3.



## Tools

- https://github.com/adrianhajdin/ghost-ai
- Whisper flow - AI Voice Typing Tool
- clerk AI
- [liveblocks](https://jsm.dev/ghost-liveblocks)
- [CodeRabbit](https://jsm.dev/ghost-coderabbit): AI Code Review Tool(can integrate with github)
- [Trigger.dev](https://jsm.dev/ghost-triggerdev)
- [How The Top 1% of Engineers Architect Apps with AI | System Design & Architecture](https://www.youtube.com/watch?v=14RP8liACqo)
