# Vibe

Vibe turns a short description of a web app into a runnable Next.js prototype. Start with a blank prompt or a template, then inspect the generated app and its files side by side with the project conversation.

**[Open Vibe](https://vibe-centuries.vercel.app/)** · [Run locally](#run-locally)

## Start your first project

![Vibe’s public desktop homepage. Marker 1 points to the prompt, marker 2 to the kanban template, and marker 3 to the submit arrow.](docs/images/vibe-desktop.png)

1. **Describe what someone should be able to do.** The first prompt accepts up to 500 characters. “Build a reading list with a title, author, and a Finished filter” gives the app a purpose, two fields and one action.
2. **Or choose a starting point.** Click **Build a kanban board**, for example, to fill the prompt with a request for draggable cards and add/remove actions. The chip fills the box; it doesn’t start generation. You can edit the wording first. Other starting points include a dashboard, file manager and store.
3. **Submit when you’re ready.** Use the up-arrow or press **Enter**. Creating a project requires signing in. The app stores the first message and opens a project conversation while a background job builds the prototype. Generation uses a model and a remote sandbox; you don’t need to submit anything just to explore the home screen.

### On a phone-sized screen

<img src="docs/images/vibe-mobile.png" width="340" alt="Phone-sized browser on Vibe’s public homepage. Marker 1 points to an example reading-list prompt and marker 2 to the submit arrow." />

1. **Type directly in the box.** The smaller layout hides the desktop template chips. The example above is typed into the real page, not a generated result.
2. **Use the same up-arrow to submit.** Nothing in these two screenshots was submitted. Both are browser captures of the public homepage with red pointers added; the second is a 390-pixel browser viewport, not a physical-device test.

## Work with the result

The following describes the signed-in [project workspace](src/modules/projects/ui/views/project-view.tsx). The guest screenshots above contain no account data.

| What you want to do | Where to go |
| --- | --- |
| Try the generated interface | Select the **Preview** card attached to a successful assistant reply, then open **Demo**. The app runs inside an embedded sandbox. Refresh reloads that preview; it doesn’t regenerate the project. |
| See how something was built | Select **Code**, choose a file in the tree and inspect its source. Use the copy button to copy the selected file’s contents. Switching between Demo and Code doesn’t submit a new request. |
| Compare different results | Select another reply’s Preview card to inspect that result’s files and sandbox URL. An older sandbox URL is not a permanent deployment. |
| Request another change | Describe one concrete adjustment in the project conversation. For the reading-list example, try “Add a count of unfinished books above the list.” Submitting adds a message to the same project and starts a new generation job. |
| Reopen a project later | Sign in to the same account and choose the project from **Your Vibes** on the homepage (headed with your first name). Projects, messages and generated file snapshots are stored in PostgreSQL. |

## Run locally

Use Node.js 22 with npm, a **development** PostgreSQL database, and a Clerk development application. To run generation, also configure Gemini and E2B, and run the local Inngest development server. Simply starting Next.js does not start the job runner.

1. Clone the repo and install the locked dependencies. The postinstall script generates the Prisma client.
   ```sh
   git clone https://github.com/Centurykoshi/Vibe.git
   cd Vibe
   npm ci
   ```
2. Create a local `.env` in the project root. Use your own development credentials; never commit this file.

   | Variable | Used for |
   | --- | --- |
   | `DATABASE_URL` | PostgreSQL connection for Prisma migrations and saved projects. |
   | `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` | Clerk sign-in and the current user’s project access. |
   | `GEMINI_API_KEY` | The [AgentKit Gemini adapter](https://agentkit.inngest.com/concepts/models) used for naming projects and generating prototypes. The configured model IDs are in the project router and worker. |
   | `E2B_API_KEY` | Running generated code inside an E2B sandbox. The worker requests the template `vibe-nextjs-codeai-100`; ensure the key can use it, or build an equivalent from [the template directory](sandbox-templates/nextjs) and update the template reference in the worker. |
3. Apply the checked-in migrations to the **development database**, then start the web app:
   ```sh
   npx prisma migrate deploy
   npm run dev
   ```
4. In another terminal, point the [Inngest development server](https://www.inngest.com/docs/local-development) at the app’s handler:
   ```sh
   npx inngest-cli@latest dev -u http://localhost:3000/api/inngest
   ```
   Open [localhost:3000](http://localhost:3000). Only try generation once your development keys, template access and provider quotas are ready. If the project opens but no result arrives, check that the handler is registered in the local Inngest server and inspect the job there.

## How the pieces fit

[The homepage form](src/modules/home/ui/components/project-form.tsx) sends the prompt to the [project router](src/modules/projects/servers/procedures.ts). The router saves the project under the signed-in user and emits `Code-Agent/run`. The [Inngest worker](src/inngest/functions.ts) runs the code-generation tools in E2B and writes a result with a preview URL and generated files, or an error message if it cannot produce a usable result. The [Prisma schema](prisma/schema.prisma) links each saved result to its message and project.

The interface uses Next.js, React, TypeScript and Tailwind CSS, with tRPC and TanStack Query for application data. Animated icons are by [Lordicon](https://lordicon.com/); the public app is hosted on Vercel.
