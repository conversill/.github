<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/logo.svg" />
  <img alt="conversill" src="./assets/logo.svg" height="44" />
</picture>

**Make room for conversation.**  
Privacy-first comments for the independent web — calm, lightweight, verifiable, and free of vendor lock-in.

[Website](https://conversill.com) · [Pricing](https://conversill.com/pricing) · [Free Tools](https://conversill.com/tools) · [Docs](https://conversill.com/docs) · [Privacy & Subprocessors](https://conversill.com/privacy) · [Blog](https://conversill.com/blog)

---

### What we built

Conversill replaces ad-bloated widgets, GitHub-only login walls, and metered SaaS pricing anxiety with a single async `<script>` built for personal blogs and indie publications.

- **< 10 KB gzipped Shadow DOM** — adapts automatically to light/dark themes, zero CSS leaks, zero cookies, zero external font CDNs.
- **Verifiable EU-native visitor path** — `embed.conversill.com` routes exclusively through BunnyCDN EU edge nodes to Hetzner EU. (The owner control plane uses Cloudflare and Stripe — documented honestly on our [Privacy & Subprocessors](https://conversill.com/privacy) page.)
- **EU Strict anti-spam by default** — honeypot, timing check, cookie-free SHA-256 Proof-of-Work, daily-rotated IP hash rate limiting, and local heuristics. External processors (BYOK Akismet) are code-blocked unless explicitly opted in.
- **Moderation without living in a dashboard** — one-click email actions, activity-only weekly digests, free invited moderators, and a **Telegram Bot** with inline moderation and direct reply.
- **Human touches, zero AI slop** — custom fields, optional reactions, and optional **offline SenseVoice voice comments** transcribed on EU CPUs with zero audio bytes sent to external AI APIs.
- **Flat, honest pricing** — `$9/mo` or `$79/yr` for 5 sites (or **7 sites** with the optional subtle `Comments by conversill` footer), unlimited pageviews under Fair Use, and a 14-day full-feature trial with no credit card required.
- **Zero lock-in** — export Canonical JSON, a complete offline ZIP (Markdown + images + voice audio), WordPress WXR XML, or CSV anytime, even after canceling.

---

### Free tools (no account required)

| Tool                                                                                | What it does                                                                               |
| ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| [Comment Bloat & Privacy Checker](https://conversill.com/tools/comment-checker)     | Measures real JS payload bytes, third-party domains, and cookies on any public article URL |
| [Disqus XML Converter & Cleaner](https://conversill.com/tools/disqus-converter)     | 100% browser-local Disqus cleanup → clean JSON, CSV, or Markdown                           |
| [WordPress XML Converter & Guide](https://conversill.com/tools/wordpress-converter) | 100% browser-local WXR cleanup (strips pingbacks, spam, trash, optional emails)            |
| [giscus Exporter](https://conversill.com/tools/giscus-exporter)                     | Archive public GitHub Discussions threads into portable Canonical JSON                     |

---

### Origin

Built by the team behind [WebP Cloud Services](https://webp.se) — bootstrapped, independent, and focused on durable web tooling. Even Conversill's optional Gravatar proxy runs directly on our first-party Germany node (`gravatar.webp.se`).

Follow updates on [X](https://x.com/conversillhq) · [Blog](https://conversill.com/blog).
