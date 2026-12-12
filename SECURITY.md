# Security policy

This policy covers novo-lang: the toolchain (the compiler, the package
manager, the installer, the standard library and the runtimes), the
packages published by the project on `registry.novo-lang.org`, and the
services at `novo-lang.org` (the site, the release channels and the
registry).

## Reporting a vulnerability

Report a vulnerability in private.  There are two ways, and the choice
is yours.

**GitHub's private vulnerability reporting** is the first choice,
because the report and the discussion then stay in one place:

- **A package** (`novolang/<name>`): open the package's repository,
  choose **Security**, then **Report a vulnerability**.
- **The toolchain or a service**: use the same form on
  [`novolang/security`](https://github.com/novolang/security).  The
  toolchain's own repository is not public yet, so reports about it are
  collected there.

**Mail** to `security@novo-lang.org`, when you have no GitHub account
or prefer mail.  Plain text is enough; say in the first line which
package or part of the toolchain the report is about.

Do not report a vulnerability in a public issue or in the public bug
tracker at `novo-lang.org`: both can be read by anyone at once.

A report is most useful when it has:

- the version (`novo --version`, or the package and its version) and
  the platform;
- what an attacker has to control: a file, a network peer, a registry,
  a dependency, a device in radio range;
- the smallest input or program that shows the problem, and what
  happens;
- what you think the consequence is.

A report in which something is missing is still welcome.

## What happens next

| Step | When |
|---|---|
| We confirm that the report has arrived | Within three working days |
| We say whether we can reproduce it, and how severe we judge it | As soon as we know; we tell you if it takes longer than two weeks |
| A fix is released | As soon as the fix is verified, in the next patch release; patch releases are frequent.  A fix that needs a breaking change ships in a patch as a named security exception, with its migration line in the release notes |
| A public notice is published | With the release that carries the fix: in its release notes and as an entry in the public tracker at `novo-lang.org` |

We keep the details private until the fix is released, and we ask the
same of you.  If you plan to publish, tell us the date and we will plan
the release with you.

The notice names the reporter unless you ask us not to.

## Supported versions

novo-lang is before 1.0.  Fixes go into the newest release only.  The
way to receive a fix is `novo upgrade`, and for a package the newest
version of its current minor line where we can provide one.

A program built with an earlier toolchain keeps the runtime it was
built with.  When a fix is in the runtime or the compiler, the release
note says that programs have to be rebuilt.

## Out of scope

- A program that stops when it runs out of memory.  Decoders in the
  standard library and in the project's packages have limits so that
  untrusted input does not get that far; input that passes the default
  limits and still exhausts memory is in scope.
- Findings that need an attacker who already controls the user's
  account or machine.
- Packages on the registry that are not published by the project:
  report those to their publisher.  Tell us as well if a package looks
  malicious.
