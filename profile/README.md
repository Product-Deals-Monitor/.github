# Product Deals Monitor

**Product Deals Monitor (PDM)** is an independent software project for monitoring and organizing digital-product promotions. The initial focus is Steam game offers, with a platform-neutral core intended to support additional storefronts as provider integrations are reviewed and developed.

> **Project status:** Early development. A working core and synthetic test workflows exist in the private development history, but real provider coverage is not yet generally available. Provider support is enabled only after source-specific compliance, privacy, and reliability review.

## Repositories

- **[PDM-Core](https://github.com/Product-Deals-Monitor/PDM-Core)** — Public source distribution, project documentation, schemas, and user guidance. It does not contain personal deployment data or production workflows.
- **[PDM-Development](https://github.com/Product-Deals-Monitor/PDM-Development)** — Private engineering workspace for implementation, experiments, tests, and development automation. Organization members only.
- **[PDM-Production](https://github.com/Product-Deals-Monitor/PDM-Production)** — Private personal deployment instance for deployment-specific automation, configuration, and runtime state. Organization members only.

## Project lifecycle

```text
Private development
       |
       v
Reviewed PDM-Core release
       |
       v
Private production instance
```

Development changes are not automatically production releases. A version is published to PDM-Core only after review; a production instance can then adopt a specific reviewed version.

## Engineering principles

- **Provider-specific approval:** A technically accessible endpoint is not automatically an authorized data source. Each provider and capability is reviewed separately.
- **Fail safely:** Failed, stale, partial, or unverified data must not be interpreted as an empty offer list or used to overwrite a last-known-good baseline.
- **Privacy by separation:** API credentials, account identifiers, personal wishlists, inventory snapshots, and runtime state belong in private deployment resources, never in public source or test fixtures.
- **No access-control bypass:** PDM does not rely on account-session theft, QR-login emulation, private-session replay, or bypassing platform privacy and anti-abuse controls.
- **Transparent status:** Synthetic tests and shadow runs are not presented as real offers or production coverage.

## License

PDM-Core is distributed under the **PolyForm Noncommercial License 1.0.0**. It permits qualifying noncommercial use, modification, and redistribution subject to the license terms. It does not grant commercial-use rights and is a source-available noncommercial license, not an OSI-approved open-source license. See the [LICENSE](https://github.com/Product-Deals-Monitor/PDM-Core/blob/main/LICENSE) file for the complete terms.

## Contributions and reports

Bug reports and focused improvement proposals for the public core can be opened in the [PDM-Core issue tracker](https://github.com/Product-Deals-Monitor/PDM-Core/issues). Do not include API keys, SteamID64 values, private inventory or wishlist data, raw provider responses, or other personal information in issues or pull requests. Review the repository license before submitting or redistributing code.

## Disclaimer

PDM is an independent project and is not affiliated with, endorsed by, or sponsored by Valve Corporation, Steam, SteamDB, or any other storefront or data provider. Product names and trademarks belong to their respective owners.
