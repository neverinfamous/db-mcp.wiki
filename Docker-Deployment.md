# Docker Deployment Setup Guide

## 🚀 Automated Docker Deployment

This repository uses a **gatekeeper-orchestrated CI/CD pipeline** that fans out all security checks in parallel and gates Docker + npm publishing behind ALL of them. Publishing is triggered by tag pushes (`v*`) only.

## 📋 Current Status

### ✅ Production-Ready Deployment

- **Version**: See [GitHub Releases](https://github.com/neverinfamous/db-mcp/releases) (Production/Stable)
- **Base Image**: `node:24-alpine` (Alpine Linux)
- **Docker Hub**: `writenotenow/db-mcp`
- **Platforms**: `linux/amd64`, `linux/arm64` (Apple Silicon support)
- **Backend**: better-sqlite3 (native) with sql.js (WASM) fallback

## 📦 Required GitHub Secrets

Before the Docker deployment workflow can run, add these secrets to your GitHub repository:

### 1. Navigate to Repository Settings

1. Go to your repository: https://github.com/neverinfamous/db-mcp
2. Click **Settings** → **Secrets and variables** → **Actions**
3. Click **New repository secret**

### 2. Required Secrets

#### `DOCKER_USERNAME`

- **Value**: `writenotenow` (Docker Hub username)
- **Description**: Docker Hub username for authentication

#### `DOCKER_PASSWORD`

- **Value**: Docker Hub access token (NOT your password)
- **Description**: Docker Hub access token for secure authentication

#### `DOCKERHUB_DESC_TOKEN` *(Optional)*

- **Value**: Docker Hub access token for README sync
- **Description**: Optional token for `peter-evans/dockerhub-description` in `docker-publish.yml` (falls back to `DOCKER_PASSWORD` if unset)

#### `NPM_TOKEN` *(Fallback for OIDC Trusted Publishing)*

- **Value**: npm access token (for npm publishing)
- **Description**: Used by `publish-npm.yml` (invoked by `docker-publish.yml` on `v*` tag pushes) as a fallback when npm OIDC Trusted Publishing is not configured

### 3. Generate Docker Hub Access Token (If Needed)

1. Go to [Docker Hub](https://hub.docker.com)
2. Click your avatar → **Account Settings**
3. Go to **Security** → **Personal Access Tokens**
4. Click **Generate New Token**
5. Name: `GitHub-Actions-db-mcp`
6. Permissions: **Read, Write, Delete**
7. Copy the token and use it as `DOCKER_PASSWORD`

### 4. Generate npm Access Token (If Needed)

1. Go to [npmjs.com](https://www.npmjs.com) → **Access Tokens**
2. Click **Generate New Token** → **Automation**
3. Copy the token and use it as `NPM_TOKEN`

## 🏗️ What Gets Built

### Image Configuration

- **Native Backend**: better-sqlite3 with 188 total MCP tools (177 group tools + server/Code Mode, including transactions, window functions, FTS5, and SpatiaLite support)
- **WASM Fallback**: sql.js with 168 total MCP tools (157 group tools, pure JavaScript with WASM window functions, zero native dependencies)
- **Base**: Node.js 24 on Alpine Linux
- **Observability Stack**: [`examples/observability/docker-compose.monitoring.yml`](https://github.com/neverinfamous/db-mcp/blob/main/examples/observability/docker-compose.monitoring.yml) launches `db-mcp-monitoring` (`:3120`), pinned Prometheus (`:9099`), and Grafana (`:3011`) images with auto-provisioned dashboards and Datadog OpenMetrics labels — see [Observability](Observability).

### Supported Platforms

- **linux/amd64** - x86_64 architecture
- **linux/arm64** - Apple Silicon / ARM64

### Tags Generated on Tag Push

When you push a `v*` tag and all gates pass, the pipeline creates:

- `latest` - Always points to most recent tagged release
- `vX.Y.Z` - Version from package.json
- `sha-XXXXXXX` - Git commit SHA pinned tag

## 🔄 Deployment Triggers

### Gatekeeper Pipeline (push to main or tag)

1. **Fan-out**: `lint-and-test`, `e2e`, `codeql`, `secrets-scanning`, and `security-update` run in parallel
2. **Gate**: ALL five must pass before publish
3. **Publish**: Only on `v*` tag pushes → Docker build → npm publish (last)

### PR Checks

- ✅ **Pull requests** → Runs `lint-and-test`, `codeql`, `secrets-scanning`, `e2e`, plus `security-update` and `dockerfile-patch-drift` (both path-filtered to `Dockerfile`, `package.json`, `pnpm-lock.yaml`) individually

### Release Workflow

Use the `/bump-deploy` workflow for releases:

```bash
# After PR is merged to main:
git tag -a vX.Y.Z -m "Release vX.Y.Z"
git push origin main --follow-tags
gh release create vX.Y.Z --title "vX.Y.Z" --notes-file releases/vX.Y.Z-release-notes.md
```

## 🛡️ Security Features

### Multi-Layer Security Scanning (All Gate Publish)

1. **CodeQL** — Static analysis for JavaScript/TypeScript + GitHub Actions injection vulnerabilities
2. **TruffleHog + Gitleaks** — Dual secret scanning (verified secrets only)
3. **Trivy** — Docker image vulnerability scan (`CRITICAL,HIGH,MEDIUM` in `security-update.yml`, `CRITICAL,HIGH,MEDIUM,LOW` in `docker-publish.yml`; SARIF upload to Security tab + blocking table scan using `.trivyignore`)
4. **Docker Scout** — Docker image CVE scan via official action (`docker-publish.yml`, blocks fixable `critical,high,medium,low` severities)
5. **pnpm audit** — Dependency vulnerability scan (all + production-only)

### Image Optimization

- **Multi-stage builds** keep images lean
- **Layer caching** speeds up builds
- **GitHub Actions cache** reduces build times
- **Non-root user** (`appuser:appgroup`, UID/GID `1001:1001`) for container security

### Supply Chain Security

- **Build Provenance Attestation**: Signed provenance pushed to registry
- **Provenance**: Full build provenance tracking (`mode=max`)
- **SBOM**: Software Bill of Materials generated for every image

## 🧪 Testing

### Automated CI/CD Tests

- ✅ **Linting** — ESLint code quality checks
- ✅ **TypeScript check** — Type safety verification
- ✅ **Test suite** — Vitest unit tests
- ✅ **E2E tests** — Playwright with SQLite test database
- ✅ **Runtime** — Node.js 24.x (CI workflow `lint-and-test.yml` + Alpine Docker base)
- ✅ **Dockerfile patch drift** — Checks `package.json` dependency overrides and Dockerfile npm cleanup (`dockerfile-patch-drift.yml`)

### Manual Testing

```bash
# Test latest build
docker pull writenotenow/db-mcp:latest

# Run with native backend (single-container Code Mode opt-in)
docker run -i --rm -e FORCE_IN_MEMORY_RATE_LIMIT=true writenotenow/db-mcp:latest --sqlite-native :memory:

# Run with WASM backend
docker run -i --rm -e FORCE_IN_MEMORY_RATE_LIMIT=true writenotenow/db-mcp:latest --sqlite :memory:

# Mount database file
docker run -i --rm -e FORCE_IN_MEMORY_RATE_LIMIT=true -v ./data:/app/data writenotenow/db-mcp:latest --sqlite-native /app/data/database.db
```

> [!NOTE]
> The container runs as non-root `appuser:appgroup` (`1001:1001`) with `/app/data` created as `chmod 700`. When bind-mounting `./data:/app/data`, ensure host directory ownership matches (`mkdir -p ./data && chown -R 1001:1001 ./data`) or use a named Docker volume to avoid `EACCES` errors.

### Production Docker Compose

For hardened single-host deployments, use [`docker-compose.prod.yml`](https://github.com/neverinfamous/db-mcp/blob/main/docker-compose.prod.yml) in the repository root, which configures `cap_drop: ALL`, `no-new-privileges: true`, `read_only: true`, `/tmp` `tmpfs`, loopback port binding (`127.0.0.1:3100:3100`), a named `db-data` volume, and CPU/memory resource limits.

## 🚨 Troubleshooting

### Common Issues

#### 1. Build fails with authentication error

**Symptoms**: `Error saving credentials`
**Solution**:

- Verify `DOCKER_USERNAME` and `DOCKER_PASSWORD` secrets in GitHub
- Check Docker Hub access token hasn't expired
- Ensure token has Read, Write, Delete permissions

#### 2. Native build fails on ARM64

**Symptoms**: `better-sqlite3` compilation errors
**Status**: ✅ Should work with build tools in Dockerfile
**Details**: Python3, make, g++ are included in builder stage

#### 3. Security scan fails

**Symptoms**: Build blocked with critical/high vulnerabilities
**Solution**:

1. Review Docker Scout output in Actions logs
2. Update base image or pinned packages
3. Commit and push to trigger new build

## 📚 Additional Resources

- **[GitHub Repository](https://github.com/neverinfamous/db-mcp)**
- **[GitHub Wiki](https://github.com/neverinfamous/db-mcp/wiki)**
- **[Docker Hub](https://hub.docker.com/r/writenotenow/db-mcp)**
