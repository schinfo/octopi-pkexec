## OCTOPI-HELPER

This is a simple helper to execute octopi transactions. Octopi, Octopi-Notifier and
Octopi-CacheCleaner run it thru polkit's `pkexec`:

```
pkexec /usr/lib/octopi/octphelper -ts
```

The polkit policy `org.octopi.helper.policy` (installed to `/usr/share/polkit-1/actions`)
gives this call its own authentication message and keeps the authorization for a few
minutes (`auth_admin_keep`).

### Passwordless mode (replacement for sudo NOPASSWD)

To run Octopi transactions without a password for members of the `wheel` group, create
`/etc/polkit-1/rules.d/49-octopi.rules`:

```javascript
polkit.addRule(function(action, subject) {
    if (action.id == "org.octopi.helper" &&
        subject.local && subject.active &&
        subject.isInGroup("wheel")) {
        return polkit.Result.YES;
    }
});
```
