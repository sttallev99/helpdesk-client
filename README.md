# HelpDesk Client (Angular)

Angular 19 front end for the HelpDesk API: a support ticket system with customer, agent and admin roles, plus Ava, an AI support assistant that customers can talk to by voice or text chat.

**Live demo:** https://wonderful-coast-071eafc0f.3.azurestaticapps.net

## Demo accounts

Shared demo logins for the live site - anyone with this README can use them, so don't put anything private in their tickets.

| Role | Email | Password |
|------|-------|----------|
| Customer | `customer@helpdesk.app` | `Customer123!` |
| Agent | `agent@helpdesk.app` | `Agent1234!` |

Try both sides: raise a ticket as the customer (or ask Ava to open one), then log in as the agent to claim it, reply or add an internal note, and change its status. You can also register your own customer account. The admin account isn't shared.

> The first request after a quiet period can take 30-60 seconds while the free-tier API and database wake up.

## Tech stack

- **Angular 19:** standalone components, signals, lazy-loaded routes, functional guards and interceptors
- TypeScript, SCSS, RxJS
- ElevenLabs Agents widget (`<elevenlabs-convai>`) for the voice and chat assistant
- Azure Static Web Apps + GitHub Actions for hosting and CI/CD

## The full system

```
helpdesk-client (this repo)  ──REST + JWT──►  helpdesk-api (.NET 10)
        │                                            ▲
        │ <elevenlabs-convai> widget                 │ REST + JWT
        ▼                                            │
ElevenLabs agent "Ava"  ──webhook tools──►  helpdesk-agent (Node.js)
```

| Repository | Role |
|------------|------|
| `helpdesk-api` | .NET 10 REST API: Clean Architecture, MediatR, EF Core, JWT/Identity |
| `helpdesk-client` | Angular UI for customers, agents and admins; hosts the AI widget |
| `helpdesk-agent` | Tool server that lets the ElevenLabs agent read and change tickets |

## Features by role

| Role | Pages |
|------|-------|
| Customer | My tickets (filter + paginate), create ticket, ticket detail (edit while open, reply, reopen when Resolved/Closed), AI support assistant |
| Agent | All tickets with "unassigned only" / "assigned to me" filters, claim, change status, public replies and internal notes |
| Admin | Everything agents can do, plus assign tickets, the Admin page (report summary, change user roles, manage categories) |

> Role checks in the client (`core/auth.guards.ts`, hidden buttons) are UX only; the API enforces all authorization.

## AI support assistant (voice + chat)

Logged-in customers see a support button in the bottom corner. It opens Ava, an agent built in ElevenLabs Agents, who can:

- answer questions about the service from a knowledge base (RAG);
- list the customer's tickets and tell the status of a ticket, including the last reply from support;
- open a new ticket after confirming the details, or add information to an existing ticket instead of creating a duplicate;
- reopen a resolved or closed ticket;
- hand the conversation to a human agent by creating a High-priority escalation ticket.

The same agent works in voice (speech-to-text → LLM → text-to-speech) and in text chat, with separate rules in the system prompt for each channel. The ticket actions go through `helpdesk-agent`, so the model never sees a token or a password.

**How it's wired in this repo:**

- `src/index.html` loads the widget script from `https://unpkg.com/@elevenlabs/convai-widget-embed`.
- `app.component.html` renders `<elevenlabs-convai agent-id="...">`. `AppComponent` declares `CUSTOM_ELEMENTS_SCHEMA` so Angular accepts the web component.
- The widget is shown only to the demo customer (`customer@helpdesk.app`), because the agent currently acts as that one account. Per-user identity is the next planned step (see the `helpdesk-agent` README).
- The site's hostname is on the agent's allowlist in ElevenLabs, so the widget can't be embedded on other domains.

**Try it:** log in as the demo customer, open the assistant and say or type, for example, *"What's the status of my tickets?"* or *"I can't download my invoices"*.

## How it connects to the API

- All calls go to the relative path `/api/v1/...` (`src/environments/environment.ts`).
- In development, the Angular dev server proxies `/api` to `http://localhost:5146` (the API's `http` launch profile) - see `proxy.conf.json`, wired up in `angular.json` under `serve.options.proxyConfig`. The browser only ever talks to `localhost:4200`, so the API needs no CORS configuration.
- Login/register return a JWT, stored in `localStorage` and attached as `Authorization: Bearer ...` by `core/auth.interceptor.ts`. A 401 on an authenticated call logs the user out. Roles come from `GET /api/v1/auth/me`.
- API errors (ProblemDetails / validation errors) are turned into readable messages by `core/problem-details.ts`.

## Running

**Prerequisites:** Node 20.11+ and the API set up per its README (user secrets, LocalDB).

`npm run api` expects the API checked out next to this folder as `SupportTicketSystem`:

```bash
git clone https://github.com/sttallev99/helpdesk-api.git SupportTicketSystem
git clone https://github.com/sttallev99/helpdesk-client.git
cd helpdesk-client
```

```bash
npm install
npm run dev:all   # starts the API (dotnet run, http profile) and the Angular dev server together
# or separately:
npm run api       # API on http://localhost:5146
npm start         # client on http://localhost:4200
```

Open http://localhost:4200. Log in with the seeded admin (`SeedAdmin:*` user secrets) or register a new customer.

> The AI widget only loads on hostnames on the agent's allowlist in ElevenLabs. `localhost` isn't accepted there, so to test the widget locally add `127.0.0.1` to the allowlist and open http://127.0.0.1:4200, or test it on the deployed site.

## Layout

```
src/app/
  core/    models (mirror the API DTOs), AuthService, auth interceptor + guards, HelpDeskApiService, problem-details
  pages/   login, register, ticket-list, ticket-new, ticket-detail, admin
  app.component.*   shell: navigation, router outlet, ElevenLabs widget
src/environments/   environment.ts (dev, relative /api/v1) and environment.prod.ts (Azure API URL)
public/             static files, staticwebapp.config.json
```

## Deployment

Live at https://wonderful-coast-071eafc0f.3.azurestaticapps.net (Azure Static Web Apps, Free plan). Demo logins are in [Demo accounts](#demo-accounts).

- `npm run build` is a production build: `angular.json` swaps in `src/environments/environment.prod.ts`, which points `apiBaseUrl` at the API on Azure App Service (`https://helpdesk-api-sttallev99.azurewebsites.net/api/v1`). The API allows this site's origin through its `Cors:AllowedOrigins` setting.
- `public/staticwebapp.config.json` rewrites unknown paths to `index.html`, so deep links like `/tickets/<id>` work.
- `.github/workflows/deploy.yml` builds and uploads `dist/helpdesk-client/browser` on every push to `main`, using the `AZURE_STATIC_WEB_APPS_API_TOKEN` repository secret.
- If the API moves, update `environment.prod.ts` and the API's `Cors__AllowedOrigins__0` app setting together.
