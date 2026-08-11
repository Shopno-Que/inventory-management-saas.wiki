# Store Creation Module

**Overview**

The Store Creation module allows a user to create a new store.

There are two possible flows:

1. **Authenticated user** — already has a account on our platform.
2. **Unauthenticated user** — not signed in on our platform.

The important difference is what happens after submission.

### 1. Authenticated User

The user is already logged in.

```text
┌─────────────────────┐
│  User is logged in  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   Create Store UI   │
│                     │
│ • Store information │
│ • Location          │
│ • Currency          │
│ • Timezone          │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│    Submit Store     │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   Store Creation    │
└──────────┬──────────┘
           │
           ▼
┌────────────────────────────┐
│ Store Dashboard            │
│                            │
│ /stores/[store-slug]       │
└────────────────────────────┘
```
### 2. Unauthenticated User

The user does not have a Supabase account yet.

They provide:

```text
Store information
        +
Account information
```

Flow:

```text
┌────────────────────────┐
│ Unauthenticated User   │
└───────────┬────────────┘
            │
            ▼
┌────────────────────────┐
│     Create Store UI    │
│                        │
│ • Store information    │
│ • User Information     │
└───────────┬────────────┘
            │
            ▼
┌────────────────────────┐
│      Submit Store      │
└───────────┬────────────┘
            │
            ▼
┌─────────────────────────┐
│ Store Creation          │
│                         │
│ • Inactive store create │
│ • User account signup   │
└───────────┬─────────────┘
            │
            ▼
┌──────────────────────────┐
│ User Email confirmation  │
│                          │
└───────────┬──────────────┘
            │
            ▼
┌────────────────────────┐
│ User sees:             │
│                        │
│ "Check your email"     │
└───────────┬────────────┘
            │
            │ User clicks email
            ▼
┌────────────────────────┐
│ /user/auth/confirm     │
└───────────┬────────────┘
            │
            ▼
┌────────────────────────┐
│ Activate pending store │
│ and membership         │
└───────────┬────────────┘
            │
            ▼
┌────────────────────────────┐
│ Store Dashboard            │
│                            │
│ /stores/[store-slug]       │
└────────────────────────────┘
```
