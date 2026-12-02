# SkillBlox — Shopify Theme Technical Documentation

> **Repository purpose:** source code and technical documentation for the SkillBlox Shopify storefront theme export.
>
> **Documentation format:** this is the complete, single-page project report. All architecture diagrams, workflows, inventories and setup notes are embedded below. No separate documentation pages are required.

---

## 1. Project Overview

This repository contains a Shopify Online Store theme export for the **SkillBlox** storefront. The codebase is built around Shopify theme primitives: Liquid layouts and sections, JSON templates, reusable Liquid snippets, theme configuration, static assets and locale files.

The theme includes general Shopify storefront functionality alongside custom SkillBlox / gymnastics / academy experiences. The custom section family includes gymnastics and challenge-related content, academy video sections, custom product content, and custom landing-page sections.

### Theme inventory at a glance

| Area | Count | What it contains |
|---|---:|---|
| Liquid sections | 86 | Theme Editor sections and custom storefront modules |
| Section group JSON files | 2 | Header/footer section group configuration |
| Liquid snippets | 38 | Reusable Liquid fragments |
| Templates | 32 | JSON and Liquid page templates |
| Assets | 188 | CSS, JavaScript, SVG, GIF and supporting static files |
| Locale files | 51 | Theme translation dictionaries |
| Layouts | 2 | Main storefront and password layouts |
| Config files | 2 | Theme settings schema and saved settings |

Counts are calculated from the supplied ZIP archive, not estimated. This is a source-code inventory; it does not imply that every section is active on every storefront page.

---

## 2. High-Level Theme Architecture

The theme follows the standard Shopify rendering model. A request is rendered through the main layout, the selected page template, the sections configured for that template, and the snippets/assets those sections reference.

```mermaid
flowchart TD
    A["Shopper visits SkillBlox storefront"] --> B["layout/theme.liquid"]
    B --> C["Shopify selects page template"]
    C --> D["JSON / Liquid template"]
    D --> E["Template section order"]
    E --> F["Liquid sections"]
    F --> G["Reusable snippets"]
    F --> H["CSS and JavaScript assets"]
    G --> H
    H --> I["Rendered storefront UI"]
    J["config/settings_schema.json"] --> K["Theme Editor settings"]
    K --> D
    L["locales/*.json"] --> F
    M["sections/header-group.json"] --> B
    N["sections/footer-group.json"] --> B
```

### Main architectural layers

| Layer | Directory / file | Responsibility |
|---|---|---|
| Layout | `layout/` | Global HTML shell and password page shell |
| Templates | `templates/` | Defines page types and their section composition |
| Sections | `sections/` | Main page modules, custom content and Theme Editor controls |
| Snippets | `snippets/` | Shared UI fragments used by sections |
| Assets | `assets/` | Styling, interactions, icons, illustrations and media |
| Configuration | `config/` | Theme setting definitions and saved values |
| Locales | `locales/` | Translatable labels and theme copy |

---

## 3. Storefront Rendering Lifecycle

```mermaid
sequenceDiagram
    participant U as Shopper
    participant S as Shopify Storefront
    participant L as theme.liquid
    participant T as Page Template
    participant SEC as Sections
    participant SN as Snippets
    participant A as CSS / JavaScript

    U->>S: Request a storefront URL
    S->>L: Start theme rendering
    L->>T: Resolve the matching template
    T->>SEC: Render configured sections in order
    SEC->>SN: Include reusable snippets where needed
    SEC->>A: Load required styles and scripts
    SN-->>SEC: Return reusable markup
    A-->>S: Apply styling and client-side behaviour
    SEC-->>L: Return rendered page content
    L-->>U: Deliver storefront page
```

1. Shopify receives a storefront request.
2. Shopify resolves the relevant template (home, product, collection, page, blog, cart, customer, etc.).
3. The template renders its configured sections in the declared order.
4. Sections can render snippets and use Shopify objects/settings.
5. CSS and JavaScript assets provide presentation and interactive behaviour.
6. The layout returns the complete storefront document.

---

## 4. Template-to-Section Composition

The following diagrams are extracted from the JSON template section order in the supplied theme. Section names below are theme file types, not inferred page labels.

