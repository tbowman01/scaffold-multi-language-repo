# Build • Test • Deploy • Monitor — Scaffold Template

Use this opinionated scaffold to keep your CI/CD and ops agents tidy, testable, and secure-by-default. Copy what you need and delete the rest.

---

## 📁 Folder Structure (ready to copy)

```text
repo-root/
├─ .env.example
├─ Makefile
├─ agents.md
├─ scripts/
│  ├─ validate-env.sh
│  └─ preflight.sh
├─ artifacts/
│  ├─ sbom/
│  ├─ reports/
│  ├─ coverage/
│  └─ logs/
├─ build/
│  ├─ Dockerfile
│  ├─ scripts/
│  │  └─ build.sh
│  ├─ cosign.pub
│  └─ README.md
├─ test/
│  ├─ unit/
│  │  └─ README.md
│  ├─ integration/
│  │  ├─ docker-compose.test.yml
│  │  └─ README.md
│  ├─ tools/
│  │  ├─ sonar-project.properties
│  │  └─ secret-scan-rules.toml
│  └─ README.md
├─ deploy/
│  ├─ k8s/
│  │  ├─ deployment.yaml
│  │  ├─ service.yaml
│  │  └─ kustomization.yaml
│  ├─ helm/
│  │  └─ Chart.yaml
│  ├─ terraform/
│  │  ├─ main.tf
│  │  └─ variables.tf
│  ├─ scripts/
│  │  └─ deploy.sh
│  └─ README.md
├─ monitor/
│  ├─ alerts/
│  │  └─ prom-rules.yaml
│  ├─ dashboards/
│  │  └─ grafana-dashboard.json
│  ├─ scripts/
│  │  └─ checks.sh
│  └─ README.md
└─ .github/
   └─ workflows/
      ├─ build.yml
      ├─ test.yml
      ├─ deploy.yml
      └─ monitor.yml
```

> Conventions: artifacts never live at the repo root. All automations must write into `artifacts/<type>/...` with timestamps.

---

## 🧰 Makefile (single entrypoint)

```makefile
SHELL := /usr/bin/env bash
.ONESHELL:
.SHELLFLAGS := -eo pipefail -c

TS := $(shell date +%Y%m%d-%H%M%S)
ART := artifacts

.PHONY: all preflight build test deploy monitor sbom clean

all: preflight build test

preflight:
	./scripts/validate-env.sh
	./scripts/preflight.sh

build:
	bash build/scripts/build.sh

sbom:
	mkdir -p $(ART)/sbom
	# Syft generates SBOM; Trivy for vuln report (adjust to your toolchain)
	syft . -o spdx-json > $(ART)/sbom/sbom-$(TS).spdx.json || true
	trivy fs --scanners vuln,secret,misconfig --format json --output $(ART)/reports/trivy-$(TS).json . || true

unit:
	# language-agnostic hook: call your unit runner (pytest, go test, npm test, etc.)
	bash test/unit/run.sh

integration:
	bash test/integration/run.sh

test: unit integration

deploy:
	bash deploy/scripts/deploy.sh

monitor:
	bash monitor/scripts/checks.sh

clean:
	rm -rf $(ART)/sbom $(ART)/reports $(ART)/coverage $(ART)/logs
```

---

## 🔑 Environment templates & validation

**`.env.example`**
```dotenv
# Required
APP_NAME=myapp
APP_ENV=dev
CONTAINER_REGISTRY=ghcr.io/your-org
IMAGE_TAG=latest

# Security
COSIGN_PUBLIC_KEY_PATH=build/cosign.pub

# Optional
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317
```

**`scripts/validate-env.sh`**
```bash
#!/usr/bin/env bash
set -euo pipefail

required=(APP_NAME APP_ENV CONTAINER_REGISTRY IMAGE_TAG)
missing=()
for k in "${required[@]}"; do
  [[ -z "${!k:-}" ]] && missing+=("$k")
done

if (( ${#missing[@]} > 0 )); then
  echo "[env] Missing required vars: ${missing[*]}" >&2
  exit 1
fi

echo "[env] OK — required environment variables present"
```

**`scripts/preflight.sh`**
```bash
#!/usr/bin/env bash
set -euo pipefail
mkdir -p artifacts/sbom artifacts/reports artifacts/coverage artifacts/logs
command -v docker >/dev/null && echo "[preflight] docker found" || echo "[preflight] docker not found"
```

