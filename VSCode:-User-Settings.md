# VSCode: User Settings
## Extensions
- Live Server
- Material Theme Icons
- Prettier - Code Formatter
- Python
- Pylance
- Vim
- YAML

## settings.json
```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.inlineSuggest.enabled": true,
  "editor.quickSuggestions": {
    "strings": true
  },
  "editor.tabSize": 2,
  "explorer.confirmDelete": false,
  "explorer.confirmDragAndDrop": false,
  "files.autoSave": "afterDelay",
  "github.copilot.enable": {
    "*": true,
    "yaml": false,
    "plaintext": false,
    "markdown": false,
    "scminput": false
  },
  "html.format.enable": false,
  "javascript.updateImportsOnFileMove.enabled": "always",
  "liveServer.settings.donotVerifyTags": true,
  "liveServer.settings.donotShowInfoMsg": true,
  "[python]": {
    "editor.formatOnType": true,
    "editor.defaultFormatter": "ms-python.python"
  },
  "security.workspace.trust.untrustedFiles": "open",
  "typescript.updateImportsOnFileMove.enabled": "always",
  "tailwindCSS.includeLanguages": {
    "html": "html",
    "javascript": "javascript",
    "typescript": "typescript",
    "css": "css"
  },
  "vim.easymotion": true,
  "vim.incsearch": true,
  "vim.useSystemClipboard": true,
  "vim.useCtrlKeys": true,
  "vim.hlsearch": true,
  "vim.insertModeKeyBindings": [
    {
      "before": ["j", "f"],
      "after": ["<Esc>"]
    },
    {
      "before": ["f", "j"],
      "after": ["<Esc>"]
    }
  ],
  "workbench.colorTheme": "Material Theme Palenight High Contrast",
  "workbench.iconTheme": "material-icon-theme"
}
```

