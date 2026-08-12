We have 3 types of loader so far.

1. **Button loading** while any server action trigger.
2. **Skeleton loading** while a page loading, but the action server rendering talking time. during this time nextjs showing this skeleton as a client component.
3. **Full page loading** it appearing while any client component calling `router.<funcName()>`. that time for a while a blank page loaded, during time we configured a full page loading client component and that is using globally. for example `router.push("/profile)`. 