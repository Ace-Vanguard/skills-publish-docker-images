# Repository agent guidance

## Repository role

This is a completed GitHub Skills exercise for building and publishing Docker images. The static sample under `src/` is the image payload, `Dockerfile` defines the container, and `.github/workflows/docker-publish.yml` contains the completed publication workflow. The numbered workflows and `.github/steps/` are course automation/history.

Preserve the completed exercise state. Do not restart or rewrite the course progression unless explicitly requested.

## Change rules

- Keep the Docker build context small and deterministic.
- Do not add secrets, credentials, local environment files, or generated image layers to Git.
- Maintain least-privilege workflow permissions and use `GITHUB_TOKEN`/repository secrets through GitHub Actions rather than embedding registry credentials.
- Keep image tags and registry ownership explicit; do not publish to a new package namespace implicitly.
- Pin or deliberately version third-party actions.
- Treat changes under `.github/steps/` and numbered exercise workflows as course-controller changes, not ordinary app edits.

## Local verification

There is no JavaScript package/test harness in this repository. Validate the payload and image locally:

```bash
node --check src/index.js
node --check src/patterns.js
docker build -t skills-publish-docker-images:local .
```

Optionally run the local image and inspect the static page without pushing it.

## Publication boundary

Building locally is safe; publishing a package, changing package visibility, dispatching the GitHub workflow, or deleting tags changes remote state. Do not perform those actions as routine verification. A pull request should distinguish Dockerfile/source validation from any separately authorized registry publication.
