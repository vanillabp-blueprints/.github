# Security policy

## Reporting a vulnerability

Please do not report a security problem in a public issue, a pull request or a discussion.

Report it privately on GitHub instead, in the repository
[vanillabp-blueprints/blueprints](https://github.com/vanillabp-blueprints/blueprints). All
blueprint repositories are generated from it, so that is where a fix is made and where we watch
for reports. Open its tab **Security** and choose **Report a vulnerability**. Only the maintainers
see the report. Please name the blueprint repository where you found the problem.

A good report says which artifact and version you use, what an attacker can do, and how to see it
happen. A small example or the steps to reproduce help us most.

## What happens next

- We confirm that we got the report within five working days.
- We check it and tell you whether we see it as a vulnerability, and what we plan to do.
- We fix it in a private fork of the repository and release the fix.
- Then we publish a GitHub security advisory. It names you as the reporter, unless you ask us not
  to.

Please give us the time to release a fix before you talk about the problem in public.

## Supported versions

| Line                                         | Security fixes             |
| -------------------------------------------- | -------------------------- |
| VanillaBP 2.0, the newest minor line         | yes                        |
| VanillaBP Business Cockpit 1.0, newest minor | yes                        |
| VanillaBP 1.x and Business Cockpit 0.x       | only for critical findings |
| everything older                             | no                         |

The blueprints are examples. We fix them on `main`, there are no releases to patch.
