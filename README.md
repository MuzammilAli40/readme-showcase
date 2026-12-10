# Nexavative

A full-stack website and content platform built with **Next.js** and **Strapi**. The frontend delivers Nexavative’s public-facing pages, while Strapi provides a flexible CMS for services, blog posts, news, case studies, resources, media, and dynamic page content.

## Tech Stack

### Frontend

- Next.js 16
- React 19
- TypeScript
- Tailwind CSS 4
- shadcn UI
- Framer Motion
- Lucide React
- Strapi Blocks React Renderer
- ESLint

### Backend

- Strapi 5
- PostgreSQL
- SQLite for local development
- Cloudinary media provider
- TypeScript
- REST API

## Repository Structure

```text
Nexavative/
├── backend/
│   ├── config/                  # Strapi server, database, API and plugin config
│   ├── database/migrations/      # Optional database migrations
│   ├── public/uploads/           # Locally stored media
│   ├── scripts/                 # CMS maintenance and synchronization scripts
│   └── src/
│       ├── api/                 # Content types, controllers, routes and services
│       ├── components/          # Shared dynamic-zone components
│       ├── admin/               # Custom Strapi admin configuration
│       ├── plugins/             # Custom Strapi plugins
│       └── index.ts             # Strapi bootstrap entry point
├── frontend/
│   ├── public/images/           # Static images
│   ├── scripts/                 # Frontend maintenance scripts
│   └── src/
│       ├── app/                 # Next.js App Router pages
│       ├── components/          # Page and reusable UI components
│       ├── hooks/               # React hooks
│       ├── lib/strapi/          # Strapi API client
│       └── lib/data/            # Static and fetched data helpers
└── README.md
```

## Prerequisites

- Node.js 20–24
- npm 6 or later
- PostgreSQL 16+ for production or shared environments
- Git
- A Cloudinary account for production media storage, if used

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd Nexavative
```

### 2. Install backend dependencies

```bash
cd backend
npm install
cp .env.example .env
```

### 3. Install frontend dependencies

```bash
cd ../frontend
npm install
cp .env.example .env
```

## Backend Environment Variables

Configure `backend/.env` before starting Strapi.

```dotenv
HOST=0.0.0.0
PORT=1337

APP_KEYS="key-1,key-2,key-3,key-4"
API_TOKEN_SALT=replace-with-a-random-secret
ADMIN_JWT_SECRET=replace-with-a-random-secret
TRANSFER_TOKEN_SALT=replace-with-a-random-secret
JWT_SECRET=replace-with-a-random-secret
ENCRYPTION_KEY=replace-with-a-random-encryption-key

DATABASE_URL=
DATABASE_SCHEMA=public

CLOUDINARY_NAME=
CLOUDINARY_KEY=
CLOUDINARY_SECRET=
CLOUDINARY_FOLDER=nexavative

CORS_ORIGIN=http://localhost:3000
```

Generate a unique, strong value for each secret. Never commit real credentials or `.env` files.

## Frontend Environment Variables

Configure `frontend/.env`:

```dotenv
STRAPI_URL=http://127.0.0.1:1337
STRAPI_API_TOKEN=
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

| Variable | Description |
|---|---|
| `STRAPI_URL` | Base URL of the Strapi server |
| `STRAPI_API_TOKEN` | Server-side read-only Strapi API token |
| `NEXT_PUBLIC_SITE_URL` | Public canonical frontend URL |

Keep `STRAPI_API_TOKEN` server-side. Do not prefix it with `NEXT_PUBLIC_`.

## Database Setup

### SQLite for Local Development

Leave `DATABASE_URL` empty to use SQLite. Strapi will create:

```text
backend/.tmp/data.db
```

This requires no separate database installation.

### PostgreSQL

Create a PostgreSQL database and user:

```sql
CREATE DATABASE nexavative;
CREATE USER nexavative_user WITH ENCRYPTED PASSWORD 'replace-with-a-secure-password';
GRANT ALL PRIVILEGES ON DATABASE nexavative TO nexavative_user;
```

Set `backend/.env`:

```dotenv
DATABASE_URL=postgresql://nexavative_user:replace-with-a-secure-password@localhost:5432/nexavative
DATABASE_SCHEMA=public
```

Optional settings include `DATABASE_POOL_MIN`, `DATABASE_POOL_MAX`, and `DATABASE_CONNECTION_TIMEOUT`.

## Database Migrations and Schema Changes

Strapi content types and dynamic-zone components are stored in:

```text
backend/src/api/
backend/src/components/
```

Custom SQL migrations may be placed in:

```text
backend/database/migrations/
```

After changing content schemas:

```bash
cd backend
npm run develop:clean
```

For a normal restart:

```bash
npm run develop
```

For environment changes, use Strapi export, import, or transfer tools instead of copying SQLite or PostgreSQL files directly.

## Cloudinary Setup

Cloudinary is optional for local development. For production:

1. Create a Cloudinary account.
2. Copy the cloud name, API key, and API secret.
3. Set `CLOUDINARY_NAME`, `CLOUDINARY_KEY`, and `CLOUDINARY_SECRET` in `backend/.env`.
4. Restart Strapi.

Uploaded media will be organized beneath `CLOUDINARY_FOLDER`, which defaults to `nexavative`.

## Running Locally

Open two terminals.

### Terminal 1: Start Strapi

```bash
cd backend
npm run develop
```

Strapi will be available at:

- Admin: http://localhost:1337/admin
- REST API: http://localhost:1337/api

### Terminal 2: Start Next.js

```bash
cd frontend
npm run dev
```

Open http://localhost:3000.

## Initial CMS Setup

