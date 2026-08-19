<img width="1111" height="899" alt="Untitled" src="https://github.com/user-attachments/assets/0f63393a-6f33-48d2-9cc1-076343a45bfa" />

### 1: Registration → Profile page

We should test:

1. New user registers.
2. Confirmation email arrives.
3. User clicks the email.
4. Email is verified.
5. User gets authenticated.
6. User lands at the profile page.

### 2: Store creation → Store activation → Store access

1. Store creation page.
2. For unauthenticated users, they will see 4 account creation steps.
3. Store information fill-up.
4. Store slug availability check.
5. Store submit + account submit for unauthenticated users.
6. Store remains inactive for unauthenticated users.
7. Unauthenticated user's account activation email is sent to verify the account, like the normal account creation steps.
8. Authenticated user activates the store and is redirected to the store dashboard.
9. Unauthenticated user verifies their account.
10. Newly verified user sees the store they created or is redirected to that store.

### 3: Account information update

1. **Name change**

   * User updates their name.
   * Name change is submitted.
   * Server action updates the name.
   * Updated name is reflected in the profile.

2. **Email change**

   * User enters the new email address.
   * Confirmation email is sent to the existing and new email addresses.
   * User verifies the existing email through the confirmation link.
   * User verifies the new email through the confirmation link.
   * Email address is updated after both email addresses are verified.

3. **Password change**

   * User enters a new password.
   * User re-enters the new password.
   * Passwords are validated.
   * Password is updated successfully.

### 4: Account deletion

1. User chooses to delete the account.
2. User confirms the account deletion by typing `DELETE`.
3. System checks whether the user is a SaaS admin.
4. If the user is the only SaaS admin, account deletion is blocked until another SaaS admin exists.
5. If the user is not the only SaaS admin, account deletion continues.
6. User's Supabase Auth account is deleted.
7. Related application data is automatically deleted through `ON DELETE CASCADE`, including:

   * User's store memberships.
   * Stores owned by the user.
   * Store members belonging to those stores.
   * Store roles and role permissions belonging to those stores.
   * Store member roles and member permissions.
   * Store invitations belonging to those stores.
   * SaaS membership and SaaS role assignments.
8. Invitation records where the user was the inviter are kept, but `invitedBy` is set to `NULL` through `ON DELETE SET NULL`.
9. **If the user is a SaaS owner/admin, the user account will not be deleted if they are the only SaaS admin.**
10. After successful deletion, the user is redirected to the login page.
