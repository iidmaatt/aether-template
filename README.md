# AETHER — Landing Page Template

AETHER is a responsive, dark-luxury landing page concept for an AI-powered workspace. It is built with plain HTML, CSS and JavaScript, so there is no framework, build step or package installation.

**Design direction:** Dark Luxury Tech  
**Tagline:** Intelligence, refined.  
**Accent:** Violet

## Preview locally

1. Download or clone this repository.
2. Keep the folder structure intact.
3. Open `index.html` in a browser.

For a more reliable local preview, use a simple static server such as the VS Code Live Server extension.

## Project structure

```text
aether-template/
├── index.html
├── README.md
├── LICENSE.md
├── CREDITS.md
├── CHANGELOG.md
├── css/
│   └── style.css
└── js/
    └── script.js
```

## Customising the template

### 1. Update the brand and page copy

Open `index.html` and replace the AETHER name, headings, paragraphs, navigation labels, feature descriptions, pricing and FAQ content with your own content.

Search for `AETHER` to find the main brand references. Update the document title and meta description in the `<head>` as well.

### 2. Change the colours

The main design tokens are at the top of `css/style.css`, inside `:root`:

| Variable | Purpose |
| --- | --- |
| `--color-bg` | Main page background |
| `--color-surface` | Card and surface background |
| `--color-surface-raised` | Raised surface background |
| `--color-violet` | Main accent colour |
| `--color-violet-soft` | Softer accent colour |
| `--color-text` | Main text |
| `--color-muted` | Secondary text |
| `--color-line` | Borders and dividers |

Change these values to re-theme the page. A few decorative section backgrounds are also set directly in the stylesheet.

### 3. Change the typography

AETHER uses Space Grotesk for display headings and DM Sans for body text. Both are loaded from Google Fonts in `index.html` and are licensed under the SIL Open Font License 1.1.

To use different fonts, update the Google Fonts link and the `--font-display` and `--font-body` variables in `css/style.css`. See `CREDITS.md` for font sources and license notes.

**External font requests:** The default setup loads fonts from Google's servers. A visitor's browser therefore contacts Google when the page loads. If you prefer not to make that external request, you can self-host properly licensed font files instead. If you do, include the applicable OFL license and copyright notice with the font files. Consider the privacy information and disclosure requirements that apply to your own website and visitors.

### 4. Update links and calls to action

The early-access links currently point to an example email address:

`hello@aether.example`

Replace the `mailto:` URL in `index.html` with your own email address or, preferably, the URL of your signup form or email-marketing provider.

Update the navigation links if you rename or remove any sections. The current page uses these section IDs:

- `#features`
- `#how-it-works`
- `#pricing`
- `#waitlist`

### 5. Replace the sample pricing and product claims

The pricing cards and feature descriptions are demonstration content, not a real offer. Replace prices, plan names, included features, FAQs, privacy statements and any product claims with information that is accurate for your product.

The page is a front-end landing page. It does not include a working AI service, user accounts, payments, a database or a connected signup backend.

## Deploying with GitHub Pages

1. Push the customised files to a GitHub repository.
2. Open the repository's **Settings**.
3. Select **Pages** in the sidebar.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the branch containing your site (usually `main`) and the `/ (root)` folder.
6. Save and wait for GitHub Pages to publish the site.

Your published URL will appear in the Pages settings. If you use a custom domain, configure it there and follow GitHub's DNS instructions.

## Before publishing

- [ ] Replace the AETHER brand name and all demo copy.
- [ ] Set the correct page title and meta description.
- [ ] Replace the example email/signup link.
- [ ] Verify all navigation and call-to-action links.
- [ ] Replace sample pricing, features and FAQ answers.
- [ ] Add real privacy, terms and contact information where needed.
- [ ] Test the page on mobile, tablet and desktop.
- [ ] Check colour contrast and keyboard navigation.
- [ ] Add your own favicon and social sharing image.

## License and credits

- `LICENSE.md` explains the single-purchaser, single-website usage license.
- The license allows use on a personal website or a business website owned and operated by the purchaser.
- Client websites, redistribution, resale, and sharing the source files are not permitted under the standard license.
- `CREDITS.md` lists the typefaces and third-party asset notes.
- `CHANGELOG.md` records template updates.

Read these files before using or distributing the template. Third-party assets remain subject to their own terms.

## Notes

- No build tools or package dependencies are required.
- The mobile navigation is handled by `js/script.js`.
- The stylesheet includes a reduced-motion preference for visitors who request less animation.
- Google Fonts requires an internet connection. If you need fully self-hosted fonts, download and configure licensed font files separately.

