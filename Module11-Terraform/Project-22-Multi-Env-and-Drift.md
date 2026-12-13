<div align="center">
<img src=https://static.wixstatic.com/media/1c706c_a5df0ad56f894928bf858a74ba744b32~mv2.png/v1/fit/w_2500,h_1330,al_c/1c706c_a5df0ad56f894928bf858a74ba744b32~mv2.png width="400" height="200">
 </div>

# <div align="center"> Project 22 — Multi-Environment Promotion, Remote State and Drift Detection </p>

# <div align="center"> DevOps Instructor-led Training </div>

# <div align="right"> $`\textcolor{brown}{\text{Contact us: }}`$  &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; </div>

<div align="right"> T O A C C E L E R A T E Y O U R C A R E E R G R O W T H </div>

### <div align="right"> For questions and more details: </div>

<div align="right"> <img src=https://w7.pngwing.com/pngs/759/922/png-transparent-telephone-logo-iphone-telephone-call-smartphone-phone-electronics-text-trademark-thumbnail.png width="20" height="20"> +91 98712 72900 </div>

<div align="right"> <img src=https://pbs.twimg.com/profile_images/1450734615946219520/jmBHQRRa_400x400.jpg width="20" height="20"> https://www.thecloudtrain.com </div>

<div align="right"> <img src=https://icons.iconarchive.com/icons/martz90/circle/512/email-icon.png width="20" height="20"> support@thecloudtrain.com </div>

<div align="right"> <img src=https://png.pngtree.com/png-vector/20221018/ourmid/pngtree-whatsapp-icon-png-image_6315990.png width="20" height="20"> +91 98712 72900 </div>

#
</br>

## $`\textcolor{red}{\text{NOTE: USE UBUNTU 26.04 LTS VIRTUAL MACHINES FOR ALL THE LABS}}`$

# Project 22 — Multi-Environment Promotion, Remote State and Drift Detection

| | |
|---|---|
| **Module** | 11 — Terraform |
| **Level** | L3 — Senior |
| **Role you play** | Cloud Platform Engineer owning the IaC platform across dev, staging and production |
| **Scope** | `Terraform-hands-on.md` — state, backends, workspaces, variables, modules, `import`, `-target` |

---

## 1. Business problem

A platform team maintains development, staging and production configurations. Teams make out-of-band changes, an operator occasionally selects the wrong environment, and CI cannot distinguish a clean plan from drift or a planning error. There is no safe recovery runbook or evidence trail. Design an environment-aware Terraform workflow with predictable blast radius, detectable drift, reproducible recovery, and auditable change gates.

**Success means:** all three environments coexist; changes in dev do not affect stage/prod; drift generates plan exit code 2; approved reconciliation restores the declared state; a wrong-environment plan fails; and an incident can be diagnosed from captured evidence.

## 2. Objectives and scope

1. Separate environments with Terraform workspaces **and distinct physical resource paths**.
2. Use a single reusable root module and versioned `.tfvars` inputs.
3. Enforce a workspace-to-environment safety precondition.
4. Detect unauthorized changes using refresh and `-detailed-exitcode`.
5. Compare refresh-only inspection with ordinary reconciliation.
6. Practice change approval, rollback, blast-radius analysis, and state inspection.
7. Produce a provider-neutral CI drift-check script with distinct exit codes.
8. Exercise incident scenarios: file drift, deletion, wrong workspace, invalid configuration, and interrupted apply.
9. Demonstrate cleanup and evidence capture.

**Out of scope:** cloud VPCs/VMs, cloud IAM, real remote backend configuration, shared state locking, secrets management, and production authorization. For team production usage, select an access-controlled remote backend with locking and separate credentials/state per environment.

## 3. Prerequisites and guardrails

- Terraform CLI >= 1.5; POSIX shell (`bash` recommended); filesystem write permissions.
- Provider download access on first `terraform init` or an approved provider mirror.
- Use a disposable directory. Never copy this local backend pattern into a multi-operator production workflow.
- Never commit `.terraform/`, `terraform.tfstate*`, `terraform.tfstate.d/`, plan binaries, or secrets.

```bash
terraform version
mkdir -p project22/envs project22/scripts
cd project22
cat <<'EOF_GIT' > .gitignore
.terraform/
terraform.tfstate*
terraform.tfstate.d/
*.tfplan
generated/
crash.log
EOF_GIT
```

## 4. Architecture and environment contract

