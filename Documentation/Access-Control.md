## 🔐 Role-Based Access Control (RBAC) Matrix

| Resource | HR | Finance | IT | Red Team | Blue Team |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Employee Records** | `Full` | `None` | `Limited` | `Request` | `Necessary` |
| **Financial System** | `None` | `Full` | `Technical` | `None` | `None` |
| **Helpdesk** | `Submit` | `Request` | `Full` | `Request` | `Necessary` |
| **Customer System** | `Limited` | `Technical` | `Full` | `None` | `Full` |

### Access Level Definitions
* **`Full`:** Complete read, write, administrative, and operational control over the resource.
* **`Limited`:** Restricted read/write access scoped strictly to job-specific records or fields.
* **`Technical`:** Backend infrastructure, maintenance, and integration access without business-data modification rights.
* **`Submit`:** Ability to create and track standard user tickets or requests.
* **`Request`:** No standing access; requires formal, time-bound approval (e.g., JIT/PAM or scoped RoE authorization).
* **`Necessary`:** Read/audit access granted strictly on a need-to-know basis for active incident response or investigations.
* **`None`:** Explicitly denied access.
