# Troubleshooting — praveenkumar2014/dddd

## Common Issues
1. **Missing dependencies (`node_modules` not found)**: Run `npm ci || npm install`.
2. **Missing environment variables**: Compare `.env` against `.env.example` and `ENVIRONMENT_VARIABLES.md`.
   - Missing in `.env.example` per static scan: BASE_URL, VITE_BASE, VITE_SUPABASE_ANON_KEY, VITE_SUPABASE_URL
3. **Port `5173` already in use**: Check with `lsof -i :5173` and stop conflicting processes or override `PORT`.
4. **Build status from last audit**: `NOT_INSTALLED` (node_modules not present; dependencies not installed).
