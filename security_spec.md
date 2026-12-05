# Security Specification & Payload-First TDD (`security_spec.md`)

## 1. Data Invariants
1. **Zero Public Access**: No unauthenticated user (`request.auth == null`) or unverified email (`request.auth.token.email_verified != true`) may read or write any document in any collection.
2. **Role Separation (RBAC)**:
   - `admin`: Bootstrapped email (`bouchra.GG@gmail.com`, verified) or document in `/admins/{uid}` or `/staff_access/{uid}` with `role == 'admin'` and `isActive == true`.
   - `guard` (الحراسة): Document in `/staff_access/{uid}` with `role == 'guard'` and `isActive == true`. May read students/timetable/config and create/update `attendance_records` (gate scanning), but cannot delete students, alter settings, modify staff roles, or trigger migrations.
   - `teacher` (أستاذ): Document in `/staff_access/{uid}` with `role == 'teacher'` and `isActive == true`. May read students/timetable/config and create/update their own `teacher_sessions` (`ownerUid == request.auth.uid`) while status is `draft` or `submitted` (cannot unlock/modify `approved` or `locked` sessions).
3. **Anti-Privilege-Escalation**: Non-admins can NEVER create, update, or delete `/admins/{uid}`, `/staff_access/{uid}`, `/users/{userId}`, `/backups/{backupId}`, or `/school_config/{configId}`.
4. **Deterministic Path IDs**: All document IDs in single-doc rules (`get`, `create`, `update`, `delete`) must satisfy `isValidId(id)` (`^[a-zA-Z0-9_\-]+$`, length `1..128`).
5. **Strict Schema & No Ghost Fields**: Every write must pass `isValid[Entity](incoming())`, enforcing `keys().hasAll(...)` and `keys().hasOnly(...)` and strict `.size()` bounds on every string and array.
6. **Terminal State Protection**: Once a `teacher_sessions` document reaches `approved` or `locked`, teachers cannot modify it (`existing().status != 'approved' && existing().status != 'locked'`).

---

## 2. The "Dirty Dozen" Attack Payloads (All MUST Return PERMISSION_DENIED)

1. **Unauthenticated Student Read**: `auth = null`, `get('/students/SA-2026-101')` -> `PERMISSION_DENIED`.
2. **Unverified Email Admin Spoof**: `auth = { uid: 'u1', token: { email: 'bouchra.GG@gmail.com', email_verified: false } }`, `list('/students')` -> `PERMISSION_DENIED`.
3. **Self-Assigned Admin Escalation**: Teacher writes `/admins/teacher_uid` `{ uid: 'teacher_uid', email: 't@school.dz', role: 'admin', active: true, createdAt: '2026-11-17T00:00:00Z' }` -> `PERMISSION_DENIED`.
4. **Staff Access Self-Promotion**: Guard updates `/staff_access/guard_uid` changing `role` from `'guard'` to `'admin'` -> `PERMISSION_DENIED`.
5. **Ghost Field Injection (Shadow Update)**: Admin creates `/students/SA-999` with valid fields plus `"isSuperUser": true` -> `PERMISSION_DENIED` (blocked by `keys().hasOnly(...)`).
6. **ID Poisoning (1.5KB / Invalid Chars)**: Admin writes `/students/invalid id with spaces and $pecial` -> `PERMISSION_DENIED` (blocked by `isValidId`).
7. **Guard Deleting Student**: Guard calls `delete('/students/SA-2026-101')` -> `PERMISSION_DENIED`.
8. **Guard Modifying School Settings**: Guard updates `/school_config/settings` -> `PERMISSION_DENIED`.
9. **Teacher Modifying Locked Session**: Teacher updates `/teacher_sessions/SES-1` where `existing().status == 'locked'` -> `PERMISSION_DENIED`.
10. **Teacher Spoofing Another Teacher's Session**: Teacher A creates `/teacher_sessions/SES-2` with `ownerUid: 'teacher_B_uid'` -> `PERMISSION_DENIED`.
11. **Oversized String / Denial of Wallet**: Admin creates `/students/SA-998` with `firstName` length > 120 chars -> `PERMISSION_DENIED`.
12. **PII / Backup Access by Non-Admin**: Guard or Teacher reads `/backups/BK-1` or `/users/USR-TEA-01` -> `PERMISSION_DENIED`.
