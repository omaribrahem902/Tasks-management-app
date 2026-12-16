# Taskly

Taskly is a project and task management web app for small teams. Create projects, break the work down into epics and tasks, track progress on a drag-and-drop Kanban board, and invite teammates by email.

It is a single-page React app that talks directly to a [Supabase](https://supabase.com/) backend for authentication, data, and server-side functions.

<h2>📸 Screenshots</h2>
<h3>Authintication</h3>
<p align="center">
  <img src="./screenshots/login.png" width="48%" />
  <img src="./screenshots/signup.png" width="48%" />
</p>
<h3>Projects</h3>
<img src="./screenshots/projects.png" width="100%" />

<h3>Epics</h3>
<img src="./screenshots/epics.png" width="100%" />

<h3>Project Tasks</h3>
<img src="./screenshots/project-tasks.png" width="100%" />

<h3>Edit Tasks</h3>
<img src="./screenshots/edit-task-modal.png" width="100%" />

<h3>Project Members</h3>
<img src="./screenshots/project-members.png" width="100%" />

<h3>Invite Member</h3>
<img src="./screenshots/invite-member.png" width="100%" />

**Live demo:** https://tasks-management-app-rosy.vercel.app/

## Features

- **Authentication**: sign up, log in, forgot password, and reset password flows via Supabase Auth, with protected routes that redirect to login and bring you back afterward.
- **Projects**: create, edit, and browse your projects with pagination.
- **Epics**: group related work into epics, view them in a responsive desktop or mobile layout, and open a detail modal to edit an epic, change its assignee, and see its tasks.
- **Tasks**:
  - **Board view**: Kanban columns by status with drag-and-drop to move tasks between columns.
  - **List view**: a sortable table of tasks, switchable from the header (`?view=list`).
  - Search tasks by title, filter by status, and open any task in a modal to edit its assignee, status, due date, description, and epic.
- **Team collaboration**: view project members, invite people by email, and accept invitations through a shareable link (`/invite?token=...`).
- **Eight task statuses**: `TO_DO`, `IN_PROGRESS`, `BLOCKED`, `IN_REVIEW`, `READY_FOR_QA`, `REOPENED`, `READY_FOR_PRODUCTION`, `DONE`.
- **Responsive UI** with mobile-specific lists, a mobile footer navigation, and loading skeletons throughout.

## Tech Stack

| Area | Tools |
| --- | --- |
| Framework | React 19, TypeScript, Vite |
| Routing | React Router 7 |
| Backend | Supabase (Auth, PostgREST, RPC functions) |
| Server state | TanStack Query |
| Client state | Redux Toolkit (user), Zustand (current project, selected task/epic, members) |
| Forms and validation | React Hook Form, Zod |
| Styling | Tailwind CSS 4, shadcn/ui, Radix UI, class-variance-authority |
| Drag and drop | Atlassian Pragmatic Drag and Drop |
| UI extras | Lucide icons, react-hot-toast, Geist and Inter fonts |
| Tooling | ESLint 9, typescript-eslint |
| Deployment | Vercel (SPA rewrite config included) |

## Getting Started

### Prerequisites

- A current Node.js LTS release
- npm or pnpm (the repo contains both `package-lock.json` and `pnpm-lock.yaml`)
- A Supabase project (see [Backend setup](#backend-setup))

### Installation

```bash
git clone https://github.com/omaribrahem902/Tasks-management-app.git
cd Tasks-management-app
npm install        # or: pnpm install
```

### Environment variables

Create a `.env` file in the project root:

```env
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_API_KEY=your-supabase-anon-key
VITE_APP_URL=http://localhost:5173
```

| Variable | Required | Description |
| --- | --- | --- |
| `VITE_SUPABASE_URL` | Yes | Your Supabase project URL. |
| `VITE_SUPABASE_API_KEY` | Yes | Your Supabase public **anon** key. Never use the service-role key in a frontend app. |
| `VITE_APP_URL` | No | Base URL used to build invitation links. Falls back to `window.location.origin`. |

`.env` files are git-ignored.

### Run the app

```bash
npm run dev
```

Then open <http://localhost:5173>.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server with hot reload. |
| `npm run build` | Type-check with `tsc -b` and create a production build in `dist/`. |
| `npm run preview` | Serve the production build locally. |
| `npm run lint` | Run ESLint across the project. |

## Backend Setup

The Supabase schema (tables, row-level security policies, and functions) is **not included in this repository**. The frontend expects the following to exist in your Supabase project:

- **Tables:** `projects`, `epics`, `tasks`
- **Views or tables read by the app:** `project_tasks`, `project_epics`
- **RPC functions:**
  - `get_projects(limit, offset)`: paginated list of the current user's projects
  - `get_project_members`: members of a project
  - `invite_member(p_email, p_project_id, p_app_url, p_base_url)`: creates and sends an invitation
  - `accept_invitation(p_token)`: adds the current user to the project

Also enable email/password sign-in in **Supabase → Authentication**, and add your app URL and `/create-new-password` to the allowed redirect URLs so password reset emails work.

> _Tip for contributors: consider exporting the schema with the Supabase CLI (`supabase db dump`) and committing it to a `supabase/` folder so the project is easy to reproduce._

## Project Structure

```
src/
├── main.tsx, App.tsx, AppRoutes.tsx   # Entry point, providers, route table
├── auth/                              # Login, signup, forgot/reset password, logout
├── AuthContext/                       # Auth context and user data loading
├── components/                        # Shared UI: Navbar, Sidebar, Pagination, forms, ...
│   └── ResuableForm/                  # Config-driven form components
├── hooks/                             # useDebounce, useIsMobile, project epics/members hooks
├── pages/
│   ├── projectsPages/                 # Projects list
│   ├── addNewProjectpage/             # Create project
│   ├── editProject/                   # Edit project
│   ├── projectEpics/                  # Epics list, epic modal, epic tasks
│   ├── createNewEpic/                 # Create epic
│   ├── projectTasksPage/              # Board view, list view, task modal
│   ├── addNewTaskPage/                # Create task
│   ├── members/                       # Members list and invite modal
│   └── acceptInvitation/              # Invitation acceptance
├── stores/                            # Redux store and Zustand stores
├── schemas/                           # Shared Zod schemas
├── services/, utils/                  # API helpers, session handling, route guard
├── lib/utils.ts                       # Tailwind class helper (cn)
└── supabase-client.ts                 # Supabase client setup
```

### Routes

| Path | Access | Page |
| --- | --- | --- |
| `/login`, `/signup` | Public | Authentication |
| `/forgot-password`, `/create-new-password` | Public | Password reset |
| `/invite` | Public | Accept a project invitation |
| `/project` | Private | Projects list (default landing page) |
| `/project/add` | Private | Create project |
| `/project/:projectId/edit` | Private | Edit project |
| `/project/:projectId/tasks` | Private | Task board (add `?view=list` for the list view) |
| `/project/:projectId/tasks/new` | Private | Create task |
| `/project/:projectId/epics` | Private | Epics list |
| `/project/:projectId/epics/new` | Private | Create epic |
| `/project/:projectId/members` | Private | Members and invitations |

## Deployment

The repo includes a `vercel.json` that rewrites all paths to `index.html`, so client-side routing works on Vercel.

1. Import the repository into Vercel.
2. Add the environment variables listed above.
3. Use the default Vite settings (build command `npm run build`, output directory `dist`).

Any static host works as long as it is configured with the same SPA fallback.

## Contributing

Contributions are welcome. Fork the repo, create a feature branch, run `npm run lint` and `npm run build` before opening a pull request.

## License

_No license file is present yet. Add one (for example MIT) and update this section._

## Author

Built by [omaribrahem902](https://github.com/omaribrahem902).
