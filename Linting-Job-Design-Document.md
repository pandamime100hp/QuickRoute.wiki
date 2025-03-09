## Overview
The linting job enforces code quality standards and identifies potential errors early in the development process. It serves as the first quality gate in our CI pipeline.

```mermaid
graph LR
    A[Push/PR Event] --> B{Meet Conditions?}
    B -->|Yes| C[🔍 ESLint Analysis]
    B -->|No| D[Job Skipped]
    C --> E[Report Results]
    E --> F[CI Status Checks]
```

## Key Features
* ESLint Analysis: Static code analysis using [ESLint](https://eslint.org/) (v8.53+)
* Node.js Environment: Standardized runtime (LTS version)
* Dependency Caching: Optimized npm package installation
* PR Integration: Automatic status checks for pull requests


## Workflow Configuration

### Job
```yaml
jobs:
  linting: 
    name: "🔍 ESLint Analysis"
    runs-on: ubuntu-latest
    if: |
      !contains(github.event.pull_request.labels.*.name, 'readme') &&
      !contains(github.event.pull_request.title, '[skip ci]') 
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "lts/*"
          cache: "npm"
      - run: npm ci
      - run: npx eslint
```

### Path Filtering

```yaml
paths-ignore:
  - 'docs/**'
  - '**/*.md'
  - '**/*.txt'
  - 'CHANGELOG.md'
  - '.github/**'
  - 'LICENSE'
```

### Conditional Execution
The job skips when:
* PR has readme label
* Commit message contains [skip ci]
* Only documentation files modified

## Error Handling

```mermaid
graph LR
    A[Lint Error] --> B[Job Fails]
    B --> C[CI Pipeline Fails]
    C --> D[Block PR Merge]
    C --> E[Developer Notification]
```

## Optimisation Strategies
1. **Dependency Caching**
```yaml
cache: "npm"  # Reuses node_modules between runs
```

2. **Selective Execution**
Skips documentation-only changes using paths-ignore

3. **Node.js Version Management**
Alwayses uses latest LTS version