---

## 🏗️ Build agent scaffold

**`build/Dockerfile`** (multi‑stage; Chainguard/Distroless ready)
```dockerfile
# ---- builder (use Chainguard/Wolfi or language-specific official image)
FROM cgr.dev/chainguard/go:1.22 as builder
WORKDIR /src
COPY . .
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    go build -trimpath -ldflags="-s -w" -o /out/app ./...

# ---- runtime (Distroless)
FROM gcr.io/distroless/base-debian12:nonroot
WORKDIR /app
COPY --from=builder /out/app /app/app
USER nonroot
ENTRYPOINT ["/app/app"]
```

**`build/scripts/build.sh`**
```bash
#!/usr/bin/env bash
set -euo pipefail
: "${CONTAINER_REGISTRY:?set}" "${IMAGE_TAG:?set}" "${APP_NAME:?set}"

IMG="$CONTAINER_REGISTRY/$APP_NAME:$IMAGE_TAG"

echo "[build] Building $IMG"
docker build -t "$IMG" -f build/Dockerfile .

echo "[build] Scanning image (trivy)"
mkdir -p artifacts/reports
trivy image --format table "$IMG" | tee "artifacts/reports/trivy-image-$(date +%Y%m%d-%H%M%S).txt" || true

if [[ -n "${COSIGN_PUBLIC_KEY_PATH:-}" && -f "$COSIGN_PUBLIC_KEY_PATH" ]]; then
  echo "[build] Attest/verify with cosign (public key present)"
  cosign sign --yes "$IMG" || true
fi

echo "[build] Pushing $IMG"
docker push "$IMG"
```

**`build/README.md`**
```md
# Build Agent
- Builds the container image (Distroless runtime)
- Scans with Trivy
- Optionally signs with Cosign
- Pushes to registry
```

---

## 🧪 Test agent scaffold

**`test/unit/run.sh`**
```bash
#!/usr/bin/env bash
set -euo pipefail
# Replace with your language runner. Example: Go
mkdir -p artifacts/coverage artifacts/reports
if [[ -f go.mod ]]; then
  go test ./... -coverprofile=artifacts/coverage/coverage.out -json > artifacts/reports/unit-go.json
elif [[ -f package.json ]]; then
  npm test -- --json --outputFile artifacts/reports/unit-node.json
elif [[ -f pyproject.toml || -f requirements.txt ]]; then
  pytest -q --maxfail=1 --disable-warnings --junitxml=artifacts/reports/unit-py.xml --cov=. --cov-report=xml:artifacts/coverage/coverage.xml
else
  echo "No known language detected for unit tests"; exit 0
fi
```

**`test/integration/docker-compose.test.yml`**
```yaml
version: "3.9"
services:
  sut:
    image: ${CONTAINER_REGISTRY}/${APP_NAME}:${IMAGE_TAG}
    environment:
      - APP_ENV=test
    healthcheck:
      test: ["CMD", "sh", "-c", "sleep 1"]
    depends_on: []
```

**`test/integration/run.sh`**
```bash
#!/usr/bin/env bash
set -euo pipefail
if command -v docker-compose >/dev/null; then
  docker-compose -f test/integration/docker-compose.test.yml up --abort-on-container-exit --exit-code-from sut
else
  echo "docker-compose not installed; skipping integration tests"
fi
```

**`test/README.md`**
```md
# Test Agent
- Runs unit tests (language-aware)
- Optional integration tests via docker-compose
- Writes coverage and reports into `artifacts/`
```

---

## 🚀 Deploy agent scaffold

**`deploy/k8s/deployment.yaml`**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ${APP_NAME}
spec:
  replicas: 2
  selector:
    matchLabels: { app: ${APP_NAME} }
  template:
    metadata:
      labels: { app: ${APP_NAME} }
    spec:
      containers:
        - name: app
          image: ${CONTAINER_REGISTRY}/${APP_NAME}:${IMAGE_TAG}
          resources:
            requests: { cpu: "100m", memory: "128Mi" }
            limits: { cpu: "500m", memory: "512Mi" }
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet: { path: /healthz, port: 8080 }
            initialDelaySeconds: 5
            periodSeconds: 5
```

**`deploy/k8s/service.yaml`**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: ${APP_NAME}
spec:
  type: ClusterIP
  selector: { app: ${APP_NAME} }
  ports:
    - name: http
      port: 80
      targetPort: 8080
```

