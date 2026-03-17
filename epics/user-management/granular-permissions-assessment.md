# Granular Permissions — Implementation Assessment

## Current State (v1)

The existing system uses a simple enum-based role on the `users` table:

```
userRoleEnum = ['Administrator', 'Moderator', 'User', 'Guest']
```

- **API**: 3 middleware functions — `isAuthenticated`, `isAdmin`, `isOwnerOrAdmin`
- **UI**: `RoleBasedRoute` component checks `requiredRoles` array against `user.role`
- Role is embedded in the JWT — no DB lookup needed per request
- No data scoping — no concept of "can see only my hotels"

## Target State (v2)

Per the [User Management & Authorization System Design](./ELEVAT3%20-%20User%20Management%20%26%20Authorization%20System%20Design.pdf), the new system requires:

### New Role Hierarchy

| Level | System Role ID | Description | Data Scope |
|-------|---------------|-------------|------------|
| 1 | `ADMIN` | Administrator | Global — full platform config, billing, all users |
| 2 | `TEAM_LEAD` | Senior RM | Own hotels + all subordinates' hotels (Pod) |
| 3 | `TEAM_MEMBER` | Revenue Manager | View all internal hotels, edit only assigned hotels |
| 4 | `SO_USER` | Stand Alone User | Strictly isolated to their hotel(s) and comp set |

### Key Differences from v1

1. **Data-scoped permissions** — not just "can you access this page" but "which hotels' data can you see/edit"
2. **Internal vs. external user isolation** — `SO_USER` is a tenant that must never see data outside their subscription
3. **Read vs. write separation** — `TEAM_MEMBER` can *view* all internal hotels but only *edit* assigned ones
4. **Hierarchical ownership** — `TEAM_LEAD` manages a pod via `reports_to_user_id` on the users table
5. **Feature-level permissions** — different capabilities per role (create users, onboard hotels, run reports, etc.)

### Functional Permissions Matrix

| Feature / Action | Admin | Team Lead (Senior RM) | Team Member (RM) | SO User |
|---|---|---|---|---|
| **User Access** | | | | |
| Create/Edit Users | Yes | Cluster only | No | No |
| Assign Properties | Yes | To subordinates | No | No |
| Reset Passwords | Yes | Yes | No | No |
| **Property Configuration** | | | | |
| Onboard New Hotel | Yes | No | No | No |
| Edit Hotel Settings (PMS/Templates) | Yes | Own + subordinates | Assigned only | Assigned only |
| **Revenue Management** | | | | |
| Rate Shopping (View) | Global | Global (internal) | Global (internal) | Assigned only |
| Edit Data/Actuals | Global | Own + subordinates | Assigned only | Assigned only |
| Modify Distro List | Yes | Own + subordinates | Assigned only | Assigned only |
| **Reporting** | | | | |
| Run Reports | Global | Global | Global (internal) | Assigned hotels |

### Backend Logic Rules

1. **Tenant Isolation (SO_USER)**: Always filter by `assigned_rm_id === user.id` — strict ownership
2. **Internal Coverage (TEAM_MEMBER)**: Read all hotels where owner is not `SO_USER`; write only where `assigned_rm_id === user.id`
3. **Player-Coach (TEAM_LEAD)**: Write where `assigned_rm_id === user.id` OR `hotel.assigned_rm.reports_to === user.id`
4. **Distro List Automation**: When `assigned_rm_id` changes, auto-add new RM email + their manager's email + `RM@elv3.com`

## Implementation Effort

### Database Changes

- **Alter `users` table**: Replace role enum `['Administrator', 'Moderator', 'User', 'Guest']` with `['ADMIN', 'TEAM_LEAD', 'TEAM_MEMBER', 'SO_USER']`
- **Add `reports_to_user_id`** (FK -> users.id) to establish pod hierarchy
- **Add fields to `hotels`/properties table**: `template`, `backup_template`, `is_lighthouse_enabled`, `start_date`, `end_date`
- Migration needed for existing users to map old roles to new ones:
  - `Administrator` -> `ADMIN`
  - `Moderator` -> `TEAM_LEAD`
  - `User` -> `TEAM_MEMBER`
  - `Guest` -> `SO_USER`

### API Changes

