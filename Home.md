## Self-Service Password Reset (SSPR)

### What is SSPR?
Self-Service Password Reset (SSPR) is a feature within Microsoft Entra ID that allows users to reset their own forgotten passwords or unblock their locked accounts without requiring IT assistance.

### Key Benefits of SSPR:
* **Reduced IT Costs:** Significantly lowers the burden on IT helpdesk staff, freeing up resources.
* **Improved User Productivity:** Users can quickly regain access to their accounts, reducing downtime and enhancing productivity by unblocking themselves.
* **Enhanced User Experience:** Provides convenience and a streamlined, time-efficient process for password recovery.

### Who Can Use SSPR? (Prerequisites)
SSPR is not universally available and requires specific conditions:
1.  **Licensing:** An appropriate Microsoft Entra ID license is required, typically **Microsoft Entra ID P1 or P2**. Basic SSPR features are also available with certain Microsoft 365 Business Standard or higher licenses.
2.  **Administrator Enablement:** Once the organization has the necessary license, an administrator must enable the SSPR feature for specific users or groups.

### User Registration for SSPR:
* **Crucial Step:** The most critical part for users is the initial registration of authentication methods *before* they need to reset their password.
* **Recommendation:** Users are advised to register at least two different authentication methods to verify their identity during a password reset.
* **Examples of Authentication Methods:** Security questions, authenticator apps, authentication devices (e.g., FIDO2 security keys), or biometrics.
* **Authentication Data Confirmation:** Administrators can configure policies that periodically prompt users (e.g., every 180 days) to reconfirm their registered authentication information to ensure it remains up-to-date.

### Important Considerations for Authentication Methods:
* **Security Questions:** These are used exclusively for the password recovery process and *not* for the regular sign-in process.

### SSPR for Administrator Accounts:
* **Stricter Rules:** Administrator accounts have more stringent security rules regarding SSPR.
* **Authentication Method Restrictions:** Admins **cannot** use security questions as one of their required authentication methods for SSPR. If two methods are required, neither can be a security question.
* **Notifications for Security & Visibility:** When an administrator performs an SSPR, other administrators receive notifications. Specifically, Helpdesk Administrator or Password Administrator roles are notified first, followed by User Administrators, and then Global Administrators if no other specific roles are assigned. This provides enhanced security and visibility.

### SSPR in Hybrid Environments (Microsoft Entra ID & On-Premises AD):
* **Password Writeback:** For organizations with hybrid setups (Microsoft Entra ID synchronized with on-premises Active Directory), SSPR supports "Password Writeback."
* **Synchronization:** When a password is reset in the cloud using SSPR, it is automatically synchronized back to the local Active Directory. This process is managed by **Microsoft Entra Connect Sync**.
* **Instant Access:** The newly reset password works across all synchronized platforms instantly.
* **Minimum Password Age:** For password writeback to work most efficiently, the Group Policy for "Minimum password age" in the on-premises Active Directory should be set to `0`.

---

![NotebookLM Mind Map](https://github.com/user-attachments/assets/809201b8-8473-430a-a5bc-f301b100d284)
