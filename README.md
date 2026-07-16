# node101 Validator Metadata

Public validator metadata served to staking UIs and explorers. Networks store only the metadata **URI** on-chain; the content in this repository is fetched dynamically, so edits here go live without any on-chain transaction.

## Networks

| Network | Metadata | URI registered on-chain |
| --- | --- | --- |
| [Espresso](https://espresso.network) Mainnet | [`espresso/metadata.json`](espresso/metadata.json) | `https://raw.githubusercontent.com/node101-io/validator-metadata/main/espresso/metadata.json` |

## Editing

- Keep the `pub_key` field unchanged — it must match the validator's registered consensus key (impersonation protection).
- Validate JSON before committing: `python3 -m json.tool <file>`
- For Espresso, the schema is documented in the [staking-cli README](https://github.com/EspressoSystems/espresso-network/blob/main/staking-cli/README.md#metadata-json-schema-for-custom-hosting). Only `pub_key` is required; `name`, `description`, `company_name`, `company_website` and `icon` are optional.
- Changing the **location** of a file (not its content) requires an on-chain `update-metadata-uri` transaction — avoid moving or renaming registered files.

## About node101

We provide infrastructure services, host non-profit developer-focused events, and offer user-friendly products for you to make the most of distributed value.

- Website: https://node101.io
- GitHub: https://github.com/node101-io
