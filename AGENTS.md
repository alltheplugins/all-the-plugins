# ATP public release gate

A plugin launch/update is not complete until the website's discoverability and update contract have passed validation. This supplements, never replaces, ATP functional QA, signing/notarization, approved release copy and platform download verification.

- Keep the public Downloads table limited to released products. Pre-release document files outside that table must not be added to the public website or sitemap. For new releases, use the stable product slug consistently.
- Coordinate the matching website candidate in [alltheplugins.com](https://github.com/alltheplugins/alltheplugins.com). Add approved title/description metadata, full public docs and screenshot, platform package bindings, snapshot entry, static canonical page, and sitemap. Preserve existing update feed and old hash links; add a new feed only when the plugin actually implements the update protocol.
- Before publishing, run the website's required SEO gate against this exact candidate README, using the website instructions: [ATP website release instructions](https://github.com/alltheplugins/alltheplugins.com/blob/main/AGENTS.md). Prepare/test both candidate branches together; after release index publication merge the matching tested website candidate, verify live deployment and Search Console submission.
- Record both exact candidate commits, gate PASS evidence, and live link/update-feed checks in the release handoff. Any failure blocks the release announcement and closure. Do not claim successful indexing until Search Console verifies it.

No plugin binary QA, release-note approval, or distribution security requirement is waived.
