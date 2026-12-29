# Hey, I'm scadra 👋

Senior software developer & AI at **Passbolt** 🔐, senior ML engineer at **[Switch-case](https://switch-case.io/)** 🧠.
I build security tools, and the bridges that let AI agents use them safely.

### 🛠️ Built from scratch
- **[CodeClarity MCP](https://github.com/CodeClarityCE/service-mcp)**: ask your AI assistant about your
  vulnerabilities, licenses and SBOM. Read-only.
- **[passbolt-mcp](https://github.com/scadra/passbolt-mcp)**: lets AI agents work with Passbolt, through an account of their own.
- **[passbolt-tauri](https://github.com/scadra/passbolt-tauri)**: a Passbolt desktop app for macOS, Windows and Linux, with Tauri v2 and a Rust core.
- **[passbolt-rust-sdk](https://github.com/scadra/passbolt-rust-sdk)**: one Rust core, bindings for several languages.

### 🔐 In production
1,200+ commits on Passbolt's [browser extension](https://github.com/passbolt/passbolt_browser_extension)
and [styleguide](https://github.com/passbolt/passbolt_styleguide).

### 🌍 Open source contributions
Pull requests I've opened, by project ([see them all, live](https://github.com/search?q=author%3Ascadra+type%3Apr&type=pullrequests)):

**Supabase**
- storage: [`partNumber` in the S3 API](https://github.com/supabase/storage/pull/1916)
- supabase-js: [match non-null rows with `isDistinct(column, null)`](https://github.com/supabase/supabase-js/pull/3132)
- supabase-js: [send an `ArrayBuffer` as bytes over the REST fallback](https://github.com/supabase/supabase-js/pull/3130)
- supabase-js: [send no leave for a channel that never subscribed](https://github.com/supabase/supabase-js/pull/3128)
- supabase-js: [reject ids that purge the whole project](https://github.com/supabase/supabase-js/pull/3136)
- supabase-kt: [send the chunks of a resumable upload one at a time](https://github.com/supabase/supabase-kt/pull/1550)
- supabase-kt: [reject null in the property filters](https://github.com/supabase/supabase-kt/pull/1548)
- supabase-kt: [reject an empty bucket id in `purgeBucketCache`](https://github.com/supabase/supabase-kt/pull/1546)
- rust-supabase-client (community): [Realtime protocol 2.0.0](https://github.com/Brainwires/rust-supabase-client/pull/42),
  [confirm Postgres changes subscriptions](https://github.com/Brainwires/rust-supabase-client/pull/39)

**Mozilla UniFFI**
- [Free the results of foreign async methods whose future was dropped](https://github.com/mozilla/uniffi-rs/pull/3180)
- [Allow an argument named like its function](https://github.com/mozilla/uniffi-rs/pull/3188)

**PowerSync**
- [Fix large integers being cut on the web](https://github.com/powersync-ja/powersync-kotlin/pull/420)
- [Fix transactions staying open when cancelled on the web](https://github.com/powersync-ja/powersync-kotlin/pull/421)

**OpenInference**
- [Map nested reasoning and cache write token counts](https://github.com/Arize-ai/openinference/pull/4946)
- [Set `ERROR` on Claude Agent SDK runs that end with `is_error`](https://github.com/Arize-ai/openinference/pull/4944)
- [End the OpenAI span when `create()` has no parsed result](https://github.com/Arize-ai/openinference/pull/4942)

**And also**
- Temporal: [bound the TLS handshake with `connect_timeout`](https://github.com/temporalio/sdk-rust/pull/1948)
- Zed: [don't give agents the parent directories of single files](https://github.com/zed-industries/zed/pull/68581)
- Rerun: [read the last pixel of non-U8 images](https://github.com/rerun-io/rerun/pull/13102)
- CodeClarity: [everything I've done there](https://github.com/search?q=author%3Ascadra+org%3ACodeClarityCE+type%3Apr&type=pullrequests)

I code with AI. I also read the diff.