### Homepage — `templates/index.json`

```mermaid
flowchart TD
  N0["home-banner-video"]
  N1["home-collection"]
  N0 --> N1
  N2["gymnastics-home"]
  N1 --> N2
  N3["Home-join"]
  N2 --> N3
  N4["about-section"]
  N3 --> N4
  N5["apps"]
  N4 --> N5
  N6["Home-blog"]
  N5 --> N6
  N7["apps"]
  N6 --> N7
```

### Product page — `templates/product.json`

```mermaid
flowchart TD
  N0["breadcrumbs"]
  N1["main-product"]
  N0 --> N1
  N2["product-customimage"]
  N1 --> N2
  N3["product-section"]
  N2 --> N3
  N4["product-feature"]
  N3 --> N4
  N5["product-video"]
  N4 --> N5
  N6["apps"]
  N5 --> N6
```

### Collection page — `templates/collection.json`

```mermaid
flowchart TD
  N0["main-collection-banner"]
  N1["main-collection-product-grid"]
  N0 --> N1
```

### About page — `templates/page.about.json`

```mermaid
flowchart TD
  N0["main-page"]
  N1["about-first"]
  N0 --> N1
  N2["about-second"]
  N1 --> N2
  N3["about-last"]
  N2 --> N3
```

### Academy page — `templates/page.academy.json`

```mermaid
flowchart TD
  N0["main-page"]
  N1["academy-video"]
  N0 --> N1
```

### Blog landing page — `templates/page.blog.json`

```mermaid
flowchart TD
  N0["main-page"]
  N1["blog-grid"]
  N0 --> N1
```

### Contact page — `templates/page.contact.json`

```mermaid
flowchart TD
  N0["main-page"]
  N1["contact-form"]
  N0 --> N1
```

### Cart page — `templates/cart.json`

```mermaid
flowchart TD
  A["templates/cart.json"] --> B["main-cart-items"]
  B --> C["main-cart-footer"]
```

### Template composition reference

| Template file | Configured section order / composition |
|---|---|
| `templates/404.json` | `main-404` |
| `templates/article.json` | `main-article` |
| `templates/blog.json` | `main-blog` |
| `templates/cart.json` | `main-cart-items` → `main-cart-footer` |
| `templates/collection.json` | `breadcrumbs` (disabled) → `main-collection-banner` → `main-collection-product-grid` |
| `templates/customers/account.json` | `main-account` |
| `templates/customers/activate_account.json` | `main-activate-account` |
| `templates/customers/addresses.json` | `main-addresses` |
| `templates/customers/login.json` | `main-login` |
| `templates/customers/order.json` | `main-order` |
| `templates/customers/register.json` | `main-register` |
| `templates/customers/reset_password.json` | `main-reset-password` |
| `templates/gift_card.liquid` | Liquid template |
| `templates/index.json` | `image-banner` (disabled) → `home-banner-video` → `product-customimage` (disabled) → `home-collection` → `gymnastics-home` → `Home-join` → `about-section` → `apps` → `Home-blog` → `viral-section` (disabled) → `apps` (disabled) → `apps` |
| `templates/list-collections.json` | `main-list-collections` |
| `templates/page.about.json` | `main-page` → `about-first` → `about-second` → `about-last` |
| `templates/page.academy.json` | `main-page` → `academy-video` |
| `templates/page.blog.json` | `main-page` → `blog-grid` |
| `templates/page.contact.json` | `main-page` → `contact-form` |
| `templates/page.gymnastics-stars.json` | `main-page` (disabled) → `gym-header` → `gym-Hero` → `gym-intro-Banner` → `gym-justOpen` → `gym-HowitWorks` → `video-sectio` → `gym-StarFeature` → `gym-Challenge` → `gym-Benefits` → `gym-meetBeth` → `gym-MoreWays` → `gym-FAQ` → `gs-challenge-cards` |
| `templates/page.json` | `main-page` |
| `templates/page.new-academy.json` | `main-page` → `gym-header` → `inner-page-banner` → `video-academy` → `gym-HowitWorks` → `gym-Challenge` → `gs-challenge-cards` → `video-academy` (disabled) → `video-academy` (disabled) → `video-academy` (disabled) → `video-academy` → `gym-MoreWays` → `gs-video-popup` |
| `templates/page.privacy-policy.json` | `main-page` |
| `templates/page.returns-refund-policy.json` | `main-page` |
| `templates/page.shipping-policy.json` | `main-page` |
| `templates/page.terms-of-service.json` | `main-page` |
| `templates/password.json` | `email-signup-banner` |
| `templates/product.ball-template.json` | `breadcrumbs` → `main-product` → `related-products` (disabled) → `product-customimage` → `product-section` → `product-feature` → `product-video` → `apps` |
| `templates/product.gymnastics-star.json` | `breadcrumbs` → `main-product` → `related-products` (disabled) → `product-customimage` → `product-section` → `product-feature` → `product-video` → `apps` |
| `templates/product.json` | `breadcrumbs` → `main-product` → `related-products` (disabled) → `product-customimage` → `product-section` → `product-feature` → `product-video` → `apps` |
| `templates/product.yellow-product.json` | `breadcrumbs` → `main-product` → `related-products` (disabled) → `product-customimage` → `product-section` → `product-feature` → `product-video` → `apps` |
| `templates/search.json` | `main-search` |

