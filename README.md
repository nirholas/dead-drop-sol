# Dead Drop SOL

Dead Drop SOL (the `dead-drop-sol` repository) is a static browser tool that wraps the text you type, whole, in a SHA-256 hashed JSON record as a `claim`, next to three fixed verification labels, and measures that record against the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/dead-drop-sol/. Everything runs in your browser: no server, no account, no analytics, no key custody.

Despite the name, it does not encrypt anything and does not hide your text. The code has no cipher, key, recipient or ciphertext handling: your full text appears in plain form in the `claim` field of the JSON you copy or download, and it is the input of the hash. Do not paste a secret into it expecting protection.

## What it does

1. You edit a text box. Any text. The default is:

   ```
   Claim: I made this first.
   Canonical URL: https://example.com/artifact
   Context: permanent proof with a content digest.
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`proof`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and your whole trimmed text as `claim` (so it appears in the JSON in plain form), plus `verification`, a fixed list of three labels (`contentHash`, `ownerSignature`, `blockTime`) that is the same for every input. Nothing is verified or looked up.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `dead-drop-sol-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not encrypt or hide a message, handle recipient keys or hints, verify a signature or block time, sign, or send a transaction. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/dead-drop-sol
cd dead-drop-sol
npm test          # checks concept.json and app.js
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Dead Drop SOL?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that stores your text in a hashed JSON object with fixed verification labels and shows how it sizes against Solana transaction v1.

### Does it encrypt the message?

No. There is no encryption code in the repository. The text goes into the JSON `claim` field exactly as typed (trimmed), so anyone who sees the output sees the plaintext. The SHA-256 `contentHash` is a fingerprint, not a way to conceal the text.

### Does it produce recipient hints?

No. There is no recipient field, address handling or key derivation. The `verification` array is the fixed list `contentHash`, `ownerSignature`, `blockTime`, which is the same for every input and is only a set of labels.

### What is it good for, then?

Fingerprinting a piece of text: you can publish the `contentHash` and later show the matching text, and you can check how large the whole record is against Solana's 4,096-byte transaction v1 limit. Encrypting the text first, with a tool you trust, is a separate step.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

Free text. The whole trimmed text is stored as `claim`; nothing is parsed.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/dead-drop-sol&type=Date)](https://www.star-history.com/#nirholas/dead-drop-sol&Date)

<!-- three.ws:growth -->
## Support the project

If dead-drop-sol saves you time, **[star it on GitHub](https://github.com/nirholas/dead-drop-sol)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=dead-drop-sol%3A%20Hash%20a%20text%20claim%20into%20a%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fdead-drop-sol) · [Share on Bluesky](https://bsky.app/intent/compose?text=dead-drop-sol%3A%20Hash%20a%20text%20claim%20into%20a%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fdead-drop-sol) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fdead-drop-sol) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fdead-drop-sol&t=dead-drop-sol%3A%20Hash%20a%20text%20claim%20into%20a%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fdead-drop-sol&title=dead-drop-sol%3A%20Hash%20a%20text%20claim%20into%20a%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/dead-drop-sol` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/dead-drop-sol/issues) or [start a discussion](https://github.com/nirholas/dead-drop-sol/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/dead-drop-sol)](https://github.com/nirholas/dead-drop-sol/graphs/contributors)

<!-- /three.ws:growth -->
