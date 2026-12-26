This is a [Next.js](https://nextjs.org/) project.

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

Open [http://localhost:1234](http://localhost:1234) with your browser to see the result. Edit `src/app/[language]/page.tsx` to change the home page.

## Generate Data for Libraries page

If GitHub CLI is already authenticated, update the library star counts using your existing credentials:

```bash
GITHUB_TOKEN="$(gh auth token)" npm run generate:library-data
```

Alternatively, create a local `.env` file from `.env.example` and set `GITHUB_TOKEN`, then run:

```bash
npm run generate:library-data
```

Both commands update `src/data/libraries-next.json`. A scheduled GitHub Actions workflow refreshes this metadata every Monday at 06:00 UTC; it can also be run manually from the Actions tab.

## Validation

Pull requests and pushes to `master` run the repository's lint, type-check, production build, Vitest, and Playwright checks through the `Run Tests` workflow.

## Deployment

The former Vercel deployment workflows have been retired. Cloudflare Workers build support is provided through the OpenNext adapter:

- `npm run cf:build` builds the Next.js application for Workers.
- `npm run cf:preview` builds and starts a local Workers runtime preview.
- `npm run cf:deploy` deploys the configured staging Worker when authenticated with Cloudflare.

The Cloudflare CI workflow builds and smoke-tests the Worker locally; it does not deploy or attach a custom domain. No production Worker or custom domain has been promoted from this repository.

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Learn Next.js](https://nextjs.org/learn)

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.