```
# OIDC-Based Deployment Architecture for GitHub Actions to AWS in an Enterprise Hub-and-Spoke Model

## 1. Overview

This document provides a formal technical description of how OpenID Connect (OIDC) authentication between GitHub Actions and AWS can be used in an enterprise environment that employs a hub‑and‑spoke AWS account model. It additionally outlines a proposed pattern in which GitHub Actions performs application-level checks while AWS CodePipeline—centralized in a DevOps "hub" account—governs deployments to spoke accounts (dev, test, prod). The document concludes with an implementation plan for a minimal viable product (MVP) demonstration.

---

## 2. Background: OIDC Authentication Between GitHub and AWS

### 2.1 What OIDC Provides

OpenID Connect (OIDC) allows GitHub Actions to request short‑lived identity tokens from GitHub’s identity provider. AWS IAM can be configured to trust these tokens, enabling GitHub workflows to assume roles without storing long‑lived AWS credentials.

### 2.2 GitHub → AWS OIDC Trust Setup

On the AWS side:

* An **OIDC identity provider** is created referencing GitHub’s token issuer.
* IAM roles are configured with trust policies that allow assumption only when GitHub-issued identity tokens contain expected claims.

On the GitHub side:

* Workflows request OIDC tokens and use `aws-actions/configure-aws-credentials` to exchange the token for temporary AWS credentials.

### 2.3 Strengths of OIDC

* Eliminates long-lived AWS access keys.
* Allows central governance of which GitHub repos, branches, and workflows may assume roles.
* Supports fine‑grained conditions (claims-based access).

---

## 3. Enterprise Context: Hub-and-Spoke Deployment Model

### 3.1 Account Structure

* **Hub Account (DevOps):** Contains centralized automation such as CodePipeline, shared tooling, and deployment orchestration.
* **Spoke Accounts:**

  * Dev
  * Test (or pre‑prod)
  * Prod

### 3.2 Deployment Goals

* Delivery teams must not deploy directly to production.
* All infrastructure deployments must follow an ordered promotion path (dev → test → prod).
* GitHub workflows must perform quality checks but **must not independently decide** whether deployment to prod is permissible.
* Deployment sequencing and environment-level authorization must be centrally governed.

---

## 4. Architectural Pattern: GitHub Performs Checks, Hub Pipelines Own Deployment

### 4.1 Rationale

IAM conditions alone cannot enforce granular corporate governance without creating brittle, unscalable role configurations. Conversely, GitHub Actions workflows are under the control of delivery teams—so relying solely on workflow structure risks bypassing required checks.

### 4.2 Proposed Pattern

1. **GitHub Actions executes quality gates** (linting, unit tests, code scanning, artifact creation).
2. At the end of the workflow, GitHub **produces a cryptographically verifiable "proof-of-validation" artifact**.
3. GitHub triggers a pipeline execution in the hub account (e.g., `StartPipelineExecution`).
4. **AWS CodePipeline validates the proof-of-validation artifact** before beginning the deployment stages.
5. CodePipeline promotes the artifact through dev → test → prod based solely on pipeline logic; delivery teams cannot alter this sequence.

### 4.3 Benefits

* Delivery teams cannot bypass mandatory checks because only CodePipeline (not GitHub) controls deployment sequencing.
* Pipelines enforce enterprise policy through central governance.
* GitHub retains flexibility in workflow design, but must still produce enterprise‑required validation artifacts.

---

## 5. Trust Safeguards: Ensuring Validation Cannot Be Spoofed

### 5.1 The Core Challenge

Delivery teams could attempt to forge proof artifacts unless safeguards are in place.

### 5.2 Recommended MVP Solution: Signed Validation Token

A GitHub workflow generates a signature that proves:

* Required checks were executed.
* The token was produced by an approved workflow.

The signature is created using an HMAC or asymmetric key pair:

* **Private key or HMAC secret:** available only to centrally maintained GitHub reusable workflows.
* **Public key or verification secret:** stored in hub pipelines for verification.

Delivery teams cannot forge the signature because they do not have access to signing keys.

### 5.3 Strengthened Future-State Options

* Central “validation service” that records successful workflow run metadata.
* GitHub environment protection rules.
* GitHub branch protection and required status checks.

---

## 6. MVP / POC Implementation Plan

### 6.1 Phase 1 — OIDC Integration

1. Configure AWS IAM OIDC provider for GitHub.
2. Create minimal IAM role in the hub account trusted via OIDC.
3. Configure GitHub workflow to assume this role and trigger the pipeline.

### 6.2 Phase 2 — Signed Validation Artifact

**GitHub Actions:**

1. Run tests, static analysis, linting, builds.
2. Use a centralized reusable workflow to generate a signature (HMAC or asymmetric) only if all checks pass.
3. Upload the signed token alongside build artifacts.

**AWS CodePipeline:**

1. First pipeline stage invokes a Lambda function.
2. Lambda retrieves the validation token.
3. Lambda verifies the signature using the shared verification key.
4. If verification fails, pipeline halts and marks as failed.

### 6.3 Phase 3 — Environment Promotion

1. CodePipeline deploys to dev.
2. After dev success, automatically advances to test.
3. After test success, automatically advances to prod.

### 6.4 Phase 4 — Demonstration

Produce a POC showing:

* GitHub workflow runs checks → produces signed token.
* CodePipeline rejects unsigned or malformed tokens.
* CodePipeline performs controlled promotion through dev/test/prod.
* Delivery teams cannot modify the pipeline or sign the token.

---

## 7. Future Improvements

* Introduce GitHub branch protections ensuring only approved workflows run on protected branches.
* Implement a centralized validation API for higher security.
* Use AWS Signer for signing infrastructure artifacts.
* Expand conditions in IAM trust policies as enterprise patterns solidify.

---

## 8. Summary

This architecture ensures:

* No GitHub workflow can deploy directly to prod.
* All deployments follow a centrally orchestrated, auditable promotion path.
* All deployments originate from verified, trusted workflows.
* OIDC enables secure, credential‑less authentication.

This MVP provides a strong foundation that can evolve into a fully enterprise‑grade deployment governance system.

```