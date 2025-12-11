# github-workflows

Vends GitHub workflows that can be run inside GitHub Actions.

## Workflows

### Publish PNPM repo to NPM registry

This repository provides a reusable GitHub Actions workflow for publishing a PNPM-based repository to the npm registry using NPM trusted publishing

#### Prerequisites

1. **Node.js Project**: Ensure your repository is a Node.js project using PNPM as the package manager.
2. **NPM Registry Access**: Ensure you have the necessary permissions to publish to the npm registry.
3. **NPM Trusted Publishing**: Ensure you've added your repo as a trusted publisher to your NPM package. If not, follow the instructions [here](https://docs.npmjs.com/trusted-publishers#for-github-actions)


#### How to Use

To use this workflow, create a new workflow file in your repository (e.g., `.github/workflows/publish.yml`) and call the reusable workflow from this repository.

```yaml
name: Publish to npm

on:
  push:
    branches:
      - main # Trigger the workflow on pushes to the main branch

jobs:
  call-reusable-workflow:
    uses: theallanjoshua/ci-cd-workflows/.github/workflows/publish-pnpm-repo-to-npm-registry.yml@main
    with:
      branch: main # Optional: Specify the branch to push version changes to