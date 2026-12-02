# Release and rollback

Release is blocked until live staging sign-in, cookie flags, unauthorized writes,
authenticated cross-origin writes, article CRUD/public visibility, and Redis rate
limiting have passed. Do not describe source inspection as a runtime test.

## Configuration

- Retain the original website, DNS, and database unchanged.
- Verify a unique generated database password and readWrite access only to the
  intended database, scoped to the intended cluster, before public network access.
- Require TLS with valid certificates and hostnames.
- Keep MONGODB_URI, ADMIN_SESSION_SECRET, UPSTASH_REDIS_REST_URL and
  UPSTASH_REDIS_REST_TOKEN sensitive and server-only.
- Preview variables remain restricted to portfolio-update-2026.
- Prepare separate production credentials and database; do not silently reuse
  staging data or secrets. Set NEXT_PUBLIC_SITE_URL to the approved public URL.
- Check hosting plan eligibility for the site's business/agency use before launch;
  do not purchase or upgrade services automatically.

## Release gate

Run npm ci, npm run lint, npm run build and npm audit. Record the exact commit,
dependency audit date, deployment ID, environment scope and runtime test results.
Scan tracked source and generated client assets for secrets without printing values.
Back up intended new production content before writes or migrations.
Obtain approval for production deployment; do not merge PR #1 without approval.
Verify the new URL before considering domain changes.

## Rollback

Record the last verified deployment ID before each release. If a new release
fails, restore that deployment in the new Vercel project; code rollback does not
restore MongoDB data. Restore only the new database from its verified backup if
needed, with explicit approval for destructive restores. For the initial release,
keep the old website serving while repairing the isolated new project.
For credential exposure, restrict Atlas network access first and rotate affected
credentials. Verify the access list independently after restricting it.
