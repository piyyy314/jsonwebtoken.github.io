This is a [Next.js](https://nextjs.org/) project.

## Getting Started

First, run the development server:

```bash
npm run dev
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

Pull requests and pushes to `master` run the repository's lint, type-check, production build, Vitest, and Playwright checks through the `Run Tests` workflow. The Cloudflare Workers workflow builds the OpenNext Worker and runs a local Workers-runtime smoke test; it does not deploy production from a pull request.

## Cloudflare Workers deployment

The former Vercel deployment workflows and project configuration have been retired. This application is configured for Cloudflare Workers using the OpenNext adapter.

After installing dependencies and verifying the local Workers preview:

```bash
npm ci
npm run cf:build
npm run cf:preview
```

Deploy only after reviewing the preview and configuring the Cloudflare account, Worker secrets, and production route:

```bash
npm run cf:deploy
```

The Cloudflare Worker is named `jsonwebtoken-github-io`. Keep the generated `.open-next/` output and local Wrangler state out of Git. The CI workflow resolves and uploads the updated lockfile as an artifact; synchronize that generated lockfile into the branch before merging.

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Cloudflare OpenNext adapter](https://developers.cloudflare.com/workers/framework-guides/web-apps/opennext/)
- [OpenNext Cloudflare documentation](https://opennext.js.org/cloudflare)

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.
