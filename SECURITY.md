# Security

This policy applies to every Patine Initiative repository that has no `SECURITY.md` of its own.

## Reporting a vulnerability

Report it in private, through **Report a vulnerability** in the **Security** tab of the affected repository. Don't open a public issue or pull request for it. If the button is not there, open an issue that only asks for a private channel, with no details.

Include:

- the version or commit, and the platform;
- the input or the steps that trigger the problem;
- what an attacker gains from it.

The [clean-room rule](CONTRIBUTING.md#clean-room) holds here too: describe the behavior, and never paste or describe the original's code.

## What counts

- Memory corruption or undefined behavior reachable through the safe interface or, for a library, through correct use of its C interface.
- A crash or endless resource use caused by untrusted input.
- A difference from the original that weakens the security of whoever replaces it.

A vulnerability that also exists in the original should be reported to its maintainers too, in private.

## What to expect

There is no commitment to maintenance, so there is no guaranteed response time and no guaranteed fix. Only the latest version is considered. Every project is under 0BSD: anyone may fix it in a fork, without waiting.
