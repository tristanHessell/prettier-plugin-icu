# Contributing

## Development

```sh
npm install
npm test      # run the test suite
npm run lint  # Prettier, spelling and Markdown checks
npm run build
```

Run `git commit` without a message to write a Conventional Commit
interactively. To provide a message directly, use
`git commit -m "type: description"`.

## Releasing

Run `npm version <version> --no-git-tag-version` to update `package.json` and
`package-lock.json`, then merge that change. Publish a GitHub Release from that
commit with a matching `v<version>` tag (for example, `v1.2.3`). The Publish
workflow checks the package and publishes that version to npm.

Before the first release, configure npm trusted publishing for this repository:

1. Make sure the `prettier-plugin-icu` package name is available and set up your
   npm account.
2. In the package's npm settings, add a GitHub Actions trusted publisher for
   this repository and the `publish.yml` workflow. Allow direct publishing with
   `npm publish`.
3. Publish a GitHub Release with a tag matching the version in `package.json`.

The workflow uses npm's OIDC trusted publishing and provenance; no npm token
needs to be stored in GitHub.

## License

This project is [MIT licensed](LICENSE). By contributing, you agree that your
contributions will be licensed under the same terms.
