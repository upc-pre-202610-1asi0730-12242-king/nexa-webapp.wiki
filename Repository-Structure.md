# Repository Structure

## Purpose

This page documents the organization of the `nexa-webapp` repository, providing a high-level overview of where various files and components reside.

## Root-Level Structure

The `nexa-webapp` repository is structured as a standard Vue 3 + Vite project, extended with support for a local mock API server and automated workflows.

```txt
nexa-webapp/
├── .github/             # GitHub action workflows and templates
├── public/              # Static files served directly (favicons, manifest, etc.)
├── server/              # Local mock API server (JSON-Server setup)
│   ├── db.json          # Mock database file
│   ├── routes.json      # Custom routing and endpoints mapper
│   └── start.sh         # Shell script to start the mock API server
├── src/                 # Main frontend source code (Clean Architecture)
├── .env.development     # Environment variables for development
├── .env.example         # Example environment template
├── .env.production      # Environment variables for production
├── firebase.json        # Firebase deployment configuration
├── package.json         # Project npm script definitions and dependencies
├── vite.config.js       # Vite build and server configuration
└── README.md            # Main developer-facing repository overview
```

## Folder Description

| Path | Description |
|---|---|
| `.github/` | CI/CD automation files, pull request and issue templates |
| `public/` | Assets served literally without processing by Vite (e.g. logos, assets, fonts) |
| `server/` | Mock API server configured using `json-server` to mock B2B responses on port 3000 |
| `src/` | Vue 3 Clean Architecture source code (Domain, Application, Infrastructure, Presentation) |
| `firebase.json` | Deployment configurations for Firebase Hosting |
| `package.json` | Project manifest documenting dependency versions, npm scripts, and metadata |
| `vite.config.js` | Dev server settings, alias mapping (`@` to `src`), and build plugins |

## Maintenance Rule

Whenever a new root folder is introduced or the project configuration is altered (such as moving hosting platforms or adding test directories), this repository architecture page must be updated to maintain sync with the physical directory layout.
