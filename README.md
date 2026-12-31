# andrewbrandt.dev

Static personal website for [andrewbrandt.dev](https://andrewbrandt.dev), deployed to Cloudflare Pages.

## Local Preview

There is no build step. To preview the site locally, open `index.html` directly in a browser or serve the repository root with a simple static server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deployment

Deployments are automated via GitHub Actions in [`.github/workflows/build-and-deploy.yaml`](.github/workflows/build-and-deploy.yaml):

- **Trigger:** Every push to `main` (and manual runs via `workflow_dispatch`).
- **Target:** Cloudflare Pages project `andrewbrandt-dev` using `cloudflare/wrangler-action@v3`.
- **Required repository secrets:** `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.

## Contributing

See [`AGENTS.md`](AGENTS.md) for branching, Conventional Commits, sign-off, GPG signing, and contribution standards.
