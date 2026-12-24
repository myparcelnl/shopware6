# Contributing

## Rules

- **Every pull request has a GitHub issue.** Search the existing issues first. When no
  issue exists, open one, and then link it in the pull request with `Fixes #123`. The issue
  is where we agree on the problem before somebody reviews a solution.
- **Create your branch from `main`.** The version for Shopware 6.4 gets security fixes
  only. For such a fix, create the branch from `trunk/for-shopware-6-4`, and open the pull
  request against that branch.
- **Keep your pull request small and about one subject.** That makes it easier to review.
- **The title of the pull request is a [conventional commit]**, such as
  `fix: charge the mailbox price for a mailbox package`. We squash a pull request into one
  commit.
- **Report a security vulnerability in private.** Send an email to security@myparcel.nl, and do
  not open a public issue.
- **Please write in English**, so that everyone can understand it. An issue in Dutch is fine
  too.

## Set up the project

The plugin runs inside a Shopware shop. Install the plugin in a Shopware shop that meets
the requirements in `composer.json`, and use the directory name `MyPaShopware` for the
plugin. The `makefile` reads the Shopware shop from the environment variable
`PROJECT_ROOT`: set it to the root directory of the shop.

You need PHP and Composer, and Node.js and pnpm in the versions that `devEngines` in
`package.json` names.

Install the dependencies:

```shell
make install
```

Build the administration and the storefront JavaScript, and install and activate the
plugin in the shop:

```shell
make install-plugin
```

Run `make build` after a change to the JavaScript. Run `make help` to list the targets.

## Run the tests

This repository has no automated tests. Test your change by hand in a Shopware shop that
runs the plugin. Enter a MyParcel API key in the plugin configuration, and use the button
"API Connection test" there to check the connection.

## Using Claude

`.claude/settings.json` turns on the Claude Code plugin `external-integrations-basekit` for
MyParcel developers. Only they can read the repository that holds it. For everyone else,
Claude Code cannot load the plugin and works without it.

[conventional commit]: https://www.conventionalcommits.org/en/v1.0.0/#summary
