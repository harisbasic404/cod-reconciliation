# Temporary Render staging branch

This branch builds only the revised Java/HTML/CSS/JS source and tests by applying
`COD_Render_Cloud.patch` to the original snapshot during Docker build.
The recipe is intentionally separate (`Dockerfile.render`) from the normal
Dockerfile delivered with the source patch. For the official team repository,
commit the actual files and use the normal Dockerfile instead; avoid a patch-based
long-term deployment. Do not merge this branch just to simulate student contributions.

Use Render Docker runtime, branch `cloud-staging`, Dockerfile path `./Dockerfile.render`,
Free instance, no auto-deploy until verification, and `/api/health`. Configure a
separate cloud MySQL-compatible database and new demo administrator using Render's
Environment dashboard. Never commit credentials. TLS verification and Flyway
migrations V1–V3 must succeed before the deployment is considered ready.