**Note:** `templates/page.gymnastics-stars.json` and `templates/page.new-academy.json` contain Shopify-generated comment headers before their JSON payload. They are included in the repository inventory; their composition is not represented in the simple JSON extraction table above.

---

## 5. Complete Section Catalogue

This list includes every `.liquid` section file in the supplied export. Section groups (`header-group.json` and `footer-group.json`) are listed separately.

### All Liquid sections (86)

- `about-first.liquid`
- `about-last.liquid`
- `about-second.liquid`
- `about-section.liquid`
- `academy-video.liquid`
- `announcement-bar.liquid`
- `apps.liquid`
- `blog-grid.liquid`
- `breadcrumbs.liquid`
- `bulk-quick-order-list.liquid`
- `cart-drawer.liquid`
- `cart-icon-bubble.liquid`
- `cart-live-region-text.liquid`
- `cart-notification-button.liquid`
- `cart-notification-product.liquid`
- `collage.liquid`
- `collapsible-content.liquid`
- `collection-list.liquid`
- `contact-form.liquid`
- `custom-liquid.liquid`
- `email-signup-banner.liquid`
- `featured-blog.liquid`
- `featured-collection.liquid`
- `featured-product.liquid`
- `footer.liquid`
- `gs-challenge-cards.liquid`
- `gs-video-popup.liquid`
- `gym-Benefits.liquid`
- `gym-Challenge.liquid`
- `gym-FAQ.liquid`
- `gym-Footer.liquid`
- `gym-header.liquid`
- `gym-Hero.liquid`
- `gym-HowitWorks.liquid`
- `gym-intro-Banner.liquid`
- `gym-justOpen.liquid`
- `gym-meetBeth.liquid`
- `gym-MoreWays.liquid`
- `gym-StarFeature.liquid`
- `gymnastics-home.liquid`
- `header.liquid`
- `home-banner-video.liquid`
- `Home-blog.liquid`
- `home-collection.liquid`
- `Home-join.liquid`
- `image-banner.liquid`
- `image-with-text.liquid`
- `inner-page-banner.liquid`
- `main-404.liquid`
- `main-account.liquid`
- `main-activate-account.liquid`
- `main-addresses.liquid`
- `main-article.liquid`
- `main-blog.liquid`
- `main-cart-footer.liquid`
- `main-cart-items.liquid`
- `main-collection-banner.liquid`
- `main-collection-product-grid.liquid`
- `main-list-collections.liquid`
- `main-login.liquid`
- `main-order.liquid`
- `main-page.liquid`
- `main-password-footer.liquid`
- `main-password-header.liquid`
- `main-product.liquid`
- `main-register.liquid`
- `main-reset-password.liquid`
- `main-search.liquid`
- `multicolumn.liquid`
- `multirow.liquid`
- `newsletter.liquid`
- `page.liquid`
- `pickup-availability.liquid`
- `predictive-search.liquid`
- `product-customimage.liquid`
- `product-feature.liquid`
- `product-section.liquid`
- `product-video.liquid`
- `quick-order-list.liquid`
- `related-products.liquid`
- `rich-text.liquid`
- `slideshow.liquid`
- `video-academy.liquid`
- `video-sectio.liquid`
- `video.liquid`
- `viral-section.liquid`

