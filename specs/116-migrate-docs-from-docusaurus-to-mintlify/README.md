---
status: planned
created: 2026-02-22
priority: medium
tags: [docs-site, infrastructure, mintlify, docusaurus]
---

# Migrate Documentation Site from Docusaurus to Mintlify

## Goal

Migrate the LeanSpec documentation site from Docusaurus to Mintlify to take advantage of Mintlify's modern developer documentation features, built-in search, cleaner UI, and simpler configuration.

## Background

The current site is built with Docusaurus 3.x and deployed via Vercel. It includes:

- English and Chinese (zh-Hans) documentation via Docusaurus i18n
- Sidebar-driven navigation defined in `sidebars.ts`
- Site-wide config in `docusaurus.config.ts`
- Custom React components in `src/`
- MDX pages with Docusaurus-specific frontmatter (`sidebar_position`, `sidebar_label`, `id`)
- Mermaid diagram support via `@docusaurus/theme-mermaid`
- Blog section with RSS/Atom feeds
- Custom CSS in `src/css/custom.css`
- Vercel deployment via `vercel.json`

Mintlify offers:
- Simpler `mint.json` (or `docs.json`) configuration replacing `docusaurus.config.ts` + `sidebars.ts`
- Built-in full-text search (no Algolia setup required)
- Native dark mode support without custom CSS
- Built-in components: `<Note>`, `<Warning>`, `<Tip>`, `<Card>`, `<CardGroup>`, `<Tabs>`, etc.
- Native Mermaid support
- Hosting on mintlify.com (or self-hosted)

## Key Scenarios

1. **Configuration migration**: Replace `docusaurus.config.ts` and `sidebars.ts` with a single `mint.json` (or `docs.json`) file defining navigation, branding, colors, and site metadata.

2. **Content migration**: MDX files are moved to the Mintlify-expected directory layout. Docusaurus-specific frontmatter fields (`id`, `sidebar_position`, `sidebar_label`) are removed or replaced with Mintlify equivalents (`title`, `description`, `sidebarTitle`).

3. **Component migration**: Docusaurus-specific JSX components (e.g., `HomepageFeatures`, custom `Root.tsx` theme overrides) are replaced with Mintlify built-in components or removed.

4. **i18n migration**: Chinese (`zh-Hans`) translations from `i18n/zh-Hans/docusaurus-plugin-content-docs/current/` are reorganized into a Mintlify-compatible internationalization structure (separate docs sets or Mintlify's localization support).

5. **Blog migration**: The blog section (`blog/`) is migrated to Mintlify's changelog or blog feature, preserving post dates and author information.

6. **Asset migration**: Static assets from `static/` (images, favicon, logos) are moved to the Mintlify `public/` or `images/` directory.

7. **Deployment migration**: Vercel deployment config (`vercel.json`) is updated or replaced to work with Mintlify's Vercel integration or Mintlify-hosted deployment.

8. **Validation**: All internal links, images, and navigation paths work correctly on the migrated site.

## Acceptance Criteria

- [ ] `mint.json` (or `docs.json`) created with full navigation structure matching the existing sidebar hierarchy
- [ ] All English MDX docs files are accessible under their original URL paths (or redirects are set up)
- [ ] Docusaurus-specific frontmatter (`id`, `sidebar_position`, `sidebar_label`) removed from all MDX files
- [ ] All Mermaid diagrams render correctly
- [ ] Chinese (zh-Hans) translations are accessible in the migrated site
- [ ] Blog posts are migrated and accessible
- [ ] Static assets (logos, images, favicon) are correctly referenced
- [ ] Built-in Mintlify components replace any Docusaurus-specific admonitions or callouts
- [ ] Site builds and deploys successfully via Vercel (or Mintlify hosting)
- [ ] No broken internal links
- [ ] Custom CSS (`src/css/custom.css`) is replaced with Mintlify theme configuration in `mint.json`
- [ ] Navbar items (Guide, Reference, Blog, Web App, GitHub) are reproduced in the new navigation
- [ ] Footer links are reproduced

## Non-Goals

- Rewriting or updating the documentation content (text changes only where required for MDX compatibility)
- Adding new documentation pages during migration
- Changing the URL structure (preserve existing URLs where possible)
- Migrating away from Vercel as the hosting/CDN provider

## Migration Steps

### Phase 1: Setup & Configuration

1. Install Mintlify CLI: `npm install -g mintlify`
2. Create `mint.json` (or `docs.json`) with:
   - `name`, `logo`, `favicon`, `colors`, `topbarLinks`, `topbarCtaButton`
   - `navigation` array mirroring the structure from `sidebars.ts`
   - `footerSocials` for community links
3. Remove `docusaurus.config.ts`, `sidebars.ts`, and Docusaurus-specific `package.json` dependencies

### Phase 2: Content Migration

1. Remove or replace Docusaurus frontmatter from all `.mdx` files:
   - Remove: `id`, `sidebar_position`, `sidebar_label`
   - Keep/rename: `title`, `description`
2. Replace Docusaurus admonition syntax (`:::note`, `:::warning`, etc.) with Mintlify components (`<Note>`, `<Warning>`, `<Tip>`)
3. Remove `import` statements for Docusaurus-specific components

### Phase 3: Component & Theme Migration

1. Remove `src/components/`, `src/pages/`, `src/theme/` (Docusaurus-specific)
2. Replace custom CSS with Mintlify `mint.json` theme color configuration
3. Recreate the custom homepage as a Mintlify landing page or use an MDX index file

### Phase 4: i18n Migration

1. Evaluate Mintlify's localization support for zh-Hans
2. If supported: reorganize `i18n/zh-Hans/` content into Mintlify's expected structure
3. If not fully supported: document the gap and maintain Chinese docs as a separate docs set

### Phase 5: Blog Migration

1. Move `blog/` posts to Mintlify changelog format or blog feature
2. Preserve author information from `blog/authors.yml`

### Phase 6: Deployment

1. Update `vercel.json` for Mintlify static output or configure Mintlify hosting
2. Set up redirects for any changed URL paths
3. Validate deployment end-to-end

## Open Questions

- Does Mintlify's i18n support cover the full zh-Hans translation parity currently maintained with Docusaurus?
- Should the blog be migrated to a Mintlify changelog or kept as a separate blog feature?
- Will Mintlify hosting be used, or continue with Vercel deployment of the static build?
- Are there any Docusaurus MDX plugins (e.g., Mermaid theme-mermaid) that need special handling in Mintlify?

## Related

- Current site: https://lean-spec.dev
- Mintlify docs: https://mintlify.com/docs
- Docusaurus docs: https://docusaurus.io/docs
