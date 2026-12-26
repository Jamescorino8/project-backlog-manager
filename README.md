# Project Backlog Manager

A full-stack web app for running a small software project: create projects, manage their members, and track work as user stories in a backlog.

Built solo by James Corino with React, Express and MongoDB for ICSI 418Y (Software Engineering) at the University at Albany.

## Features

- **Accounts:** sign up and log in, with unique usernames
- **Projects:** create a project with a description, status and Project Lead
- **Members:** add or remove registered users on each project
- **Backlog:** create, edit, assign and delete user stories, each with a priority (High, Medium, Low) and a status (To Do, In Progress, Done)

## Rules the API enforces

- The Project Lead is added as a member automatically and can't be removed.
- A user can't be added to the same project twice.
- A story can only be assigned to a member of its project.
- A member can't be removed while any story in that project is assigned to them, including Done stories.
- A story can only be edited or deleted through the project it belongs to.

## Tech stack

| Part | Built with |
| --- | --- |
| Client | React, Vite |
| Server | Node.js, Express |
| Database | MongoDB (official Node.js driver) |

## Run locally

You need Node.js, npm and a MongoDB connection string.

```sh
git clone https://github.com/Jamescorino8/project-backlog-manager.git
cd project-backlog-manager
```

**1. Start the server**

```sh
cd server
npm install
```

Create `server/.env`:

```
MONGO_URI=your_mongodb_connection_string
```

```sh
node server.js
```

The server runs on port 9000.

**2. Start the client** in a second terminal, from the repo root:

```sh
cd client
npm install
npm run dev
```

Open the address shown in the terminal, usually `http://localhost:5173`.

## API

| Method | Route | Purpose |
| --- | --- | --- |
| POST | `/signup` | Create a user |
| POST | `/login` | Check a username and password |
| GET | `/api/users` | List users, without passwords |
| POST | `/api/projects` | Create a project |
| GET | `/api/projects` | List projects |
| GET | `/api/projects/:projectId/members` | List a project's members |
| POST | `/api/projects/:projectId/members` | Add a member |
| DELETE | `/api/projects/:projectId/members/:userId` | Remove a member |
| GET | `/api/projects/:projectId/stories` | List a project's stories |
| POST | `/api/projects/:projectId/stories` | Create a story |
| PUT | `/api/projects/:projectId/stories/:storyId` | Update a story |
| DELETE | `/api/projects/:projectId/stories/:storyId` | Delete a story |

Invalid input returns 400, missing records return 404, and conflicts such as a duplicate username return 409.

## Data model

| Collection | Fields |
| --- | --- |
| `users` | `f_name`, `l_name`, `username`, `password` |
| `projects` | `name`, `description`, `status`, `project_lead_id` |
| `projectMemberships` | `project_id`, `user_id` |
| `userStories` | `project_id`, `title`, `description`, `priority`, `status`, `assigned_user_id` |

Memberships have their own collection, so a user can belong to many projects and a project can have many users.

## Known limitations

This is a course project and isn't ready for real accounts:

- Passwords are stored as plain text. Use throwaway passwords only.
- Logging in checks the password but doesn't start a session, so the API routes aren't protected.
