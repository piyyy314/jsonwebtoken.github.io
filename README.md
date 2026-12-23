This is a Next.js project bootstrapped with `create-next-app`.

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/basic-features/font-optimization) to automatically optimize and load Inter, a custom Google Font.

## Generate Data for Libraries page

If GitHub CLI is already authenticated, update the library star counts using
your existing credentials:

```bash
GITHUB_TOKEN="$(gh auth token)" npm run generate:library-data
```

Alternatively, generate a `.env` file based on the `.env.example` file:

```bash
cp .env.example .env
```

Then, add your personal GitHub access token to the `.env` file:

```bash
GITHUB_TOKEN=
```

Then run the generator:

```bash
npm run generate:library-data
```

Both commands update `src/data/libraries-next.json`.

Production deployments refresh the star counts automatically using the
workflow's built-in GitHub token. The production workflow also runs every
Monday at 06:00 UTC.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js/) - your feedback and contributions are welcome!

## Deployment

This fork is a development copy. No production deployment target is configured here. The former provider-specific deployment workflows and OIDC build helper have been removed. Cloudflare Workers with the OpenNext adapter is the proposed migration target, but this fork has no Cloudflare project, bindings, or production domain configured yet.

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details
