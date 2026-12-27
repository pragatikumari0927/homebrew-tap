# Depdeck v1.2.0 formula review

**Staging is locked.** The [guard](scripts/publisher_guard.py) rejects an
unset reviewer before requesting the environment. The [policy tests](scripts/test_publisher_guard.py)
assert that lock. A push or pull request never runs the proposal job.

## Access check

As the repository owner, run [Verify tap access](.github/workflows/publisher-access.yml)
on main. It uses a fresh GitHub Actions token with contents write access for
this tap alone. It verifies repository identity and negotiates a dry-run Git
push without sending any refs. A pass does not establish that a branch write
will satisfy server-side rules. Neither repository stores a shared token.

## Before enabling proposals

1. Wait for the owner to designate an independent reviewer with access to
   both repositories. Check the reviewer's numeric GitHub user ID. Configure
   the `depdeck-tap` environment with only that reviewer, prevent self-review,
   disable administrator bypass and allow only the exact `main` branch. Check
   main branch protection separately.
2. Pin the ID in the guard in a reviewed change. Update the lock test to check
   that exact ID as well as rejection of zero. Verify the environment rules,
   access check and [Depdeck release controls](https://github.com/pragatikumari0927/depdeck/blob/main/docs/RELEASING.md).
3. Wait for the stable public release. Resolve the upstream tag to the
   reviewed Depdeck commit. Independently verify the source and calculate the
   SHA-256 of the [tag archive](https://github.com/pragatikumari0927/depdeck/archive/refs/tags/v1.2.0.tar.gz).
4. The owner may then start a fresh [proposal run](.github/workflows/stage-formula.yml)
   on main with the full upstream commit and archive digest. The reviewer
   must verify the inputs and approve this run. Reruns are refused.

The generator checks the download digest and runs without write access. A
separate job treats the formula as data and can propose it on a new branch
named `propose-depdeck-1.2.0`. It never updates main or merges a PR. Open
a PR from the link in the job summary. Review the single formula diff, URL,
version and SHA-256. Install and test from a disposable tap before approving
any merge. Direct maintainer privileges remain separate from this workflow.
