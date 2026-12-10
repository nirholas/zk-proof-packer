# ZK Proof Packer

ZK Proof Packer (the `zk-proof-packer` repository) is a static browser tool that turns `key=value` lines (proof size, public input size, signature count, account count and similar notes about a zero-knowledge proof payload) into a SHA-256 hashed JSON envelope with a `schemeStudy` object, and sizes the envelope against the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/zk-proof-packer/. Everything runs in your browser: no server, no account, no analytics, no key custody.

It does not pack or size a proof. There is no proof parsing, serialization, compression or verification, no support for any proof system such as Groth16, and the numbers you type (such as `proofBytes=2048` or `publicInputsBytes=320`) are copied as strings and never added up: the byte meter measures the JSON text itself, not a modelled proof-plus-inputs payload. The envelope carries the fixed warning `Sizing model; no proof verification is performed.`

## What it does

1. You edit a text box. One `key: value` (or `key=value`) per line. The default is:

   ```
   proofBytes=2048
   publicInputsBytes=320
   signatures=4
   accounts=12
   instructionBytes=180
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`crypto`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and your lines as a `schemeStudy` object (every value is a string: nothing is validated or summed), and `warning: "Sizing model; no proof verification is performed."`, a fixed string.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `zk-proof-packer-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not parse, pack, compress, generate or verify a zero-knowledge proof, support any proof system, add up the sizes you enter, or build, simulate or send a transaction. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/zk-proof-packer
cd zk-proof-packer
npm test          # checks concept.json and app.js and the key=value parser
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is ZK Proof Packer?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that copies `key=value` notes about a proof payload into a hashed JSON envelope and shows how the envelope's own size compares with Solana transaction v1.

### Does it pack or size a ZK proof?

No. It never reads a proof. The tagline's idea, sizing proof bytes, public inputs and instructions, is limited to letting you type those numbers as text: `proofBytes=2048` is a string in the output, not a measurement. The tool cannot say whether a real proof plus its inputs fits in a v1 transaction.

### Does the meter count the proofBytes, publicInputsBytes and instructionBytes I enter?

No. The meter measures the byte length of the generated JSON plus a fixed 320-byte allowance. Changing `proofBytes` from 2048 to 200000 changes the JSON by a few characters, not by that many bytes.

### Which proof systems does it support?

None. The code has no knowledge of Groth16, PLONK, STARKs or any other system, no verifier and no curve operations. The only cryptographic operation is a SHA-256 digest of your input text through Web Crypto, used as the `contentHash`.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

One field per line. Each line is split at its first `:` or `=`, so values can contain further colons or equals signs (a URL such as `endpoint: https://host:8443/x` stays whole). Lines with no separator are left out of the `None` object (they still count toward the content hash), and a repeated key keeps its last value.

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

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/zk-proof-packer&type=Date)](https://www.star-history.com/#nirholas/zk-proof-packer&Date)

<!-- three.ws:growth -->
## Support the project

If zk-proof-packer saves you time, **[star it on GitHub](https://github.com/nirholas/zk-proof-packer)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=zk-proof-packer%3A%20Record%20proof%20payload%20notes%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fzk-proof-packer) · [Share on Bluesky](https://bsky.app/intent/compose?text=zk-proof-packer%3A%20Record%20proof%20payload%20notes%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fzk-proof-packer) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fzk-proof-packer) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fzk-proof-packer&t=zk-proof-packer%3A%20Record%20proof%20payload%20notes%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fzk-proof-packer&title=zk-proof-packer%3A%20Record%20proof%20payload%20notes%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/zk-proof-packer` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/zk-proof-packer/issues) or [start a discussion](https://github.com/nirholas/zk-proof-packer/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/zk-proof-packer)](https://github.com/nirholas/zk-proof-packer/graphs/contributors)

<!-- /three.ws:growth -->
