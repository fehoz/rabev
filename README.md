# rabev

`pwhash.mjs` hashes and verifies passwords in JavaScript with scrypt from `node:crypto`. No packages to install, Node 20 or newer.

## In your code

```js
import { hashPassword, verifyPassword, needsRehash } from "./pwhash.mjs";

const stored = await hashPassword(password);      // at sign-up
if (await verifyPassword(attempt, stored)) {      // at login
  if (needsRehash(stored)) {
    // hash `attempt` again and save the new string
  }
}
```

`stored` is one self-describing string to put in a database column:

```
$scrypt$ln=17,r=8,p=1$<salt>$<key>
```

It records the cost settings, so you can raise them later and old hashes still verify. `needsRehash` returns true for a hash weaker than the current settings.

The exports are `hashPassword(password, params)`, `verifyPassword(password, stored)`, `needsRehash(stored, params)`, `parseHash(stored)` and `DEFAULTS`.

## Cost

Defaults are `ln=17` (N = 2^17), `r=8`, `p=1`, which uses about 128 MiB of memory per call. A server handling many logins at once should budget for that. Accepted ranges are ln 10 to 20, r 1 to 32, p 1 to 16.

## Raising the cost later

Hashing takes deliberately long, so time it on the machine that will run it before choosing. To strengthen existing accounts, pass the new settings to both calls, for example `needsRehash(stored, { ln: 18 })` and then `hashPassword(attempt, { ln: 18 })`. This can only happen at login, the one moment you have the plain password.

## From the shell

The password is read from standard input, never from an argument:

```
$ echo 'correct horse' | node pwhash.mjs hash
$scrypt$ln=17,r=8,p=1$Iv0zNHnEXl7lAYYsnZwD1Q$VpIZgLONcuCrd+xg0hMSslbp9rbmEKp927vOhJ/FZNU
```

`node pwhash.mjs verify '<that string>'` then prints `match` or `no match`. Keep the single quotes, or the shell will eat the `$` signs. Exit status is 0 for a match, 1 for no match and 2 for errors, including a malformed hash. `hash --ln=14` lowers the cost, mainly for tests.

The `echo` form leaves the password in your shell history. For real ones, run the command alone and type it, noting that it is shown on screen, then press Ctrl-D.

## Behaviour to know about

- Each hash gets a fresh 16-byte random salt and a 32-byte key.
- Passwords are Unicode-normalized (NFKC), so visually identical input from different keyboards matches.
- Empty passwords and ones over 1024 bytes are rejected with an exception, including during verification.
- One trailing newline is stripped from command-line input.
- Comparison is constant time.

The cost settings read from a stored string are range-checked before any work is done, and `verify` on the command line parses the hash before it reads the password.

## Left to you

Rate limiting, lockouts, password strength rules and pepper are not included. The hash strings follow a common layout but are only tested with this file. Treat stored hashes as trusted data: a tampered one asking for maximum settings would make verification very expensive in memory and time.
