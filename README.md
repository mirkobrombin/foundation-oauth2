# oauth2

Gets tokens from services such as Google, GitHub or a server of your own, so that a program can do something for a
person there, or log people in.

- `Begin` begins a login and returns the address of the page to send the person to. `End` takes the address that the
  person comes back to and gets the token. The state and PKCE are always used, and what does not fit is refused.
- `BeginDevice` and `EndDevice` do the same for programs without a browser, such as those on a television or in a
  terminal: the person types a short code on another device.
- `Own` gets a token for the program itself, and `Grant` gets one in any other way that a server knows.
- `Refresh` gets a new token for an old one. `Keep` and `KeepOwn` do so in time, once for all tasks that need it.
- `Revoke` gives a token back, and `Introspect` asks whether one is good.
- `Google`, `GitHub`, `GitLab` and `Microsoft` know the addresses, and `NewServer` takes those of any other server.

A token shows what a program may do, not who somebody is. Do not take the `id_token` in an answer for granted before its
signature was checked.

The old ways that give a password to the program, or a token in the address of a page, are left out on purpose. A
program shows who it is with its secret only, not with a key or a certificate.

## Use

```
dependency oauth2 ^0.1.0 registry foundation
```

```foundation
import oauth2

// Shows a code in the terminal and waits until the person has agreed.
task login() Result<oauth2.Token, oauth2.Error> {
    const server = oauth2.GitHub()
    const config = oauth2.NewConfig(server, "the id of the program", "", "")
    const client = oauth2.Open(config)
    const beginning = client.Handle.BeginDevice("read:user")
    const begun = $beginning.wait()
    const device = begun else reason {
        return .Err(reason)
    }
    print("Open " + device.Address + " and type " + device.Code)
    const waiting = client.Handle.EndDevice($device)
    const token = $waiting.wait()
    token
}
```

Programs with a page do it in two steps, with the `Login` kept in the session of the person in between:

```
const login = client.Handle.Begin("openid email")
// Send the person to login.Address. When they are back:
const ending = client.Handle.End(login, address)
```

The tests talk to a server that follows a script. All of it was also tried with the server of zitadel/oidc, but not with
the services that are named above.

## License

MIT OR Apache-2.0.
