# CI/CD Guide — praveenkumar2014/dddd

## Existing Workflows
- Detected `.github/workflows` config: `Yes`

## Recommended Pipeline Stages
1. **Install**: `npm ci || npm install`
2. **Lint & Typecheck**: `Add lint script`
3. **Test**: `Add test script`
4. **Build**: `npm run build`
5. **Deploy**: Trigger Coolify webhook, Vercel/Cloudflare deploy, or SSH Docker Compose rollout after checks pass.
