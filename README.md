# cipool sandbox

Synthetic fixture for measuring GitHub Actions triggers. No customer data or service credentials. Run `node check.mjs` to validate all cases locally.

The main workflow validates PRs targeting main. Three independent baseline PRs and one combined lane PR exercise the same changes. Count workflow runs separately from billed minutes. These short jobs do not model real build costs.