```text
                        ONE TERRAFORM ROOT
                  main.tf + versions.tf + inputs
                              |
             +----------------+----------------+
             |                |                |
        workspace dev    workspace stage   workspace prod
        dev.tfvars        stage.tfvars      prod.tfvars
        own state         own state         own state
             |                |                |
      generated/dev/   generated/stage/   generated/prod/
      application.conf  application.conf  application.conf
```

A workspace isolates **state**, not permissions or physical infrastructure. The configuration uses distinct filenames to prevent cross-environment collisions. The precondition catches a mismatched workspace/variable pairing; it is not an access-control boundary.

## 5. Implementation: reusable configuration

### 5.1 Provider and version pinning

```bash
cat <<'EOF_TF' > versions.tf
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
  backend "local" {}
}
EOF_TF
```

### 5.2 Validated inputs

```bash
cat <<'EOF_TF' > variables.tf
variable "environment" {
  type = string
  validation {
    condition     = contains(["dev", "stage", "prod"], var.environment)
    error_message = "environment must be dev, stage or prod"
  }
}
variable "application" {
  type    = string
  default = "orders-api"
}
variable "replicas" {
  type = number
  validation {
    condition     = var.replicas >= 1 && var.replicas <= 10
    error_message = "replicas must be between 1 and 10"
  }
}
EOF_TF
```

### 5.3 Resource, guard and outputs

```bash
cat <<'EOF_TF' > main.tf
resource "terraform_data" "environment_guard" {
  input = var.environment
  lifecycle {
    precondition {
      condition     = terraform.workspace == var.environment
      error_message = "Workspace must equal var.environment; stop and select the correct workspace"
    }
  }
}

resource "local_file" "application_config" {
  depends_on = [terraform_data.environment_guard]
  filename   = "${path.module}/generated/${var.environment}/application.conf"
  content = join("\n", [
    "application=${var.application}",
    "environment=${var.environment}",
    "replicas=${var.replicas}",
    "managed_by=terraform",
    ""
  ])
  file_permission = "0644"
}
EOF_TF
cat <<'EOF_TF' > outputs.tf
output "workspace" { value = terraform.workspace }
output "managed_file" { value = local_file.application_config.filename }
output "desired_replicas" { value = var.replicas }
EOF_TF
```

### 5.4 Environment contract

```bash
cat <<'EOF_TF' > envs/dev.tfvars
environment = "dev"
application = "orders-api"
replicas = 1
EOF_TF
cat <<'EOF_TF' > envs/stage.tfvars
environment = "stage"
application = "orders-api"
replicas = 2
EOF_TF
cat <<'EOF_TF' > envs/prod.tfvars
environment = "prod"
application = "orders-api"
replicas = 4
EOF_TF
terraform fmt -recursive
terraform init
terraform validate
```

**Review checkpoint:** `.terraform.lock.hcl` should be committed to source control; it pins the resolved provider version and checksums. The version constraint alone does not lock an exact release.

## 6. Deployment drill: three environments

```bash
terraform workspace new dev
terraform plan -var-file=envs/dev.tfvars -out=dev.tfplan
terraform apply dev.tfplan

terraform workspace new stage
terraform plan -var-file=envs/stage.tfvars -out=stage.tfplan
terraform apply stage.tfplan

terraform workspace new prod
terraform plan -var-file=envs/prod.tfvars -out=prod.tfplan
terraform apply prod.tfplan

terraform workspace list
find generated -name application.conf -type f -print -exec cat {} \;
```

**Gate:** Review the saved plan before approval. Saved plans can contain sensitive values and become stale; store them securely and do not reuse after a state/configuration change. Expected: three files with replicas 1, 2, and 4. Never use `-auto-approve` in the change-approval drill.

## 7. SOP SRE-TF-022: change management

| Phase | Required action | Stop condition |
|---|---|---|
| Identify | `terraform workspace show`; compare matching tfvars | Wrong workspace |
| Validate | `terraform fmt -check -recursive && terraform validate` | Syntax or validation failure |
| Plan | `terraform plan -var-file=envs/ENV.tfvars -out=change.tfplan` | Unexpected replacement or deletion |
| Assess | Review planned resources, state and dependencies | Unknown blast radius |
| Approve | Record operator, environment, reason, plan summary | Missing approval for controlled environments |
| Apply | `terraform apply change.tfplan` | Errors or unexpected behavior |
| Verify | Fresh `terraform plan -detailed-exitcode` | Exit 1 or 2 |
| Record | Store sanitized evidence, decision and outcome | Missing audit trail |

