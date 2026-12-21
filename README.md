# Xeno-CRM

Xeno-CRM is a full-stack customer relationship management application for managing customer records, orders, customer segments, and marketing campaigns. It combines a Next.js interface with a Node.js/Express API and a MySQL database, with supporting services for caching and background processing.

**Live frontend:** https://xeno-crm-v5.vercel.app

## Features

- **Customer management:** Create, view, update, search, and manage customer records.
- **Order management:** Track customer orders and their status, with order statistics.
- **Customer segmentation:** Define reusable customer segments using flexible rules.
- **Campaign management:** Create and manage campaigns associated with customer segments, including scheduling and campaign status.
- **Data ingestion:** API routes and processing services for ingesting customer and order data.
- **Authentication:** Google OAuth 2.0 integration and JWT-based API authentication.
- **AI-assisted workflows:** AI-related endpoints and services for CRM assistance and content generation.
- **Dashboard:** View CRM activity and summary information through the web interface.
- **Container support:** Docker-based backend setup and deployment documentation.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 14, React 18, TypeScript |
| UI | Tailwind CSS, Headless UI, Heroicons, Recharts, Framer Motion |
| Backend | Node.js, Express, TypeScript |
| Database | MySQL |
| ORM | Prisma |
| Authentication | Google OAuth 2.0, Passport, JWT |
| Supporting services | Redis; worker/queue integrations in the backend |
| AI integrations | OpenAI and Google AI-related packages/services |
| Deployment | Docker, Vercel, Railway |

## Application structure

```text
Xeno-CRM/
├── frontend/
│   ├── components/       # Shared UI, layout, authentication and chatbot components
│   ├── hooks/            # Frontend hooks
│   ├── lib/              # API client and authentication helpers
│   └── pages/            # Dashboard, login, customers, orders, campaigns, segments
├── backend/
│   ├── prisma/           # Prisma schema, migrations and seed data
│   └── src/
│       ├── api/          # Express route controllers and routes
│       ├── config/       # Application, database and Redis configuration
│       ├── services/     # Business logic
│       ├── utils/        # Shared utilities
│       └── workers/      # Background processing workers
├── api/                  # Deployment/serverless API entry point
├── docker-compose.yml
└── README.md
```

## Run locally

The repository includes Docker and deployment configuration. The exact services and environment variables depend on the selected local/deployment setup.

### Prerequisites

- Node.js 18 or later
- npm
- MySQL
- Redis (for features that use the Redis-backed services)
- Docker and Docker Compose (optional)
- Google OAuth credentials and AI provider credentials if you want to enable those integrations

### 1. Clone the repository

```bash
git clone https://github.com/AdityaKumar2853/Xeno-CRM.git
cd Xeno-CRM
```

### 2. Configure environment variables

Create the environment files required by the backend and frontend. The backend uses a MySQL connection string through Prisma.

Example backend configuration:

```env
DATABASE_URL=mysql://<user>:<password>@localhost:3306/<database>
REDIS_URL=redis://localhost:6379
JWT_SECRET=<replace-with-a-long-random-secret>
GOOGLE_CLIENT_ID=<google-oauth-client-id>
GOOGLE_CLIENT_SECRET=<google-oauth-client-secret>
OPENAI_API_KEY=<your-api-key>
API_PORT=3001
FRONTEND_URL=http://localhost:3000
```

Example frontend configuration:

```env
NEXT_PUBLIC_API_URL=http://localhost:3001
NEXT_PUBLIC_GOOGLE_CLIENT_ID=<google-oauth-client-id>
```

Use the variable names and values required by the configuration files for your chosen environment. Never commit real credentials or secrets.

### 3. Install backend dependencies

```bash
cd backend
npm install
npx prisma generate
```

Configure the database, then apply the Prisma schema/migrations using the workflow appropriate for your database:

```bash
npx prisma migrate dev
```

Start the backend development server:

```bash
npm run dev
```

### 4. Install and run the frontend

In a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

The Next.js development server normally runs at [http://localhost:3000](http://localhost:3000). Confirm the API URL and CORS settings match your local backend address.

### 5. Docker setup

A Docker Compose configuration and backend Dockerfile are included. Review the Compose file and environment configuration, then start the configured services:

```bash
docker compose up --build
```

For deployment-specific guidance, see [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md).

## Main backend modules

The Express API is organised by domain:

- `auth` — authentication and user profile operations
- `customers` — customer records and customer statistics
- `orders` — order management and order statistics
- `segments` — customer segmentation
- `campaigns` — campaign lifecycle and management
- `ingest` — customer/order data ingestion
- `delivery` — campaign message delivery workflow
- `chat` and `ai` — AI/chat-related functionality

The Prisma schema models users, customers, orders, segments, campaigns, communication logs, message queue records, and AI integration records.

## Deployment

The project includes deployment guidance for a split frontend/backend setup:

- Frontend: Vercel
- Backend: Railway / Docker
- Database: MySQL
- Cache and queue support: Redis and the configured backend workers

See the deployment notes in the repository before deploying. Production deployments should use managed secrets, strong database credentials, HTTPS, restricted CORS origins, and appropriately secured OAuth callback URLs.

## Additional documentation

- [Deployment guide](DEPLOYMENT_GUIDE.md)
- [Chatbot integration notes](CHATBOT_INTEGRATION.md)
- [Google OAuth setup](GOOGLE_OAUTH_SETUP.md)
- [OAuth troubleshooting](OAUTH_TROUBLESHOOTING.md)

## Security

Do not commit `.env` files, OAuth client secrets, JWT secrets, database passwords, or AI API keys. Configure these through environment variables or your hosting provider's secret manager. Review authentication, access control, rate limiting, and production database settings before using the application with real customer information.

## License

The repository currently contains a license statement in its earlier documentation; verify the repository's intended license and include the corresponding LICENSE file before redistributing the project.