1. Open http://localhost:1337/admin.
2. Create the first administrator account.
3. Review or create content types for services, posts, news, case studies, and glossary entries.
4. Add a read-only API token under **Settings → API Tokens**.
5. Set the token as `STRAPI_API_TOKEN` in `frontend/.env`.
6. Publish the content intended for public frontend routes.

## API Documentation

Strapi REST endpoints are served from:

```text
http://localhost:1337/api
```

Common endpoint patterns:

```text
GET /api/service-categories
GET /api/service-categories/:documentId
GET /api/parent-services
GET /api/parent-services/:documentId
GET /api/child-services
GET /api/child-services/:documentId
GET /api/blog-posts
GET /api/news-articles
GET /api/case-studies
```

Strapi 5 uses `documentId` values for resource identifiers. Use population and filtering parameters when needed:

```text
GET /api/child-services?populate=* 
GET /api/child-services?filters[slug][$eq]=example-slug&populate=* 
```

Use an API token or configure public `find`/`findOne` permissions for read operations. Keep write permissions disabled for public roles.

The frontend API client is located at:

```text
frontend/src/lib/strapi/client.ts
```

## Available Commands

### Backend

```bash
npm run develop          # Start development server
npm run develop:clean    # Clear .strapi cache and start development
npm run build            # Build the production application
npm run start            # Start the production server
npm run console          # Open the Strapi console
npm run sync:page-builder
npm run strapi -- <command>
```

### Frontend

```bash
npm run dev              # Start Next.js development server
npm run dev:clean        # Clear .next and start development
npm run build            # Build the production application
npm run build:clean      # Clear .next and build
npm run start            # Start the production server
npm run lint             # Run ESLint
npm run clean            # Remove the .next directory
```

## Testing

No dedicated automated test suite is included currently.

Run available validation commands before submitting changes:

```bash
cd frontend
npm run lint
npm run build
```

```bash
cd backend
npm run build
```

Perform manual checks for:

- Creating, editing, publishing, and unpublishing CMS content
- Dynamic-zone rendering
- Desktop and mobile layouts
- Navigation and redirects
- Media uploads
- Pagination and API filters
- API access with and without a token
- PostgreSQL and Cloudinary configuration

Recommended future additions include Vitest or Jest for unit tests and Playwright for end-to-end testing.

## Production Build

### Backend

```bash
cd backend
npm install
npm run build
npm run start
```

Before deployment:

- Set `DATABASE_URL` to PostgreSQL.
- Configure Cloudinary.
- Set strong values for every backend secret.
- Set `CORS_ORIGIN` to the deployed frontend origin.
- Enable HTTPS.
- Use persistent storage or Cloudinary for uploads.

### Frontend

```bash
cd frontend
npm install
npm run build
npm run start
```

Configure production variables:

```dotenv
STRAPI_URL=https://cms.example.com
STRAPI_API_TOKEN=<read-only-production-token>
NEXT_PUBLIC_SITE_URL=https://www.example.com
```

The frontend may be deployed to Vercel or any Next.js-compatible platform. The backend may be deployed to a Node.js host, container platform, or managed hosting environment.

## Deployment Checklist

- [ ] PostgreSQL is available and backed up
- [ ] Backend secrets are unique and stored securely
- [ ] `DATABASE_URL` points to production PostgreSQL
- [ ] Cloudinary credentials are configured
- [ ] CORS allows the deployed frontend origin
- [ ] Strapi API permissions and tokens are reviewed
- [ ] Upload media uses persistent or external storage
- [ ] Frontend `STRAPI_URL` points to the deployed API
- [ ] `NEXT_PUBLIC_SITE_URL` is configured
- [ ] Production builds complete successfully
- [ ] Redirects, sitemap, robots, and metadata are verified
- [ ] HTTPS and DNS are configured
- [ ] Database and media backups are configured

## Troubleshooting

### Strapi Cannot Connect to the Database

- Confirm PostgreSQL is running.
- Verify host, port, database name, username, and password.
- Leave `DATABASE_URL` empty if intentionally using SQLite.

### Frontend Cannot Fetch Strapi Content

- Confirm Strapi is running.
- Verify `STRAPI_URL` in `frontend/.env`.
- Restart Next.js after changing environment variables.
- Verify the API token and public role permissions.

### New Component or Dynamic Zone Is Not Visible

- Stop Strapi.
- Run `npm run develop:clean` in the backend folder.
- Hard-refresh the browser.
- Confirm the JSON component exists under `backend/src/components/`.
- Rebuild before starting production mode.

### Strapi Returns 403

- Add a valid read-only API token to the frontend environment.
- Alternatively, enable `find` and `findOne` for the required public content types.
- Do not enable public write permissions.

## Contribution Guidelines

1. Create a dedicated branch:

```bash
git switch -c feature/<short-description>
```

2. Keep frontend and backend changes separate where practical.

3. Follow the existing conventions:

- Use TypeScript for new implementation code.
- Keep reusable frontend components under `frontend/src/components/shared`.
- Keep Strapi-specific frontend logic under `frontend/src/lib/strapi`.
- Keep content types under `backend/src/api`.
- Keep reusable CMS components under `backend/src/components`.
- Use clear, descriptive names for routes, fields, and components.

4. Run validation before opening a pull request:

```bash
cd frontend
npm run lint
npm run build

cd ../backend
npm run build
```

5. Never commit:

- `.env` files
- Database credentials
- API tokens
- Administrator passwords
- `.next`, `.strapi`, or `node_modules`
- Local database or upload files

6. Include screenshots or testing instructions for UI changes.

## Security

- Use separate credentials for development and production.
- Prefer read-only Strapi API tokens for frontend access.
- Restrict CORS origins to trusted domains.
- Keep write operations disabled for public Strapi roles.
- Store production secrets in a secret manager or hosting-platform environment settings.
- Update dependencies and review administrator access regularly.
