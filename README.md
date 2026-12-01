# Runner Circle

> **Project status: React + GraphQL workout community prototype.**  
> Runner Circle is a frontend application for sharing running and walking workouts. It demonstrates a React interface integrated with a local GraphQL API through Apollo Client, alongside a small REST-based JSON Server workflow for profile and account forms.

## Overview

Runner Circle is a workout community feed where users can browse activity posts, filter workouts by category, create new posts, and manage a basic profile. The interface includes login and registration screens, desktop and mobile navigation, workout cards, and forms for entering workout metrics.

The application is built with React and Vite. Apollo Client communicates with a local `json-graphql-server` instance for feed queries and mutations. Some account and profile operations use a separate local JSON Server REST endpoint.

## Technology stack

- **React 19** — component-based user interface
- **JavaScript (ES modules)**
- **Vite 7** — development server and production build
- **Apollo Client 4** — GraphQL queries, mutations, and normalized cache
- **GraphQL 16** — query and mutation language
- **json-graphql-server** — local GraphQL backend backed by JavaScript data
- **JSON Server** — local REST API for user/profile operations
- **Tailwind CSS 3** — utility-first styling
- **Material UI 7** — icons and selected UI components
- **Emotion** — styling engine used by MUI
- **ESLint 9** — linting

## Features implemented

### Workout feed

- Displays workout posts in a responsive card grid.
- Shows workout duration, distance, calories, heart rate, user name, and description.
- Filters feed entries by workout category (running or walking).
- Displays loading and error states while retrieving feed data.
- Deletes feed posts through a GraphQL mutation.
- Updates/refetches Apollo Client query data after feed mutations.

### Create workout posts

- Provides a form for entering workout details:
  - Duration
  - Distance
  - Pace
  - Calories
  - Elevation
  - Heart rate
  - Description
  - Workout type (running or walking)
- Creates a feed entry through a GraphQL mutation.
- Returns to the feed after a successful submission.

### Login and registration screens

- Includes login and registration forms.
- Checks submitted credentials against the local JSON Server user record.
- Validates that registration passwords match and meet a minimum length.
- Creates a user record through the local REST endpoint.

These are demonstration flows only; they do not provide production authentication or session management.

### Profile editing

- Loads the profile from the local JSON Server REST endpoint.
- Allows editing name, username, email, phone, city, state, and bio.
- Submits profile changes through a REST `PUT` request.

### Responsive navigation and reusable UI

- Desktop sidebar and mobile bottom navigation.
- Shared header and layout components.
- Reusable form controls, buttons, cards, dropdowns, and error messages.
- Floating action button to start a new workout post.

## Architecture and data flow

### GraphQL feed

Apollo Client is initialized in `src/main.jsx` and provided to the React application. Its HTTP link points to the local GraphQL server at `http://localhost:3001`.

GraphQL operations are grouped by purpose:

- `database/graphql/query/feed.js` — all feed entries and category-filtered feed entries.
- `database/graphql/mutation/feed.js` — create and delete feed posts.
- `database/json-graphql-server.js` — local user and feed data used by the GraphQL server.

The feed and new-post pages use Apollo's `useQuery` and `useMutation` hooks. Mutations also refetch queries and include cache update logic.

### REST account/profile requests

The login, registration, and profile forms call JSON Server directly at `http://localhost:3001/user`. This is a separate REST workflow from the GraphQL feed.

### Frontend organization

- `src/pages/` — feed, login, registration, new-post, and profile screens.
- `src/components/layout/` — header, navigation, sidebar, and page layouts.
- `src/components/forms/` — login, registration, profile, and workout forms.
- `src/components/ui/` — reusable controls and workout card.
- `database/graphql/` — GraphQL query and mutation definitions.
- `database/` — local mock data and server configuration.

## Getting started

### Prerequisites

- Node.js
- npm

### Install dependencies

```bash
npm install
```

### Start the GraphQL server

In one terminal, run:

```bash
npm run server:json-graphql
```

The local GraphQL server listens on `http://localhost:3001`.

### Start the frontend

In a second terminal, run:

```bash
npm run dev
```

Vite will print the local development URL, typically `http://localhost:5173`.

> **Note:** The login, registration, and profile screens use JSON Server REST endpoints on the same port. To use those flows, start the JSON Server with `npm run server:json-server` instead of the GraphQL server. Both server scripts use port 3001, so they cannot run simultaneously as currently configured. The feed's GraphQL operations require the GraphQL server.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server. |
| `npm run build` | Creates a production build in `dist/`. |
| `npm run preview` | Previews the production build locally. |
| `npm run lint` | Runs ESLint. |
| `npm run server:json-graphql` | Starts the local JSON GraphQL server on port 3001. |
| `npm run server:json-server` | Starts the local JSON Server REST API on port 3001. |

## Current limitations and improvement opportunities

The following points are based on the inspected source code:

- **Demo authentication only:** credentials are compared against a local JSON record. There is no secure authentication provider, password hashing, session/token handling, or protected-route mechanism.
- **Local-only backend:** the GraphQL and REST endpoints are hard-coded to `localhost:3001`; no deployed backend or production configuration is included.
- **Two server modes share one port:** the GraphQL and REST server scripts both use port 3001 and therefore need to be run separately. As a result, feed functionality and account/profile REST functionality are not available together with the current scripts.
- **Profile and feed use different APIs:** profile/account operations use JSON Server REST endpoints, while feed operations use GraphQL.
- **Profile state is not session-aware:** the current implementation uses a fixed local user record rather than the identity of the logged-in user.
- **Workout form field mismatch:** the new-post handler reads `formData.caloraias`, while the form state field is named `calorias`. The calories value can therefore be missing from the created post.
- **Some workout form fields are not persisted:** pace and elevation are collected by the form but are not included in the GraphQL mutation payload.
- **Navigation is local component state:** page selection is managed inside `App.jsx`, rather than through URL-based routing.
- No automated test suite or test script was identified in the package configuration.

These constraints mean the repository is best understood as a learning/prototype application rather than a production-ready social fitness platform.

## Learning outcomes demonstrated

- Building a multi-screen React application with reusable components.
- Managing forms and UI state with React Hooks.
- Integrating Apollo Client with a GraphQL API.
- Writing GraphQL queries and mutations.
- Working with Apollo Client cache updates and query refetching.
- Implementing category-based feed filtering.
- Combining GraphQL and REST API integrations in one frontend.
- Creating responsive layouts with Tailwind CSS.
- Separating pages, layout components, forms, and reusable UI controls.

## Project context

The repository name indicates this is part of an Alura practice collection, but the inspected README and source code do not identify a specific course or tutorial. The documentation therefore describes the implemented application without attributing it to a particular course or claiming that the design was independently conceived.
