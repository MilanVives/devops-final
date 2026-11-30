# CI/CD

Zet hier je `deploy.yml`. Trigger enkel op `main`, gebruik `paths:`-filters, build-caching en `timeout-minutes`.
Images push je naar GHCR (`ghcr.io`) met de automatische `GITHUB_TOKEN` (niet meer naar Docker Hub).
Voorbeeld en eenmalige setup: les 9, `project-pipeline/` op de cursussite.
