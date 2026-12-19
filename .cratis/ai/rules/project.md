First, read the shared rules at `.cratis/ai/rules/general.md` from the repository root.

# Dockerfiles — project context

Docker files and build workflows that are cross-cutting for the Cratis
organization. Images are built for `linux/amd64` and `linux/arm64` and
published to Docker Hub under the `cratis` organization (MIT). An
infrastructure repository — use the affected Dockerfile/workflow checks;
image publication requires separate exact authorization.

## Project concerns

Read every concern below before working in this repository. Together they are the project-owned instructions and override conflicting shared guidance.

- [Conventions](.cratis/ai/rules/project/conventions.md)
- [AI-assisted development](.cratis/ai/rules/project/ai-assisted-development.md)
