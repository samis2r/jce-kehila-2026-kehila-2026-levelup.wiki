## Risk Table

| # | Description of Risk | Prob (%) | Impact (L, M, H, VH) | Risk Code | Mitigation Plan / Contingency Plan | Status (to be checked periodically) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Student PIN Brute-Force:** Due to the short 4-digit PIN, a student might guess another student's PIN to log in and alter their assignment submissions. | 10-20% | M | Risk 3 | Implement an account lockout mechanism after 5 failed login attempts. | |
| 2 | **PIN Generation Collision:** The system might randomly generate an already existing 4-digit PIN for a new student, causing login conflicts. | 5-10% | H | Risk 2 | Query the Firestore database to verify PIN uniqueness before saving the new student record. | |
| 3 | **Cross-Tenant Data Leakage:** A bug in Firestore queries could accidentally expose students or materials from one school to an Instructor of a different school. | 5-10% | VH | Risk 5 | Implement strict Firestore Security Rules requiring the `orgId` to match the user's token for all read/write operations. | |
| 4 | **Privilege Escalation (Role Confusion):** A client-side routing error could allow a Student to bypass restrictions and access the Instructor Dashboard. | <5% | VH | Risk 1 | Use Firebase Custom Claims (server-side) to verify user roles and enforce strict route guards in Flutter Web. | |
| 5 | **Firebase Quota Exhaustion:** Unoptimized database queries (e.g., fetching the whole roster repeatedly) could quickly exhaust the free Firebase limits, freezing the system. | 10-20% | H | Risk 10 | Implement local State Management and caching in Flutter to minimize unnecessary database reads. | |
| 6 | **GitHub Merge Conflicts:** Multiple team members editing the same Flutter files simultaneously could cause severe merge conflicts, delaying development or breaking the build. | 5-10% | H | Risk 8 | Divide tasks clearly, use separate Git branches for each feature, and require Pull Request (PR) reviews before merging. | |

## Monitoring & Review

- **Weekly** review of high and very high-risk items (Risk Codes: 1, 2, 5, 8, 10 based on matrix).
- **Monthly** review of medium-risk items (Risk Codes: 3 based on matrix).
- **Immediate** review upon incident occurrence.