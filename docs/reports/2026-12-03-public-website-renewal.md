# Public website renewal — December 3, 2026

## Outcome

The two public websites now have a shared identity and complementary purposes. [Dalgurak](https://dalgurak.info/) explains the human purpose and first project. [Jarvis](https://jarvis.dalgurak.com/) explains use cases, dated evidence, observed architecture, limitations and documentation. Both provide Spanish, English, Norwegian Bokmål and Russian, with reciprocal links preserving the selected language.

No personal photographs were added. Public content does not expose private controls, credentials, private conversation data or internal network addresses. Existing branding artwork was reused. No analytics or tracking scripts were added. The funding-first Jarvis presentation was replaced with evidence and documentation; optional support is framed as knowledge and reusable hardware, without a purchase or community obligation.

## Deployment boundary

| Surface | Hosting | Change |
| --- | --- | --- |
| dalgurak.info | Vercel, static project | Four localized public pages, shared styling, sitemap, robots and 404 page |
| jarvis.dalgurak.com | Cloudflare Pages, static project | Four localized public pages, shared styling, sitemap, robots, security headers and real 404 behavior |
| Private assistant | Existing authenticated homelab service | No application, database, tunnel, authentication or household-device changes |

Read-only inspection confirmed a Linux container, FastAPI routing, a PostgreSQL service and local-only core listening. The service names and installed code do not prove complete feature workflows. Before renewal, unauthenticated core status/session checks returned 401, health returned 200, and the private chat redirected to authentication. Public and private services were already separate; this release preserves that architecture and removes the public login link.

## Content evidence

Current checks are explicitly distinguished from the [November 15 historical snapshot](../state/project-state-2026-11-15.md), [November 27 reported integrations](../daily-logs/2026-11-27.md) and [November 28 camera failure report](../daily-logs/2026-11-28.md). Guided installation, optional local models and preventive assistance remain future directions. No medical detection or automatic emergency capability is claimed. No final product license or complete installer is advertised.

## Backup and recovery verification

Before changes, 17 public files were downloaded and SHA-256 verified. The original Vercel configuration was preserved, and an archive was extracted into a separate directory; all 17 public-file hashes matched. This verifies archive integrity and extraction, not an in-production rollback exercise. It is a public website backup, not a complete homelab/container/database backup. The private environment was not modified.

Previous deployment versions remain available through their hosting providers. For rollback, select the pre-renewal production deployment in the respective provider, restore/promote it, then verify HTTPS, the expected homepages, assets and private authentication. Reverting Jarvis restores the older page and its older routing behavior; it does not include the new SEO and 404 fixes. Provider deployment identifiers and the local backup are recorded in the owner's operational handoff rather than public infrastructure detail.

## Validation

- Source checks passed for all eight pages: one H1, local assets, valid anchors, canonical URLs, five language alternates including x-default, image alt attributes and reciprocal public links.
- Public source scan found no scripts, iframes, forms, private chat links, credential patterns or internal IP addresses.
- Local Lighthouse navigation audits of both Spanish pages scored 100 for accessibility, best practices and SEO. Performance was not measured; automated scores are not a complete accessibility audit.
- Independent Codex review in the ITO role identified two issues: Cloudflare extensionless canonical URLs and low contrast on the focused skip link. Both were corrected. Language-picker labels were also localized. This was not a Claude review.
- Production verification passed 28 checks: 16 public files byte-matched the reviewed build; tested responses included restrictive CSP; ten missing/private-style paths returned 404 across both public domains; Jarvis's legacy `.html` language URL redirected to its canonical extensionless URL; private chat still redirected to authentication.
- All eight live localized pages were checked at a 390px mobile viewport: document width stayed 390px, images loaded, language attributes and canonical URLs matched the page.

## SEO and privacy

Each site has its own public-only sitemap, language alternates, canonical URLs, description and Open Graph metadata. English remains the root language to preserve existing URLs. Norwegian uses the precise `nb` language code. Cloudflare's language routes use `/es`, `/nb`, `/ru`; Vercel keeps `/es.html`, `/nb.html`, `/ru.html`. The 404 page has noindex metadata. Robots directives are indexing guidance, not access controls. Authentication remains the protection for private services.

## Limits and follow-up

No complete assistant workflow or household-device action was exercised in this website renewal. No full Proxmox recovery, authenticated session regression or comprehensive security audit was performed. Translation wording can benefit from future native-speaker review. Founder photographs remain pending individual selection and authorization. Search indexing itself was not confirmed and no search-console submission was made.

## Lessons

Do not assume public pages share the assistant's server. Verify the actual hosting boundary before changing anything. Use provider-aware canonical URLs, and check theme variables against keyboard focus states. Preserve the difference between archive integrity checks and a live restore exercise. Independent review improves the change but does not replace observable tests.