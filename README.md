# Real-Time Collaborative Code Editor

I built this because I was frustrated with how clunky it is to code with friends remotely. Screen sharing sucks, and most collaborative tools either don't support code execution or have terrible lag. This editor lets multiple people write and run code together in real-time.

## What it does

- Multiple people can edit the same file simultaneously
- See everyone's cursors and selections in real-time  
- Run code instantly and share the output with your team
- Supports Python, JavaScript, and Java execution
- Handles conflicts automatically when people edit the same line

## How it works

The tricky part was handling simultaneous edits without losing anyone's changes. I implemented Operational Transform (the same algorithm Google Docs uses) to merge edits from different users. When someone types, it gets sent to all other users through WebSockets and applied to their editor.

For code execution, I spin up Docker containers for each session to keep things secure and isolated. The output streams back to all users in real-time.

## Tech stack

**Frontend:** React, TypeScript, Monaco Editor (VS Code's editor), Tailwind CSS  
**Backend:** Node.js, WebSockets, Redis for session management  
**Infrastructure:** Docker for code execution, nginx for load balancing  

## What I learned

- Operational Transform is surprisingly complex - had to handle edge cases like users typing at the exact same position
- WebSocket scaling is hard - needed Redis pub/sub to sync state across multiple server instances  
- Security is crucial when executing user code - Docker sandboxing and resource limits prevent abuse
- Real-time UX requires careful thought about loading states and error handling

## Try it out

```bash
git clone https://github.com/yourusername/collaborative-code-editor
cd collaborative-code-editor
npm install
npm run dev
