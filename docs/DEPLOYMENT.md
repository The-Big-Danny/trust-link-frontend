# Deployment Workflow

This document outlines the deployment process for the TrustLink frontend application across different environments.

## Environments

### 1. Preview (Pull Requests)
- **Trigger:** Every pull request created against the `main` branch.
- **Environment:** Vercel automatically creates a unique preview URL for each PR.
- **Purpose:** Allows team members and stakeholders to test changes before merging to production.
- **Settings:** Configured via `vercel.json` (`github.enabled = true`, `autoAlias = true`).

### 2. Staging
- **Trigger:** Pushing to the `staging` or `develop` branch (if applicable, currently preview URLs serve this need well for PRs).
- **Environment:** Specific branch deployments can be bound to a custom domain (e.g., `staging.trustlink.app`) in the Vercel dashboard.

### 3. Production
- **Trigger:** Pushing or merging to the `main` branch.
- **Environment:** The live production environment.
- **Purpose:** Serves live traffic to end users.

## Environment Variable Management

Since the application uses Next.js, environment variables can be provided during build and at runtime.
For security, environment variables should **not** be stored in `vercel.json`. Instead, use the Vercel Dashboard or CLI to manage them per environment.

1. Go to the Vercel project settings: **Settings > Environment Variables**.
2. Add your variable (e.g., `NEXT_PUBLIC_STELLAR_NETWORK`).
3. Select the environments where the variable should apply (Production, Preview, Development).

**Key Environment Variables to Configure:**
- `NEXT_PUBLIC_API_URL`
- `NEXT_PUBLIC_CONTRACT_ID`
- `NEXT_PUBLIC_STELLAR_NETWORK`
- `NEXT_PUBLIC_STELLAR_NETWORK_PASSPHRASE`

Please refer to `.env.example` for the full list of required and optional environment variables.

## Vercel Configuration (`vercel.json`)

The `vercel.json` file controls the build settings, GitHub integration for automatic deployments and PR previews, and adds security headers for all routes.

- Sets `framework` to `nextjs`.
- Configures GitHub integration to automatically cancel stale jobs.
- Implements strict security headers for production and preview deployments.
