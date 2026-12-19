# Symmetro

Protect text or recreate numbered passwords in one offline HTML file.

[Try Symmetro](https://colthreepv.github.io/symmetro/) ·
[Download an offline release](https://github.com/colthreepv/symmetro/releases)

## Use it offline

Download the HTML file attached to a release and open it in a modern browser.
The file contains everything the app needs; no server or internet connection is
required. Documentation links open external websites only when you follow them.

Choose a tab in the header. Select an info icon for details about a field or operation.

- **Encrypt:** protect text with a password, then save the encrypted result and keep the password separately
- **Decrypt:** recover your text with the same password. Existing Symmetro encrypted text remains supported
- **Derive:** enter a secret, number or label, and length to recreate a password. Numbers retain the original v1 results; words and emoji select label recipe v2 automatically. The same inputs and recipe always give the same result

In Decrypt, a small indicator checks whether the password matches while you type.
Choose **Show Clear Text** to display the recovered text.

## Reproducible passwords

Keep track of which number or label you use for each purpose. There are no service names,
accounts, saved profiles, or saved password lists. To reproduce a password later,
you need the exact same secret, number or label, and selected length.
Use a different number or label for each account. Changing the length alone
does not create an independent password.

The secret field accepts **one line of text**. Spaces, capitalization, and exact
characters matter. Multiline paste and drop are rejected rather than silently
changing your secret. Choose **16**, **24**, or **Max (43)** characters; Max is
selected initially. Shorter lengths use the first characters of the same
generated password. Keep the same length when recreating it. These presets
may not fit every service's password rules.

Use **Copy** to copy a result, or select it manually if your browser does not
allow clipboard access. Switching tools or operations and reloading clear the
fields. The app does not save your secrets or your number-to-purpose mapping.

## Keep your data safe

- Use a long, unpredictable, unique secret. Generating a long password does not make a weak secret safe
- Identical inputs produce identical numbered passwords for everyone. Someone who knows one generated password can try guesses of your secret offline; a correct guess reveals all passwords derived from that secret
- There is no account, password reset, or recovery service. You are responsible for remembering the original password or secret and any numbered-password mapping
- Processing happens in your browser, without telemetry or a backend. Use a device and browser you trust, and work offline when handling sensitive information
- Clearing fields cannot erase clipboard history or guarantee erasure from browser memory. Extensions and other software are outside the app's control

## Verify your download

Release files include GitHub build attestations, which identify the source
commit and workflow that produced the file. If you have the GitHub CLI, verify
your downloaded file with:

```sh
gh attestation verify index.html -R colthreepv/symmetro
```

Replace `index.html` with the actual downloaded filename. This checks the file's
provenance and integrity; it is not a security audit or a guarantee that the
software is safe. Verify downloads before using them for sensitive information.

## Development

For setup, builds, tests, and contribution details, see [DEV.md](DEV.md).

### Decrypt several messages

Choose **Add input** to keep multiple encrypted messages in the same workspace
(up to 20). Enter one shared password: each input shows whether it matches,
while empty inputs stay neutral. Mixed-password collections are supported.
Choose **Show Clear Text** to reveal only the messages that match. Input and
result accordions retain their matching numbers; only one in each list is open
at a time. Editing or removing an input hides the results until you reveal them
again. Nothing is uploaded or saved.

You can also drop ciphertext text files onto **Drop encrypted text files here**,
or select **Choose files**. Each accepted file fills the first empty input, or
creates a new one when none are empty, then collapses that input. Files stay
on your device. Use UTF-8, or UTF-16 with a byte-order mark; binary, malformed,
empty, and non-ciphertext files are rejected individually. Limits are 1 MiB per
file, 20 inputs, and 5 MiB of imported files in the workspace.

## Labels and compatibility

See [LABEL_RECIPE_V2.md](LABEL_RECIPE_V2.md) for frozen routing and exact Unicode rules. Labels are case-sensitive exact UTF-8, without normalization. Keep the same label, length and recipe to reproduce an output. No counter is required. Recipe versions identify calculations, not security levels.

Labels preserve the exact Unicode character sequence. Visually identical spellings or emoji variants may differ; Copy label preserves the entered text.
