---
name: free-geo-check
description: Run the AI One Free GEO Check on a business or organization website and explain the result. Use when someone asks whether AI assistants or search engines can understand a website, asks for a GEO, AEO or AI-search readiness check, or wants to know what to fix first on a company site, from a local business to a multinational.
---

# Free GEO Check

The Free GEO Check reads a website's public pages and runs a fixed set of checks. They test whether search engines and AI assistants can tell:

- who the organization is;
- what it offers;
- where it works;
- how to reach it.

Results are deterministic: the same site gives the same findings. The work runs on AI One's server through the `ai-one-free-geo-check` connector, which has three tools: `start_audit`, `get_audit_status` and `get_free_report`.

## 1. Gather what the check needs

Ask only for what is missing, in one short message:

- **Website address.** For a site with country or language sections, use the home page of the section to check, for example `https://brand.com/en-ca/`.
- **Name.** The organization's name, exactly as it writes it.
- **Organization size** (`organization_size`):
  - `small`: one local or online business. The check reads up to 16 pages.
  - `medium`: a regional company, or a business with several locations. It reads up to 24 pages.
  - `large`: a large or multinational organization. It reads up to 32 pages.

  If the user doesn't say, leave it empty: the check reads up to 16 pages and the report says if the site looks like a large organization's. A size that is set counts as given by the user and is not second-guessed, so set one only when the user stated it or agreed to your suggestion.
- **Site type** (`site_type`), when clear:
  - `ecommerce` for a shop;
  - `online` for a service with no premises;
  - `local_service` for a business that serves customers in person, at its premises or on site in an area, including a large chain whose pages are its locations.

  If it isn't clear, leave `site_type` empty: the check judges from the site (store finders, local business markup, booking pages at local schedulers, software markup, a sign-in host with pricing) and `site_profile` says what it found. When the pages don't settle it, `site_profile.customers` is `not_determined` and the local findings carry an `applies_if` caveat. Whether the business serves customers in person decides whether a missing address, opening hours or booking is a real problem, at any size.
- **Optional:** the main services, the service area (as City, ST), and questions customers ask.

Only check a website the user owns, or one they are working on with the owner's permission. A consultant or agency checking a client's site counts as permission.

## 2. Run it

1. Call `start_audit`. It returns an audit id.
2. Wait about 20 seconds, then call `get_audit_status`. A check usually takes 30 seconds to a few minutes. While the status is `queued` or `running`, wait as long as `poll_after_seconds` says and check again. A queued check starts by itself: do not call `start_audit` again for the same site.
3. When the status is `done`, call `get_free_report`. If the status is `failed`, tell the user the reason it gives.

## 3. Explain the report

Answer in the user's language, but quote evidence exactly as it appears on the site, in the site's own language.

If `site_could_not_be_read` has text or `pages_reviewed` is 0, say that first, give the reason, and do not present counts or findings as results about the site.

1. **Scope first, in one or two sentences:** how many pages were read and what `coverage.note` says. On a large site, make clear this is a sample of the most important pages, not a full crawl.
2. **Counts:** how many findings by severity, and the areas with the most findings.
3. **The top findings, one by one:** what was found, the evidence (page and quoted text) and why it matters to the organization.
4. **Whom it serves:** say in one sentence what `site_profile` found and on what basis, as a reading of the pages, not a fact about the business. If a top finding has `applies_if`, give that caveat with it. If `site_profile` is wrong about the organization, offer to check again with the right `site_type` or `organization_size`.
5. **Other findings:** give only the counts by area. Do not guess what they are. The free report does not include them. If `other_findings.may_not_apply` is set, say that this many of them may not apply, giving its `why` in your own words. For a chain (`site_profile.locations_on` is set) they are checks written for one location: one phone number or one address, which a chain has per location, and, when no location page was read, each location's address and opening hours. If `coverage.note` says no location page was read, offer to check one location page as its own audit. Otherwise they come from checks written for a business that serves customers in person; if the organization does serve customers at its own locations, offer to check again with `site_type` `local_service`.
6. **Set-aside results:** if `set_aside.count` is above zero, say in one sentence that some checks could not work reliably on this site. Give the reason, for example the site is not in English, it is for a market outside the US and Canada, or it looks like an online business with no premises. For a chain whose location pages were not read (`locations_not_read`), say where its location pages are (`site_profile.locations_on`) and offer to check one location page as its own audit. These are not problems with the site. Never present them as findings.
7. **Manual checks:** mention them in one line.
8. **Who made it:** `prepared_by` says who made the report. If the user asks for the remaining findings or for more help from AI One, `next_step` says how to ask about its separate paid audit.

## Rules

- **No score.** There is no overall score. Never invent one, and never predict rankings, traffic or "AI visibility".
- **Absences:** an absence means "not found on the pages reviewed". It is not a fact about the business.
- **Fixes:** the report has no fix steps. If the user asks how to fix a finding, help them as you normally would, and make clear that the advice is yours and not part of the report.
- **Several sites or markets:** check them one after another. One host can be checked once every 10 minutes. Sections of one host (for example `/en-ca/` and `/fr-ca/`) and location pages on it count as the same host, so when you offer a second check of it, say it has to wait about 10 minutes. If the server says a daily limit is reached, tell the user and suggest trying again later.