**Important:** Terraform plan is not a security policy engine. Production enforcement needs policy-as-code, remote state controls, protected branches, and identity separation.

## 8. Drill A: drift detection and classification

```bash
terraform workspace select dev
cat generated/dev/application.conf
printf 'application=orders-api\nenvironment=dev\nreplicas=99\nmanaged_by=manual\n' > generated/dev/application.conf
terraform plan -var-file=envs/dev.tfvars -detailed-exitcode
rc=$?
printf 'DRIFT_CHECK_EXIT=%s\n' "$rc"
```

| Exit code | Meaning | Automation response |
|---|---|---|
| 0 | No changes | Pass |
| 1 | Terraform error | Fail and investigate |
| 2 | Planned change, possibly drift | Flag for review; do not auto-apply blindly |

The `local_file` provider can plan to **replace** a file whose content was changed out of band. A plan exit 2 is not always drift: it also represents intended configuration changes. Classify the change by comparing source-control changes and the refreshed resource state.

## 9. Drill B: reconcile and verify

```bash
terraform apply -var-file=envs/dev.tfvars
cat generated/dev/application.conf
terraform plan -var-file=envs/dev.tfvars -detailed-exitcode
```

Expected: `replicas=1`, `managed_by=terraform`, and a clean final plan (exit 0). If the plan still differs, stop and inspect before repeating apply.

## 10. Drill C: refresh-only versus repair

```bash
printf 'tampered again\n' > generated/dev/application.conf
terraform plan -refresh-only -var-file=envs/dev.tfvars
cat generated/dev/application.conf
terraform plan -var-file=envs/dev.tfvars
terraform apply -var-file=envs/dev.tfvars
```

**Interpretation:** refresh-only inspects external changes and proposes state/output updates; it does **not** repair the resource. Normal plan/apply reconciles declared configuration. `terraform apply -refresh-only` is a separate state-management decision, not a repair step.

## 11. Drill D: failure injection and recovery

### 11.1 Missing managed file

```bash
rm generated/dev/application.conf
terraform plan -var-file=envs/dev.tfvars
terraform apply -var-file=envs/dev.tfvars
```

Expected: Terraform notices the missing file and recreates it. Record whether the plan proposes create/replacement.

### 11.2 Wrong workspace

```bash
terraform workspace select prod
terraform plan -var-file=envs/dev.tfvars
```

Expected: precondition failure. **Do not apply.** Restore correct pairing:

```bash
terraform plan -var-file=envs/prod.tfvars
```

### 11.3 Configuration change versus drift

Change `replicas` in `envs/dev.tfvars` from 1 to 3, then:

```bash
terraform workspace select dev
terraform plan -var-file=envs/dev.tfvars
```

This is a **desired change**, not unauthorized drift. Review, apply if approved, and restore the file to `replicas = 1` afterward; apply again to return to baseline.

### 11.4 Interrupted apply / lock contention (discussion drill)

Run two applies concurrently only in a disposable lab and observe state locking behavior. **Do not delete `.terraform.tfstate.lock.info` or use `-lock=false` to bypass an active writer.** If a process was interrupted, verify no Terraform process remains, inspect state and resources, then use `terraform force-unlock` only if a stale lock is confirmed and the backend supports it. The local backend is not suitable for multi-user shared operations.

## 12. Drill E: automated drift gate

Create a reusable script that distinguishes clean, drift and error outcomes. It does **not** perform an apply.

```bash
cat <<'EOF_SCRIPT' > scripts/check-drift.sh
#!/usr/bin/env bash
set -u
ENVIRONMENT="${1:?Usage: scripts/check-drift.sh dev|stage|prod}"
case "$ENVIRONMENT" in dev|stage|prod) ;; *) echo 'Invalid environment' >&2; exit 1;; esac
CURRENT="$(terraform workspace show)" || exit 1
if [ "$CURRENT" != "$ENVIRONMENT" ]; then
  echo "Workspace mismatch: current=$CURRENT expected=$ENVIRONMENT" >&2
  exit 1
fi
terraform fmt -check -recursive || exit 1
terraform validate || exit 1
terraform plan -input=false -var-file="envs/${ENVIRONMENT}.tfvars" -detailed-exitcode
rc=$?
case "$rc" in
  0) echo 'CLEAN: no changes'; exit 0 ;;
  2) echo 'CHANGE DETECTED: review plan'; exit 2 ;;
  *) echo 'ERROR: plan failed' >&2; exit 1 ;;
esac
EOF_SCRIPT
chmod +x scripts/check-drift.sh
terraform workspace select dev
./scripts/check-drift.sh dev
```