### Section group configuration (2)

- `footer-group.json`
- `header-group.json`

### Custom SkillBlox / gymnastics / academy section family

These filenames are explicitly present in the theme export:

- `gymnastics-home.liquid`
- `gym-Hero.liquid`
- `gym-intro-Banner.liquid`
- `gym-Challenge.liquid`
- `gym-Benefits.liquid`
- `gym-HowitWorks.liquid`
- `gym-StarFeature.liquid`
- `gym-justOpen.liquid`
- `gym-meetBeth.liquid`
- `gym-MoreWays.liquid`
- `gym-FAQ.liquid`
- `gym-header.liquid`
- `gym-Footer.liquid`
- `gs-challenge-cards.liquid`
- `gs-video-popup.liquid`
- `academy-video.liquid`
- `video-academy.liquid`
- `video-sectio.liquid`

These are custom theme modules identified by their filenames and source presence. Their exact storefront visibility depends on the template and Theme Editor configuration.

---

## 6. Section Behaviour and Feature Workflows

### 6.1 Homepage composition

The homepage template configures a sequence of sections that includes the image banner, video banner, custom product imagery, collection content, gymnastics home content, join section, about content, app blocks, blog content and viral section.

```mermaid
flowchart TD
    A["Homepage request"] --> B["image-banner"]
    B --> C["home-banner-video"]
    C --> D["product-customimage"]
    D --> E["home-collection"]
    E --> F["gymnastics-home"]
    F --> G["Home-join"]
    G --> H["about-section"]
    H --> I["Home-blog"]
    I --> J["viral-section"]
    J --> K["Additional app sections"]
```

### 6.2 Product page workflow

The product templates (`product.json`, `product.ball-template.json`, `product.gymnastics-star.json`, `product.yellow-product.json`) share the same extracted section-type sequence in this export.

```mermaid
flowchart TD
    A["Product template"] --> B["breadcrumbs"]
    B --> C["main-product"]
    C --> D["related-products"]
    D --> E["product-customimage"]
    E --> F["product-section"]
    F --> G["product-feature"]
    G --> H["product-video"]
    H --> I["App section"]
    C --> J["Product media / variant / buy-button snippets"]
```

Related reusable product snippets present in the repository include `product-media-gallery`, `product-media-modal`, `product-media`, `product-thumbnail`, `product-variant-picker`, `product-variant-options`, `buy-buttons`, `quantity-input`, `price` and `unit-price`.

### 6.3 Collection workflow

```mermaid
flowchart TD
    A["Collection template"] --> B["breadcrumbs"]
    B --> C["main-collection-banner"]
    C --> D["main-collection-product-grid"]
    D --> E["facets snippet"]
    D --> F["card-product snippet"]
    D --> G["pagination snippet"]
```

The repository includes collection-related sections and snippets for collection presentation, product cards, filtering and pagination. The precise enabled filters and sorting options are controlled by Shopify collection data and theme settings.

### 6.4 Cart workflow

```mermaid
flowchart TD
    A["Shopper adds a product"] --> B["Cart interaction"]
    B --> C["cart-drawer / cart notification UI"]
    C --> D["Cart items and quantities"]
    D --> E["main-cart-footer"]
    E --> F["Checkout handoff to Shopify"]
```

Cart-related source files include `cart-drawer.liquid`, `cart-icon-bubble.liquid`, `cart-live-region-text.liquid`, `cart-notification-button.liquid`, `cart-notification-product.liquid`, plus `snippets/cart-drawer.liquid` and `snippets/cart-notification.liquid`. The theme also contains cart JavaScript assets.

### 6.5 Gymnastics challenge and video popup flow

The theme source comments describe `gs-challenge-cards.liquid` as an alternate swipeable deck for challenge cards. The source comments in `gs-video-popup.liquid` describe a popup player for academy video cards, including a sign-up gate flow.

