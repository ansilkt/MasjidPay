# MasjidPay

Multi-masjid monthly contribution management (Next.js, TypeScript, Prisma, PostgreSQL).

## Status
- Phase 1 in progress. `prisma/schema.prisma` is written but **not yet validated or migrated**.

## Local setup (run on your machine)
```bash
npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir --use-npm
npm i prisma @prisma/client zod recharts lucide-react argon2
npx shadcn@latest init
cp .env.example .env      # fill in values
npx prisma validate && npx prisma migrate dev --name init
```
# MasjidPay
# MasjidPay
