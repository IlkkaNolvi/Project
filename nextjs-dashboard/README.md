# Acme Dashboard – Next.js Full-Stack Application

A full-stack financial dashboard application built with **Next.js 15 (App Router)**, **React 19**, **TypeScript**, **Tailwind CSS**, and **Supabase (PostgreSQL)**.

Originally based on the official [Next.js Learn](https://nextjs.org/learn) curriculum, and extended with full customer management functionality.

## Features

- **Authentication:** Protected dashboard routes using NextAuth.js (v5) with credential-based login.
- **Dashboard Overview:** Live summary cards, revenue chart, and latest invoices with React Suspense streaming.
- **Invoices (CRUD):** Create, edit, delete, search, and paginate invoices with Server Actions, Zod validation, and custom error boundaries.
- **Customers (Custom Extension):**
  - Searchable customer directory displaying invoice counts and payment totals.
  - Create new customers with server-side validation and profile avatar selection.
- **Responsive UI & Metadata:** Mobile-friendly layout built with Tailwind CSS and dynamic page metadata.

## Tech Stack

- **Framework:** Next.js 15 (App Router) & React 19
- **Language:** TypeScript
- **Styling:** Tailwind CSS & Heroicons
- **Database:** PostgreSQL hosted on Supabase
- **Authentication:** NextAuth.js (`next-auth@beta`)
- **Validation:** Zod
- **Linting:** ESLint 9 (`eslint-config-next`)
- **Deployment:** Vercel

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/IlkkaNolvi/Project.git
   cd nextjs-dashboard
   ```

2. **Install dependencies:**
   ```bash
   npm install --legacy-peer-deps
   ```

3. **Set up environment variables:**
   Create a `.env` file in the root directory and add your Supabase PostgreSQL credentials and NextAuth secret:
   ```env
   POSTGRES_URL="..."
   POSTGRES_PRISMA_URL="..."
   POSTGRES_URL_NON_POOLING="..."
   POSTGRES_USER="..."
   POSTGRES_HOST="..."
   POSTGRES_PASSWORD="..."
   POSTGRES_DATABASE="..."
   AUTH_SECRET="..."
   ```

4. **Run the development server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.
