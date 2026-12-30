## 🔐 Role-Based Access Control (RBAC) Matrix

| Resource | Management | HR | Finance | IT | Sales | Red Team | Blue Team |
|---|---|---|---|---|---|---|---|
| Employee records | Limited | Full | None | Limited | None | Request | Necessary |
| Financial system | Read | None | Full | Technical | None | None | None |
| Helpdesk | Submit | Submit | Submit | Full | Submit | Submit | Necessary |
| Customer system | Read | None | Limited | Technical | Limited | None | Necessary |

### Access Level Definitions
* **`Full`:** Complete read, write, administrative, and operational control over the resource.
* **`Limited`:** Restricted read/write access scoped strictly to job-specific records or fields.
* **`Technical`:** Backend infrastructure, maintenance, and integration access without business-data modification rights.
* **`Read`:** Read-only access to reports and records, with no changes.
* **`Submit`:** Ability to create and track standard user tickets or requests.
* **`Request`:** No standing access; requires formal, time-bound approval (e.g., JIT/PAM or scoped RoE authorization).
* **`Necessary`:** Read/audit access granted strictly on a need-to-know basis for active incident response or investigations.
* **`None`:** Explicitly denied access.
