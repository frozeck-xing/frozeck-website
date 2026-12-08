# ADR-0005: Content as code: one source of truth for resume, timeline and projects

**Status:** Accepted (2026-12-07)
**Date:** 2026-12-07
**Deciders:** Frank Perez (owner)

## Context

- The resume must appear on the site and be downloadable as both PDF and DOCX.
- The timeline mixes career events with personal moments.
- The projects index describes the portfolio apps.
- Later, the AI assistant needs the same facts.

If each of these formats is maintained by hand, they will drift apart.

This data changes a few times a year, is public by nature, and is the most important content on the site. It should never depend on the API being awake.

The repository is public. Anything committed stays public permanently, even after it is deleted, because it survives in history, forks and caches.

## Decision

1. **`packages/content` holds the structured content:**
   - `resume/<locale>.yaml` (`en`, `es`, `de`, `zh`): based on the JSON Resume schema, extended where needed (for example certificates and skill levels).
     - You write it by hand, in YAML.
     - English is the source of truth; each translation mirrors its structure (ADR-0015).
     - It follows European CV conventions: about two pages. A photo and a date of birth are opt-in fields and left out by default. They're still common in German-speaking countries but discouraged in the UK and the Netherlands.
   - `timeline/*.md`: one Markdown file per entry. Frontmatter fields:
     - `date`;
     - `kind`: `work`, `education`, `personal` or `milestone`;
     - `visibility`: `public` or `draft`;
     - `tags`;
     - `images`.
   - `projects/*.md`: one file per portfolio app, linking to `/play/<slug>` and to its source code.
2. **Every file is validated** against Zod schemas from `packages/schemas`. **Invalid content fails the build.**
3. **The web shell reads content at build time** through Astro content collections. The resume, timeline and projects pages make **zero API calls**.
4. **`tools/resume-export` generates the downloads in CI** from the same data:
   - **PDF:** Playwright prints a dedicated route with a print stylesheet (`/resume/print`).
   - **DOCX:** built with the `docx` npm library.
   - Both files:
     - use a single column of real text, so applicant tracking systems (ATS) can parse them;
     - are generated for each published locale and named `resume-<name>-<locale>-<yyyy-mm>.{pdf,docx}`;
     - are published as static assets and attached to GitHub Releases;
     - carry only clean metadata: title, author name and language, with no source paths and no embedded images that still have EXIF data.
   - The Chinese PDF needs CJK fonts installed on the CI runner (for example Noto Sans CJK). The DOCX sets an East Asian font for Chinese text.
5. **The AI assistant** (ADR-0013) indexes only this public content.
6. **Privacy rules**, enforced by a PR checklist and, where possible, by CI scripts:
   - Only `visibility: public` entries are built.
   - **Strip GPS data and other identifying metadata from every file before committing it.** This covers photos, PDFs, Word and other Office documents, videos, and images embedded inside documents. The repo is public, and once a file is pushed its metadata stays in the history. See [Metadata stripping](#metadata-stripping-before-every-commit) below.
   - Don't publish a home address, exact birth dates, family members' full names, or photos showing license plates or house numbers.
   - Keep personal entries outside the repo while drafting them. Commit them only once you're comfortable with them being public forever.
   - The owner has confirmed (2026-12-07) that no accounts use the cats' names as passwords or security answers.

### Metadata stripping (before every commit)

**Rule:** no file enters the repository with GPS coordinates or personal metadata. This applies to every file type, not only photos.

| File type | What can leak | How to strip it |
|---|---|---|
| Photos (JPEG, PNG, HEIC, WebP) | GPS coordinates, timestamps, camera/phone model and serial number | `exiftool -all= -overwrite_original <file>`, or export without location from your phone or photo app |
| Word, Excel, PowerPoint | Author, company, editing time, comments, tracked changes, and embedded photos that still carry GPS | Strip photos *before* inserting them. Then use File → Info → Check for Issues → Inspect Document → Remove All |
| PDF | Author, creator software, XMP metadata, and embedded images that still carry GPS | Prefer regenerating the PDF from a clean source. Otherwise run `exiftool -all:all= <file>` and then rewrite the file with `qpdf`. exiftool's PDF edits alone can be reversed, because the original metadata stays in the file |
| Videos (MP4, MOV) | GPS coordinates, device model | `exiftool -all= -overwrite_original <file>`, or re-encode |
| Certificates | ID numbers, birth dates, and the metadata above | Prefer linking to the issuer's verification page over committing the PDF. If you do commit one, check its visible content as well as its metadata |

**Enforcement:**

1. **The pre-commit hook is the real gate** (ADR-0014). `tools/check-metadata` runs exiftool on staged images, PDFs, Office documents and videos, and blocks the commit if it finds GPS tags or personal fields. It has to run before the commit because CI only runs after a push, and by then the file is already in the public history.
2. **CI runs the same check on every PR** as a backstop.
3. **The PR template's privacy checklist** includes "GPS and other metadata stripped from every file".
4. **If something slips through,** remove the file and rewrite history (`git filter-repo`). Still treat the data as exposed: forks and caches may already hold a copy.

## Options Considered

| Dimension | A. Content as code (chosen) | B. Headless CMS | C. Content in the database, served by the API | D. Hand-maintained files |
|---|---|---|---|---|
| Cost | Free | Free tiers, plus another account | Hosting and database costs | Free |
| Single source of truth | Yes | Yes | Yes | No |
| Typed and validated | Yes (Zod, at build time) | Partly | Yes | No |
| Runtime dependency | None | Build time (via webhook) | API and database on every visit | None |
| Editing experience | Edit a file, open a PR | Web editor | An admin UI you must build | Edit the Word file and the site separately |
| Reviewable history | Git | CMS history | Must be built | Git, but binary diffs |

## Trade-off Analysis

A CMS only pays off when people who aren't developers need to edit the content.

Putting the resume behind the API just to show off the API would add latency, cold starts and a failure point to the most important page, for no benefit. The API has plenty of real work: the contact form, game saves, the cat-care app and the assistant.

## Consequences

- **Easier:** one edit updates the site, the PDF, the DOCX and the assistant's knowledge. Content is reviewed like code.
- **Harder:** CI needs Playwright (it needs it anyway for end-to-end tests), and every content edit requires a commit.
- **Revisit:** if someone who doesn't use Git needs to edit content, for example cat profiles (see ADR-0012).

## Action Items

1. [ ] Define the resume, timeline and project Zod schemas in `packages/schemas`.
2. [ ] Write `resume/en.yaml` from your current resume (owner), then the translations (ADR-0015).
3. [ ] Build the print stylesheet and the `/resume/print` route.
4. [ ] Write `tools/resume-export` (PDF and DOCX for each locale) and run it as part of the web build.
5. [ ] Write `tools/check-metadata` (exiftool-based) and wire it into the pre-commit hook and CI. Add the privacy checklist to the PR template.
6. [ ] Install exiftool locally (from exiftool.org), and `qpdf` for cleaning PDFs.
