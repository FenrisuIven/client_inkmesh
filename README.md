# Inkmesh: Web Client

**A real-time collaborative fiction-writing platform: writers co-author stories, build character galleries and chat in one workspace.**

This is the web front end, built with **Next.js 16, React 19, TypeScript, Tailwind CSS and shadcn/ui**. It talks to a NestJS API over REST and WebSockets (Socket.IO).

![Next.js](https://img.shields.io/badge/Next.js_16-000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?logo=socketdotio&logoColor=white)
![Auth0](https://img.shields.io/badge/Auth0-EB5424?logo=auth0&logoColor=white)

> **Inkmesh is a full-stack project split across four repositories:**
> **client** (this repo) · [api](https://github.com/FenrisuIven/api_inkmesh) · [services](https://github.com/FenrisuIven/services_inkmesh) · [contracts](https://github.com/FenrisuIven/contracts_inkmesh)

---

## Highlights

- **Real-time co-writing:** a shared draft per project, edited live by several people with a Quill rich-text editor. Changes go out as Quill Deltas over Socket.IO.
- **Live project chat:** each project has a chat room, with history loaded when you join.
- **Efficient document sync:** document edits are sent as minimal text diffs (common prefix and suffix removed), not the whole document, to keep requests small.
- **Character galleries:** create characters, upload images, choose whether each character is public or private, and link characters to projects.
- **Team management:** invite members to a project. Roles are Owner, Moderator and Writer.
- **Secure auth:** Auth0 login through the API, with the token stored in an HttpOnly cookie, so no tokens are kept in `localStorage`.
- **End-to-end type safety:** request and event types come from a shared `@inkmesh/contracts` package that the backend uses too.

## Features

| Area | What the user can do |
|---|---|
| **Dashboard** | See their projects, create new ones and open documents |
| **Documents** | Edit story documents. Changes are synced to the server in small diffs |
| **Draft mode** | Write in a shared live draft, seeing everyone's edits as they happen |
| **Chat** | Talk to collaborators in a chat sidebar inside the project |
| **Characters** | Browse public characters, manage their own, upload gallery images |
| **Members** | Add collaborators and manage which characters are linked to a project |

## Tech Stack

| Category | Technologies |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling / UI | Tailwind CSS 4, shadcn/ui, Radix UI, Framer Motion, Remix Icon |
| Editor | react-quill-new, quill-delta |
| Real-time | socket.io-client (custom `useDraftSocket` and `useChatSocket` hooks) |
| Auth | Auth0 (via the API), HttpOnly cookies, js-cookie |
| Shared types | `@inkmesh/contracts` (pnpm workspace package) |

## Architecture

```mermaid
flowchart LR
    C["Next.js client<br/>(this repo)"] -- "REST + Socket.IO" --> A["NestJS API gateway<br/>api_inkmesh"]
    A -- "TCP microservice messages" --> S["NestJS microservices<br/>services_inkmesh"]
    S --> DB[(PostgreSQL<br/>Drizzle ORM)]
    S --> GD[(Google Drive<br/>document & image storage)]
    A -. "OAuth 2.0" .-> AU[Auth0]
    K["@inkmesh/contracts"] -. "shared types" .- C & A & S
```

## Project Structure

```
app/
  dashboard/[projectId]/          # project overview
  dashboard/[projectId]/[docId]/  # document editor
  dashboard/[projectId]/draft/    # real-time shared draft
  characters/                     # public and personal character galleries
  hooks/                          # useDraftSocket, useChatSocket, useEditorSync
  lib/diff.ts                     # minimal text-diff algorithm used for sync
components/                       # app sidebar, chat sidebar, draft editor, dialogs
components/ui/                    # shadcn/ui components
```

## Getting Started

The client expects the other Inkmesh packages to sit next to it in a **pnpm workspace**, because it depends on `@inkmesh/contracts` with `workspace:*`.

```bash
pnpm install
pnpm dev        # http://localhost:3000
```

By default the client calls the deployed API. To use a local API, change `API_BASE_URL` in `app/lib/types.ts`.

## Author

**[Alona Mostova](https://github.com/FenrisuIven)**, Full-Stack Web Developer <!-- TODO: add your name and LinkedIn / portfolio link -->

