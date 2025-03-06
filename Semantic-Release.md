## Overview
Semantic Release automates version management, changelog generation, and package publishing based on [Conventional Commits](https://www.conventionalcommits.org/). This document outlines its integration in our CI/CD pipeline.

## Workflow Diagram
```mermaid
graph LR
  A[Developer Commits] --> B{Commit Message Format}
  B -->|Conventional| C[CI Tests Pass]
  B -->|Non-conventional| D[No Release]
  C --> E[Semantic Release]
  E --> F[Analyze Commits]
  F --> G[Determine Version Bump]
  G --> H[Generate Changelog]
  H --> I[Publish Package]
  I --> J[Create GitHub Release]
```

## Key Components
### 1. Commit Message Convention
```bash
<type>[optional scope]: <description>

[optional body]

[optional footer]
```

### Supported Types:
Type | Description | Version Bump
-- | -- | --
feat | New feature | Minor (0.1.0 → 0.2.0)
fix | Bug fix | Patch (0.1.0 → 0.1.1)
BREAKING CHANGE | Breaking change | Major (0.1.0 → 1.0.0)

### 2. Release Process Triggers
* Runs only on main branch
* Requires successful CI build
* Executes in GitHub Actions:
  ```yaml
  release:
    needs: [test]
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: semantic-release/github-action@v1
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
  ```
### 3. Configuration (`.releaserc.json`)
```json
{
  "branches": ["main"],
  "plugins": [
    "@semantic-release/commit-analyzer",
    "@semantic-release/release-notes-generator",
    "@semantic-release/npm",
    "@semantic-release/github",
    ["@semantic-release/git", {
      "assets": ["package.json", "CHANGELOG.md"],
      "message": "chore(release): ${nextRelease.version}"
    }]
  ]
}
```

## Benefits
### 1. Fully Automated
* No manual version bumps
* Automatic NPM publishing
* GitHub Releases with changelogs

### 2. Release Safety
```mermaid
graph LR
  A[Commit] --> B[CI Tests]
  B --> C{All Pass?}
  C -->|Yes| D[Release]
  C -->|No| E[Block Release]
```

### 3. Changelog Maintenance
Example Output:
```markdown
# Changelog

## 1.2.0 (2024-01-15)

### Features
- Add Google Maps provider (#32)

### Fixes
- Handle API rate limits (#28)
```

## Integration Steps
### 1. Required Secrets
Secret | Description
-- | --
NPM_TOKEN | npm publish token
GITHUB_TOKEN | Auto-generated (repo access)

### 2. Release Workflow
1. Developer pushes to main
2. CI runs tests across Node.js versions
3. On success, Semantic Release:
  - Analyzes commits since last release
  - Determines version bump
  - Publishes to npm
  - Creates GitHub release

## Troubleshooting
### Common Issues
Symptom | Solution
-- | --
No release triggered | Check commit message format
Permission denied | Verify NPM_TOKEN permissions
Version not bumped | Check for feat/fix commits

## Alternatives Considered
### 1. Manual Versioning
* Prone to human error
* Inconsistent changelogs
* Requires manual publishing

### 2. Lerna
* Overkill for monorepo-free project
* Complex configuration