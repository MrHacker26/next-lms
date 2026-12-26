# Next LMS

A learning management system for creating, publishing, and taking online courses. Teachers can manage courses and chapters, upload materials, and view analytics. Learners can browse courses, track chapter progress, and purchase courses.

Built with Next.js, Prisma, PostgreSQL, Clerk, UploadThing, Mux, and Stripe.

## Getting started

1. Install dependencies and copy the environment template:

   ```bash
   pnpm install
   cp .env.example .env
   ```

2. Add your Clerk, UploadThing, Mux, and Stripe credentials to `.env`.

3. Start PostgreSQL and create the database tables:

   ```bash
   docker compose up -d
   pnpm exec prisma migrate dev
   ```

4. Start the app:

   ```bash
   pnpm dev
   ```

Visit [http://localhost:3000](http://localhost:3000).

## License

Licensed under the [MIT License](LICENSE).