```mermaid
flowchart TD
    A["Gymnastics / Academy page"] --> B["Challenge or video card"]
    B --> CInteraction
    C -->|"Challenge card"| D["gs-challenge-cards behaviour"]
    C -->|"Video card configured for popup"| E["gs-video-popup"]
    E --> FVisitor signed up?
    F -->|"No"| G["Show sign-up form first"]
    G --> H["Open video popup"]
    F -->|"Yes"| H
    H --> I["Video and supporting text"]
```

This workflow is based on the comments embedded in the corresponding Liquid source files. It documents the intended interaction described by the code comments; live behaviour should still be verified in the storefront.

---

## 7. Complete Snippet Catalogue

The following reusable Liquid snippets are present in `snippets/`:

- `article-card.liquid`
- `breadcrumbs.liquid`
- `buy-buttons.liquid`
- `card-collection.liquid`
- `card-product.liquid`
- `cart-drawer.liquid`
- `cart-notification.liquid`
- `country-localization.liquid`
- `facets.liquid`
- `gift-card-recipient-form.liquid`
- `header-drawer.liquid`
- `header-dropdown-menu.liquid`
- `header-mega-menu.liquid`
- `header-search.liquid`
- `icon-accordion.liquid`
- `icon-with-text.liquid`
- `language-localization.liquid`
- `loading-spinner.liquid`
- `meta-tags.liquid`
- `pagination.liquid`
- `price-facet.liquid`
- `price.liquid`
- `product-media-gallery.liquid`
- `product-media-modal.liquid`
- `product-media.liquid`
- `product-thumbnail.liquid`
- `product-variant-options.liquid`
- `product-variant-picker.liquid`
- `progress-bar.liquid`
- `quantity-input.liquid`
- `quick-order-list-row.liquid`
- `quick-order-list.liquid`
- `quick-order-product-row.liquid`
- `share-button.liquid`
- `social-icons.liquid`
- `swatch-input.liquid`
- `swatch.liquid`
- `unit-price.liquid`

### Snippet relationship overview

```mermaid
flowchart TD
    A["Sections / Templates"] --> B["Product snippets"]
    A --> C["Cart snippets"]
    A --> D["Navigation snippets"]
    A --> E["Collection / content snippets"]
    B --> B1["Product media"]
    B --> B2["Variant picker / options"]
    B --> B3["Buy buttons / quantity"]
    C --> C1["Cart drawer"]
    C --> C2["Cart notification"]
    D --> D1["Header drawer"]
    D --> D2["Dropdown / mega menu"]
    D --> D3["Search"]
    E --> E1["Product / collection cards"]
    E --> E2["Facets / pagination"]
    E --> E3["Article card / breadcrumbs"]
```

---

## 8. Assets and Frontend Resources

The export contains **188 files** under `assets/`. File extension counts:

| Extension | Count |
|---|---:|
| `.svg` | 87 |
| `.css` | 66 |
| `.js` | 32 |
| `.svg1` | 2 |
| `.gif` | 1 |

### Notable frontend asset files

- `base.css` — foundational theme stylesheet.
- `cart.js`, `cart-drawer.js`, `cart-notification.js` — cart interactions.
- `animations.js` — animation behaviour.
- `component-*.css` — component-specific styling.
- `global.js` and other JavaScript files — shared and feature-specific frontend behaviour.
- SVG files — icons and vector graphics.

The theme contains many component-level stylesheets, allowing styles to be separated by UI responsibility rather than placing every rule in one stylesheet.

---

## 9. Layout, Configuration and Localization

### Layout files

- `password.liquid`
- `theme.liquid`

`layout/theme.liquid` is the primary storefront shell. `layout/password.liquid` is the password-page layout.

### Configuration files

- `settings_data.json`
- `settings_schema.json`

- `settings_schema.json` defines the available theme settings and Theme Editor controls.
- `settings_data.json` stores the theme's saved configuration values.

### Locale files (51)

