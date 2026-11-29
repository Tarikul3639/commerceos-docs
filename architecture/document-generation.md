# Document generation

## Rendering stack

Documents are rendered entirely in the NestJS backend:

1. GenerateDocumentService creates an immutable document snapshot.
2. renderDocumentTemplate selects and compiles the dedicated Handlebars HTML template.
3. Each template contains its complete HTML document and its own inline CSS; interpolated values are HTML-escaped by Handlebars.
4. PuppeteerPdfRendererService loads the rendered HTML in Chromium and prints it to an A4 PDF.
5. DocumentStorageService stores the generated PDF in private storage.

Admin and Storefront markup is not used as a PDF rendering source.

## Template structure

Every document has one standalone `.hbs` file containing the full HTML document and inline CSS. Templates do not depend on shared partials or external stylesheets.

    backend/src/modules/documents/templates/
    ├── invoice.template.hbs
    ├── packing-slip.template.hbs
    ├── shipping-label.template.hbs
    ├── delivery-slip.template.hbs
    ├── payment-receipt.template.hbs
    ├── refund-receipt.template.hbs
    ├── return-slip.template.hbs
    ├── document-template.types.ts
    ├── document-template.ts
    └── document-template.spec.ts

- document-template.types.ts contains the typed immutable snapshot contract.
- document-template.ts maps DocumentType to its template, caches compiled Handlebars templates, and provides the money helper.
- Handlebars escapes interpolated values by default; templates must not use unescaped triple-brace interpolation for customer/order data.

## Build and runtime

- No CSS compilation step is required.
- Nest CLI copies the `.hbs` templates into dist/src/modules/documents/templates/.
- The Puppeteer renderer caches the Chromium browser, uses print media, A4 page sizing, and print backgrounds.
- Puppeteer remains the PDF rendering engine; Handlebars only prepares the HTML.

Handlebars and Puppeteer are runtime dependencies. React, React DOM, Tailwind CSS, and the Tailwind CLI are not needed by document generation.

## Verification

The document template unit tests verify document-specific content and HTML escaping. The Puppeteer renderer integration test verifies that the Handlebars-rendered HTML produces a valid PDF.