| Area | Change | Complexity |
|------|--------|------------|
| Middleware | Replace `isAdmin`/`isOwnerOrAdmin` with `hasRole(roles)` and `canAccessProperty(action)` | Medium |
| Data queries | Add scoping filters on all hotel/property queries based on role + ownership | High — touches every data endpoint |
| JWT payload | Add `reportsTo` field; role values change | Low |
| User CRUD | Support `reports_to_user_id`, validate team lead can only manage their pod | Medium |
| Distro list | Auto-update logic when RM assignment changes | Low |

### UI Changes

| Area | Change | Complexity |
|------|--------|------------|
| `RoleBasedRoute` | Update to use new role IDs; add data-scope awareness | Low |
| `Sidebar` | Conditionally show items based on new roles | Low |
| `AuthContext` | Include `reportsTo`, new role values | Low |
| Property/hotel views | Filter displayed data by user's scope (global vs. assigned vs. pod) | Medium |
| User management page | Add `reports_to` dropdown, new role picker, property assignment per pod | Medium |
| Hotel settings | Enforce edit permissions based on ownership rules | Medium |
| SO_USER experience | Completely isolated view — no visibility into other tenants | Medium |

### Estimated Touchpoints

- ~1 DB migration (role enum + new columns)
- ~2-3 new/modified middleware functions
- ~10-15 API route handlers need scoping filters
- ~8-10 UI components need role/scope updates
- ~1 new admin UI for pod/hierarchy management

### Migration Risk

- **Low risk**: Role enum change is a straightforward mapping
- **Medium risk**: Adding data scoping to existing queries — need to audit every endpoint that returns hotel data to ensure SO_USER isolation is enforced
- **High priority**: SO_USER tenant isolation must be airtight from day one — data leakage between tenants is a compliance issue

### Recommended Approach

1. Start with the DB migration and new role enum
2. Build the `canAccessProperty(action)` middleware that encapsulates all scoping logic in one place
3. Apply it to all hotel/property endpoints
4. Update the UI role checks and add the pod management UI
5. Add SO_USER isolation as a separate, thoroughly tested pass

## Future: Dynamic Roles & Superadmin Console (v3+)

The v2 system hardcodes 4 roles with known permission sets. Eventually, Elevat3 will want the ability to **create custom roles and assign granular permissions dynamically** through a superadmin UI — no code changes required to add or modify a role.

### What This Requires

**Database — shift from enum to relational permissions model:**

- `roles` table — id, name, description, is_system_role (to protect built-in roles), created_at
- `permissions` table — id, resource (e.g., `hotels`, `users`, `reports`), action (e.g., `create`, `read`, `write`, `delete`), scope (e.g., `global`, `pod`, `assigned`, `own`)
- `role_permissions` join table — role_id, permission_id
- `users.role` changes from an enum column to a FK to `roles.id`
- Consider `user_permission_overrides` for per-user exceptions without creating one-off roles

**API:**

- Middleware becomes fully dynamic — load the user's permissions from DB (or cache/JWT) and check against the required permission for each endpoint
- CRUD endpoints for roles and permissions (admin-only)
- Permission seeding/migration script to populate initial permissions matching the v2 matrix

**Superadmin UI:**

- Role builder — create a role, name it, toggle permissions on/off via a matrix grid
- Permission matrix view — roles as columns, features/actions as rows, checkboxes to grant/revoke
- Scope selector per permission — global / pod / assigned / own
- Role assignment on user profile — dropdown or multi-select
- Audit trail — log who changed what permission and when
- Guard rails — prevent removing your own admin access, warn on dangerous permission changes

### Design Consideration: Build v2 With v3 in Mind

Even though v2 uses hardcoded roles, the middleware should be designed around **permission checks, not role checks**. Instead of:

```js
// Brittle — breaks when roles change
if (user.role === 'ADMIN' || user.role === 'TEAM_LEAD') { ... }
```

Prefer:

```js
// Future-proof — permission source can change from hardcoded to DB
if (userCan('users:create', { scope: 'pod' })) { ... }
```

In v2, `userCan()` resolves permissions from a static mapping of role -> permissions. In v3, it reads from the DB. The middleware and UI permission checks don't change — only the resolution layer does. This avoids a second large refactor when the superadmin console is built.
