# Credits and Acknowledgements

CommerceOS is built on the open-source ecosystem and commercial services listed below. Product code, configuration, integration work and project-specific UI are maintained within the CommerceOS repositories.

## Core technologies

| Project | Use in CommerceOS | Official site |
|---|---|---|
| NestJS | Backend framework | https://nestjs.com/ |
| Next.js | Admin and Storefront framework | https://nextjs.org/ |
| React | Frontend UI runtime | https://react.dev/ |
| TypeScript | Application language | https://www.typescriptlang.org/ |
| Prisma | Database ORM and migrations | https://www.prisma.io/ |
| PostgreSQL | Relational database | https://www.postgresql.org/ |
| Tailwind CSS | Utility-first styling | https://tailwindcss.com/ |
| shadcn/ui | UI component patterns | https://ui.shadcn.com/ |
| Redux Toolkit / RTK Query | Admin state and API cache | https://redux-toolkit.js.org/ |
| TanStack Query | Storefront server state | https://tanstack.com/query/ |
| Zustand | Storefront client state | https://zustand.docs.pmnd.rs/ |
| Redis / BullMQ | Counters and background jobs | https://redis.io/ · https://bullmq.io/ |

## Integration and supporting projects

| Project / service | Use |
|---|---|
| Cloudinary | Product and configured media storage |
| Stripe | Hosted checkout, refunds and balance adapter |
| Nodemailer | Email transport |
| Handlebars | Email and PDF templates |
| Puppeteer | PDF rendering |
| Zod / class-validator | Request and form validation |
| Recharts / TanStack Table | Admin charts and tables |
| Lucide | Interface icons |

## UI and design resources

- shadcn/ui components and patterns are used under their published project terms.
- Radix UI and Base UI provide accessible primitives used by installed UI dependencies.
- Lucide icons are used through the Lucide React package.
- Product images and screenshots should be treated according to their original source and applicable rights. A screenshot does not transfer rights to third-party logos, product photography or brand assets.

## Project maintainer

**Tarikul Islam** is the primary maintainer reflected in the recent commit history of the backend, Admin, Storefront and documentation repositories. The Git history remains the authoritative source for individual contribution attribution. Additional contributors should be added here from verified repository history; do not infer authorship from screenshots or product usage.

## Dependency license records

Exact dependency versions and transitive license obligations are determined by lockfiles and package manifests in each submodule. Before redistributing a build or source archive:

1. Generate a license inventory for backend, Admin and Storefront independently.
2. Include required license texts and notices for redistributed dependencies.
3. Review commercial service terms separately from open-source licenses.
4. Confirm rights to all product imagery, fonts, logos and other media.
5. Keep this page synchronized when dependencies or assets change.

This acknowledgement is not a substitute for licenses shipped by each dependency.
