# prettier-plugin-icu

Make your ICU messages readable. A [Prettier](https://prettier.io) 3 plugin
that formats the [ICU message syntax](https://formatjs.github.io/docs/core-concepts/icu-syntax)
inside your React Intl / FormatJS messages, so that plurals and selects are
laid out one branch per line and neatly aligned.

## Why does this exist?

ICU messages are powerful, but they usually live on a single line inside a
string. Once a message has a `plural` or `select`, especially a nested one,
it quickly becomes a wall of braces that is hard to read, hard to review in a
diff and easy to break.

Prettier formats the code around your messages, but treats the messages
themselves as opaque strings. This plugin fills that gap: it parses each
message with FormatJS's own parser and lays it out consistently, so everyone
on your team writes and reviews messages the same way.

It is safe to drop in:

- Only ICU messages are touched; the rest of your file is formatted by
  Prettier as usual.
- Messages that fail to parse are left exactly as they are.
- Messages are only reformatted, never changed in meaning.

## Before and after

### Before

<!-- prettier-ignore -->
```tsx
export function Inbox({ intl, count, gender }) {
  const title = intl.formatMessage({
    defaultMessage: "{gender, select, female {She has} male {He has} other {They have}} {count, plural, =0 {no new messages} one {# new message} other {# new messages}}",
  });
  return <FormattedMessage defaultMessage="{count, plural, one {# item} other {# items}} in your cart" />;
}
```

### After

<!-- prettier-ignore -->
```tsx
export function Inbox({ intl, count, gender }) {
  const title = intl.formatMessage({
    defaultMessage: `{gender, select,
      female {She has}
      male   {He has}
      other  {They have}
    } {count, plural,
      =0    {no new messages}
      one   {# new message}
      other {# new messages}
    }`,
  });
  return (
    <FormattedMessage
      defaultMessage="{count, plural,
    one   {# item}
    other {# items}
  } in your cart"
    />
  );
}
```

Each branch gets its own line, and the branch bodies line up so you can scan
them at a glance.

## Installation

```sh
npm install --save-dev prettier prettier-plugin-icu
```

Requires Prettier 3.

## Usage

Add the plugin to your Prettier configuration, for example in
`.prettierrc.json`:

```json
{
  "plugins": ["prettier-plugin-icu"]
}
```

Or in `prettier.config.js`:

```js
export default {
  plugins: ["prettier-plugin-icu"],
};
```

Then run Prettier as you normally would:

```sh
npx prettier --write .
```

The plugin wraps Prettier's built-in Babel and TypeScript parsers, so `.js`,
`.jsx`, `.ts` and `.tsx` files work with no extra configuration. Your
`tabWidth` and `useTabs` settings are respected.

### Using the API

```js
import prettier from "prettier";
import icu from "prettier-plugin-icu";

const output = await prettier.format(source, {
  filepath: "messages.tsx",
  plugins: [icu],
});
```

## What gets formatted

| Where                                 | Example                                                    |
| ------------------------------------- | ---------------------------------------------------------- |
| `<FormattedMessage>` props            | `<FormattedMessage defaultMessage="…" />` or `message="…"` |
| `intl.formatMessage()` descriptors    | `intl.formatMessage({ defaultMessage: "…" })`              |
| `intl.formattedMessage()` descriptors | `intl.formattedMessage({ defaultMessage: "…" })`           |
| Other message descriptors             | `{ id: "inbox.title", defaultMessage: "…" }`               |

In JSX attributes the original quote style is kept. In JavaScript, multi-line
messages become template literals.

## Contributing

```sh
npm install
npm test      # run the test suite
npm run lint  # Prettier, spelling and Markdown checks
npm run build
```

Run `git commit` without a message to write a Conventional Commit
interactively. To provide a message directly, use
`git commit -m "type: description"`.

### Releasing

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

MIT
