# Shortly - Advanced URL Shortener

A production-ready URL shortener built with Next.js 14, featuring comprehensive analytics, user authentication, and a modern dashboard.

## Features

- **Lightning Fast**: Redis-cached redirects for optimal performance
- **Advanced Analytics**: Time-series charts and detailed click tracking
- **Secure Authentication**: Google OAuth integration with NextAuth
- **Modern UI**: Beautiful interface built with Shadcn/UI
- **Responsive Design**: Optimized for all device sizes
- **Custom Links**: Create branded short codes and descriptions
- **Link-in-Bio**: Public profile pages for sharing multiple links
- **Asynchronous Tracking**: Non-blocking click analytics

## Tech Stack

- **Frontend**: Next.js 14 (App Router), React, TypeScript
- **UI Components**: Shadcn/UI, Tailwind CSS
- **Authentication**: NextAuth.js with Google OAuth
- **Database**: PostgreSQL (Neon) with Drizzle ORM
- **Cache**: Redis (Upstash) for fast redirects
- **Charts**: Recharts for analytics visualization
- **Deployment**: Vercel-ready configuration

## Getting Started

### Prerequisites

- Node.js 18+ and npm
- A Neon PostgreSQL database
- An Upstash Redis database
- Google OAuth credentials

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Spgtx/shortly.git
cd shortly
npm install
```

2. Copy the environment variables:
```bash
cp .env.example .env.local
```

3. Fill in your environment variables in `.env.local`:
```env
NEXTAUTH_SECRET=your-secret-key
NEXTAUTH_URL=http://localhost:3000
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
UPSTASH_REDIS_REST_URL=your-redis-url
UPSTASH_REDIS_REST_TOKEN=your-redis-token
DATABASE_URL=your-neon-database-url
```

4. Set up the database:
```bash
npm run db:push
```

5. Start the development server:
```bash
npm run dev
```

Visit `http://localhost:3000` to see the application.
