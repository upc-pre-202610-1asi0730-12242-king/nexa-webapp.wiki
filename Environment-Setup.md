# Environment Setup

## Requirements

Before running the project locally, make sure the following tools are installed:

- **Node.js** (v18 or higher recommended)
- **npm** (v9 or higher)
- **Git**

## Installation

Clone the repository:

```bash
git clone https://github.com/upc-pre-202610-1asi0730-12242-king/nexa-webapp.git
cd nexa-webapp
```

Install dependencies:

```bash
npm install
```

## Running the Application

`nexa-webapp` comes equipped with a concurrent execution script that starts both the Vite frontend dev server and the mock backend API concurrently.

### Run Front-End + Mock API Concurrently (Recommended)

To run the complete environment (frontend interface + mock database server at port 3000):

```bash
npm run dev:all
```

### Run Frontend Only

If you only want to start the Vite dev server (it will look for an active API endpoint on port 3000 or production):

```bash
npm run dev
```

### Run Mock API Only

If you only want to start the mock database JSON-Server on port 3000:

```bash
npm run mock:api
```

## Environment Variables

The project uses Vite-compatible environment variables. Create a local `.env.development` or `.env.local` file based on `.env.example`.

Example configuration:

```env
# Base API endpoint for infrastructure services
VITE_API_BASE_URL=http://localhost:3000
```

## Important Rule

Never commit real credentials, API keys, or private configuration files. Ensure `.env.local`, `.env.development`, and `.env.production` files containing sensitive details are ignored in `.gitignore`.