**CI integration:** run independently per environment with matching backend/state and identity; publish sanitized plan evidence; fail or require approval on exit 2. Do not blindly turn exit 2 into `terraform apply`. For robust automation, use `if ./scripts/check-drift.sh dev; then ... else rc=$?; ... fi` to preserve the status under `set -e`.

## 13. Incident response: 2 a.m. triage

```text
Alert: unexpected Terraform plan
  |
  +-- Exit 1? -> inspect provider/auth/validation/state errors; do not apply
  |
  +-- Exit 2? -> compare Git change + workspace + plan
                  |
                  +-- Approved change? -> standard review and apply
                  |
                  +-- Out-of-band drift? -> capture evidence; assess blast radius
                                             |
                                             +-- Safe to restore? -> approved apply
                                             +-- Unsafe/unknown? -> escalate, preserve state
```

**Evidence capture (avoid sharing secrets):**

```bash
terraform workspace show
terraform state list
terraform show -no-color    # review locally; state can contain sensitive data
terraform plan -var-file=envs/dev.tfvars -no-color
```

| Symptom | Likely cause | First response |
|---|---|---|
| File differs | Manual edit | Capture diff; review plan; reconcile |
| File absent | Deleted outside Terraform | Review plan; recreate if safe |
| Plan guard fails | Wrong workspace/tfvars | Select correct workspace; no apply |
| Exit 1 | Invalid config, missing provider, filesystem issue | Fix root cause; rerun plan |
| Exit 2 after source change | Intentional change or drift | Classify against approved change |
| Lock error | Concurrent writer or stale lock | Identify active writer; never bypass casually |
| State lost | Local state deletion | Restore backed-up state; do not blindly reapply |

**Golden rule:** restore known-good configuration only after confirming the correct environment and blast radius. A rollback of HCL alone does not necessarily reverse every external side effect.

## 14. State and governance design review (L3 discussion)

Answer and document:

1. Why are workspaces insufficient as a security boundary?
2. How would you migrate this lab to three separate remote states with locking?
3. How would you isolate production credentials and approvals?
4. What happens if a state file is lost while managed resources still exist?
5. When is `terraform import` preferable to recreation? What are the import ID and provider constraints?
6. Why does `plan -detailed-exitcode` not distinguish intended change from drift by itself?
7. What should be included in a disaster-recovery procedure for backend state?
8. How do you prevent concurrent deployments to the same environment?

**Production recommendation:** separate state and credentials for sensitive environments, encrypted state storage, locking, state backups, least privilege, policy checks, protected Git branches, and manual approval for destructive plans. No cloud backend is mandatory for the lab.

## 15. Acceptance tests and evidence

| Test | Evidence | Pass condition |
|---|---|---|
| Multi-environment | `workspace list`, three files | dev/stage/prod exist and differ |
| Workspace guard | Wrong-pairing plan output | Plan fails safely |
| Drift | Tampered file + detailed plan | Exit 2 and corrective action |
| Reconciliation | Applied file + subsequent plan | Desired content; exit 0 |
| Refresh-only | Refresh-only output + file contents | File remains changed until normal apply |
| Isolation | Stage/prod plans after dev drift | No unintended changes |
| Automation | Script outputs | 0/1/2 distinguished correctly |
| Cleanup | Workspace list and file checks | No lab resources remain |

## 16. Cleanup

```bash
terraform workspace select dev
terraform destroy -var-file=envs/dev.tfvars
terraform workspace select stage
terraform destroy -var-file=envs/stage.tfvars
terraform workspace select prod
terraform destroy -var-file=envs/prod.tfvars
terraform workspace select default
terraform workspace delete dev
terraform workspace delete stage
terraform workspace delete prod
find generated -type f 2>/dev/null || true
```

Review each destroy plan before confirming. Remove leftover empty directories only after verifying no resources or state are needed. Never delete state first.

## 17. References

- Target source: https://github.com/vistasunil/CT_DevOps_live_Projects/blob/main/Module11-Terraform/Project-22-Multi-Env-and-Drift.md
- Terraform workspaces: https://developer.hashicorp.com/terraform/cli/workspaces
- Terraform plan: https://developer.hashicorp.com/terraform/cli/commands/plan
- Local file provider: https://registry.terraform.io/providers/hashicorp/local/latest/docs/resources/file
