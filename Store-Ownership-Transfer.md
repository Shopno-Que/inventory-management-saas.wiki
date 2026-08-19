The ownership transfer uses a **two-step confirmation flow**:

```text
Current Owner
     ↓
Enter target email
     ↓
Transfer request created
     ↓
Target receives email
     ↓
Target signs in / registers
     ↓
Target accepts transfer
     ↓
Current Owner receives notification
     ↓
Current Owner confirms
     ↓
Store ownership transferred
```

* Ownership **does not change** until the current owner confirms.
* The target user must have a platform account.
* Transfer requests can later support **expiration, cancellation, and decline**.
* Initial notifications use **email + in-app notifications**. Push notifications will be added later.