**`deploy/scripts/deploy.sh`**
```bash
#!/usr/bin/env bash
set -euo pipefail
: "${KUBECONFIG:?set}" "${APP_NAME:?set}" "${CONTAINER_REGISTRY:?set}" "${IMAGE_TAG:?set}"

envsubst < deploy/k8s/deployment.yaml | kubectl apply -f -
envsubst < deploy/k8s/service.yaml    | kubectl apply -f -

kubectl rollout status deploy/${APP_NAME} --timeout=120s
```

**`deploy/README.md`**
```md
# Deploy Agent
- Applies K8s manifests with envsubst
- Waits for rollout
- Keep cluster creds out of repo; use CI OIDC to assume role
```

---

## 📈 Monitor agent scaffold

**`monitor/alerts/prom-rules.yaml`**
```yaml
groups:
  - name: app.rules
    rules:
      - alert: HighErrorRate
        expr: sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m])) > 0.05
        for: 10m
        labels:
          severity: page
        annotations:
          summary: High 5xx rate (>5%)
```

**`monitor/dashboards/grafana-dashboard.json`** (placeholder)
```json
{
  "title": "App Overview",
  "panels": [ { "type": "graph", "title": "HTTP RPS" } ]
}
```

**`monitor/scripts/checks.sh`**
```bash
#!/usr/bin/env bash
set -euo pipefail
# Lightweight health checks (replace with SLO probes / synthetic tests)
URL="${HEALTHCHECK_URL:-http://localhost:8080/healthz}"
code=$(curl -s -o /dev/null -w "%{http_code}" "$URL" || true)
[[ "$code" == "200" ]] && echo "[monitor] healthy" || { echo "[monitor] unhealthy ($code)"; exit 1; }
```

**`monitor/README.md`**
```md
# Monitor Agent
- Prometheus alert rules
- Grafana dashboard stub
- Synthetic check script
```

---

## 🤖 GitHub Actions (one per agent)

**`.github/workflows/build.yml`**
```yaml
name: Build
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
      id-token: write
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: { go-version: "stable" }
      - name: Load .env
        run: |
          set -a; source .env.example; set +a
      - name: Login registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Build
        run: make build
      - name: SBOM & Scan
        run: make sbom
```

**`.github/workflows/test.yml`**
```yaml
name: Test
on:
  pull_request:
    branches: [ main ]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Load .env
        run: set -a; source .env.example; set +a
      - name: Unit & Integration
        run: make test
      - name: Upload Coverage
        uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: artifacts/coverage
```

**`.github/workflows/deploy.yml`**
```yaml
name: Deploy
on:
  push:
    tags: [ "v*" ]
jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - name: Configure kubectl (OIDC → cloud role)
        run: |
          echo "configure your cloud role via OIDC here"
      - name: Deploy
        env:
          KUBECONFIG: ${{ secrets.KUBECONFIG_B64 }}
        run: |
          echo "$KUBECONFIG" | base64 -d > kubeconfig
          export KUBECONFIG=$PWD/kubeconfig
          make deploy
```

**`.github/workflows/monitor.yml`**
```yaml
name: Monitor
on:
  schedule:
    - cron: '*/15 * * * *'
  workflow_dispatch:
jobs:
  synthetic:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Synthetic health
        env:
          HEALTHCHECK_URL: ${{ secrets.HEALTHCHECK_URL }}
        run: make monitor
```

---

## 🧱 Agent README template (drop into each agent folder)

```md
# {{AgentName}} Agent
**Owner:** {{Team}}
**Purpose:** {{What this agent does in one sentence}}

## Security
- Least privilege: {{IAM/permissions}}
- Image/Artifact integrity: {{cosign/slsa}}
- Secrets: {{how fetched}}

## Inputs → Outputs
- Inputs: {{env vars, manifests, code}}
- Validation: {{schemas, scanners}}
- Outputs: {{images, reports, logs}}

## Tests
- Unit: {{tool}}
- Integration: {{tool}}
- Runtime: {{scanner}}

## Run
```bash
make {{build|test|deploy|monitor}}
```
```

---

### Notes
- Prefer **Distroless** for single-stage, **Chainguard** for builder stages.
- Always write outputs to `artifacts/` with timestamps.
- Keep secrets out of the repo; use OIDC → cloud roles where possible.
- London TDD: keep `unit` fast; gate merges on unit + minimal integration.

