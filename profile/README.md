# Product Deals Monitor

**Product Deals Monitor (PDM)** is an independent project focused on monitoring and organizing digital-product promotions. Its initial area of interest is Steam game offers, with a platform-neutral design intended to make future storefront integrations possible.

> **Public project status:** PDM-Core is currently in its preliminary, pre-release stage. The public repository contains the initial project overview, documentation baseline, and license. The reusable implementation and user-facing release materials will be published after review. Provider integrations are described as available only when their source permissions, privacy requirements, and technical reliability have been assessed.

## Public project

- **[PDM-Core](https://github.com/Product-Deals-Monitor/PDM-Core)** — The public home for PDM's reusable source distribution, project documentation, data schemas, examples, tests, and user guidance as they are released.

## Project goals

- Track digital-product promotions and organize offer information in a consistent format.
- Compare verified observations over time to identify meaningful changes.
- Keep the core processing model independent of any single storefront.
- Present source, region, currency, and observation-time information clearly so that results can be interpreted correctly.

These are project goals, not a claim that every provider or feature is currently implemented or available.

## Principles

- **Respect provider rules:** Technical accessibility alone does not establish permission. Each provider and capability requires its own source, terms, privacy, and rate-limit review.
- **Preserve data integrity:** Failed, stale, partial, or unverified observations must not be treated as valid empty results or replace a last-known-good baseline.
- **Protect personal information:** Public source code, examples, and issue reports should not contain credentials, account identifiers, personal wishlists, inventory snapshots, or other sensitive user data.
- **Respect access controls:** PDM does not seek to bypass platform privacy settings, authentication, anti-abuse controls, or rate limits.
- **Report status honestly:** Planned capabilities, synthetic examples, and pre-release work must not be represented as verified live-provider coverage.

## License

The public PDM-Core project is distributed under the **PolyForm Noncommercial License 1.0.0**. Use, modification, and redistribution are permitted only within the scope and conditions of that license. The license does not grant commercial-use rights.

See the complete [LICENSE](https://github.com/Product-Deals-Monitor/PDM-Core/blob/main/LICENSE) before using, modifying, or redistributing the project. This is a source-available noncommercial license, not an OSI-approved open-source license.

## Feedback and contributions

Questions, bug reports, and proposals relating to the public project can be submitted through the [PDM-Core issue tracker](https://github.com/Product-Deals-Monitor/PDM-Core/issues). Please do not include credentials, account identifiers, personal wishlist or inventory data, or unredacted provider responses in public discussions. Contributions and redistribution remain subject to the project license.

## Disclaimer

PDM is an independent project and is not affiliated with, endorsed by, or sponsored by Valve Corporation, Steam, SteamDB, or any other storefront or data provider. Product names and trademarks belong to their respective owners.
