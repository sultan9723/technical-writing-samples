# Try the TellSmith demo

This demo replays a recorded sample call about refund approvals. You can watch the whole process without a real client or a real CRM. The concept page uses a lead-routing example, and this demo uses a refund one, as a second demonstration of the same loop.

## What you'll need

- Node.js, the current long-term support (LTS) version, with npm
- A terminal
- A browser
- Git (optional — see step 2 for the alternative if you don't have it)

Tested on Windows.

## Steps

1. Open the TellSmith repository on GitHub: [github.com/sultan9723/TellSmith](https://github.com/sultan9723/TellSmith).
2. Click the green Code button, make sure HTTPS is selected, and copy the URL. No Git? Click Download ZIP on the same menu, unzip it, and continue from step 5.
3. Open a terminal in the folder where you want the project.
4. Run `git clone https://github.com/sultan9723/TellSmith.git`. You'll get a new TellSmith folder.
5. Open the TellSmith folder in VS Code (or any editor you like), then open its terminal.
6. Run `cd apps/web` — this moves you into the web app folder, where the demo lives.
7. Run `npm install` (or `npm.cmd install` on Windows) — this downloads the packages the demo needs.
8. Run `npm run dev` (or `npm.cmd run dev` on Windows) — this starts the demo on your computer.
9. Open `http://localhost:3000/demo` in your browser. The page opens on a sample call titled "Northwind Supply · Refund approvals." The transcript panel first shows "The call is starting…", then streams in a conversation between three people on the call — the client, a colleague, and you as the engineer.
10. Each requirement appears with Approve, Needs work, and Drop buttons. Any requirement without solid evidence is marked Needs evidence and can't be approved yet.
11. Approve the requirements, then click Send to build. The build runs five sample cases and draws a preview of the planned n8n workflow — this is a drawing in the style of n8n, not a live n8n run.

## Troubleshooting

- If the page doesn't load, another program may be using port 3000. Check the terminal output — it may show a different port, such as 3001. Open that address instead.
- If `npm install` fails, make sure you have the current long-term support (LTS) version of Node.js.
- npm may report warnings or vulnerabilities after install. They didn't stop the demo from running, but review them before using the code anywhere else.

## Commands, in order

| Command | What it does |
|---|---|
| `git clone https://github.com/sultan9723/TellSmith.git` | Copies the project to your computer |
| `cd apps/web` | Moves into the web app folder, where the demo lives |
| `npm install` | Downloads the packages the demo needs |
| `npm run dev` | Starts the demo on your computer |