- `bg.json`
- `cs.json`
- `cs.schema.json`
- `da.json`
- `da.schema.json`
- `de.json`
- `de.schema.json`
- `el.json`
- `en.default.json`
- `en.default.schema.json`
- `es.json`
- `es.schema.json`
- `fi.json`
- `fi.schema.json`
- `fr.json`
- `fr.schema.json`
- `hr.json`
- `hu.json`
- `id.json`
- `it.json`
- `it.schema.json`
- `ja.json`
- `ja.schema.json`
- `ko.json`
- `ko.schema.json`
- `lt.json`
- `nb.json`
- `nb.schema.json`
- `nl.json`
- `nl.schema.json`
- `pl.json`
- `pl.schema.json`
- `pt-BR.json`
- `pt-BR.schema.json`
- `pt-PT.json`
- `pt-PT.schema.json`
- `ro.json`
- `ru.json`
- `sk.json`
- `sl.json`
- `sv.json`
- `sv.schema.json`
- `th.json`
- `th.schema.json`
- `tr.json`
- `tr.schema.json`
- `vi.json`
- `zh-CN.json`
- `zh-CN.schema.json`
- `zh-TW.json`
- `zh-TW.schema.json`

Locale files provide translated theme interface strings. They are separate from the visual section structure.

---

## 10. Development and Local Preview

### Requirements

- A Shopify development store or authorized Shopify store.
- Shopify CLI installed and authenticated.
- Node.js / npm where required by the installed Shopify CLI version and tooling.
- Git for version control.

### Typical local workflow

```bash
# 1. Extract the theme ZIP and enter the theme directory
cd skillblox-shopify-theme

# 2. Authenticate with Shopify (if not already authenticated)
shopify auth login

# 3. Start a development preview
shopify theme dev

# 4. Validate the theme before publishing
shopify theme check
```

The exact CLI commands and authentication flow can vary by installed Shopify CLI version and store permissions. Run the commands from the extracted theme root.

### Git workflow

```bash
git init
git add .
git commit -m "Add SkillBlox Shopify theme"
git branch -M main
git remote add origin <YOUR_GITHUB_REPOSITORY_URL>
git push -u origin main
```

Replace the placeholder repository URL with the actual Git remote. Do not commit private credentials, access tokens or store secrets.

---

## 11. Testing and Release Checklist

- [ ] Confirm homepage section order and responsive layout.
- [ ] Check the gymnastics / SkillBlox custom landing-page sections.
- [ ] Check academy video and challenge-card interactions.
- [ ] Test each product template and product variant selection.
- [ ] Test collection product grid, filters and pagination.
- [ ] Test cart drawer, cart page, quantity updates and checkout handoff.
- [ ] Test header navigation, mobile drawer and search.
- [ ] Check contact form and newsletter form submissions.
- [ ] Verify page templates and customer account templates.
- [ ] Review desktop, tablet and mobile breakpoints.
- [ ] Run Shopify Theme Check and resolve reported issues.
- [ ] Verify theme settings and content in the target Shopify store before publishing.

---

## 12. Repository Directory Structure

```text
skillblox-shopify-theme/
├── assets/                  # CSS, JavaScript, SVG, GIF and media assets
├── config/                  # Theme settings schema and saved settings
├── layout/                  # Global storefront and password layouts
├── locales/                 # Translation dictionaries
├── sections/                # Standard and custom Shopify sections
├── snippets/                # Reusable Liquid snippets
├── templates/               # JSON and Liquid page templates
└── README.md                # Complete single-page technical documentation
```

---

## 13. Scope and Documentation Notes

- This report is generated from the supplied SkillBlox theme ZIP.
- File counts and filenames are based on the archive contents.
- Template diagrams use section types extracted from template JSON files.
- A section being present in `sections/` does not prove it is enabled on a live page.
- App blocks are represented as app sections in templates; their internal implementation may belong to the installed Shopify app rather than this theme repository.
- External integrations, live store settings, metafield definitions, product data and app configurations are not assumed unless they are explicitly represented in the exported theme source.
- The diagrams describe source structure and documented code intent. They are not a substitute for testing the theme in a Shopify development store.

---

**Project:** SkillBlox Shopify Theme  
**Documentation:** Single-page README  
**Source:** Shopify theme export supplied for this report
