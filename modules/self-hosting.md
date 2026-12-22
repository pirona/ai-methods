# Self-hosting and infrastructure as code

> **Optional module.** Use it if you run your own servers, cluster or automation platform. Delete it otherwise.

### Describe your setup

| Component | Detail |
|---|---|
| Hypervisor or cloud provider | `<product>` |
| Cluster | `<distribution, number of nodes>` |
| Storage | `<type, redundancy, backup policy, snapshot support>` |
| Network | `<zones or VLANs, what is isolated from what>` |
| Monitoring | `<tool, where alerts go>` |

| Service | Purpose | Constraint worth knowing |
|---|---|---|
| `<service>` | `<purpose>` | `<pinned version, known limitation…>` |

### Rules

1. **New machines are created by infrastructure as code** (OpenTofu, Terraform…), from a dedicated repository, with
   a least-privilege API user — never by hand. Existing machines are not imported without approval.
2. **Alerts over manual polling**: monitoring pushes a notification when something is wrong.
3. **Storage without redundancy is stated as such**; no storage redesign without prior discussion.
4. **Notifications**: one restricted account per integration, denied by default.

### Ansible

- Lint: **ansible-lint** + **PEP8** on all playbooks
- No hardcoded secrets — use Ansible Vault or environment variables
- Mandatory idempotence: every task must be safely re-runnable

### GitLab CI/CD

- Pipelines defined in versioned `.gitlab-ci.yml`
- Sensitive variables in CI/CD Variables (masked + protected)
- Canonical stages: `validate → build → test → deploy`

### Kubernetes

- GitOps: the cluster state comes from Git, not from manual `kubectl apply`.
- Node patching always follows drain → update → uncordon.
- Never commit secrets in plaintext — use sealed-secrets, Vault or an equivalent.
- Use a read-only context by default, and an admin one only when needed.

### Workflow automation platform

- Use persistent workflow state (e.g. n8n's `getWorkflowStaticData('global')`) for
  cross-execution deduplication
- Some downstream services reject SVG URLs — use direct JPG URLs instead
- Dynamic array expressions can be problematic with certain destinations:
  prefer hardcoded item objects when needed
- Avoid OAuth2 race conditions on shared credentials across workflows:
  stagger schedules, add retry logic
