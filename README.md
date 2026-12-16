# Řemeslo v kostce

Product catalogue for **Řemeslo v kostce**, a Czech manufacturer focused on paper products, office supplies and promotional goods. The public site is [remeslovkostce.cz](https://remeslovkostce.cz); product content is managed in Strapi.

## Technology

- Vue 3, TypeScript, Vue Router, Pinia, Tailwind CSS and Vite
- Strapi 5 with PostgreSQL
- S3-compatible object storage for uploaded product images
- Docker images and Kubernetes deployment configuration

## Content model

- **Product**: name, description, images, category, product metadata, size and optional variant group.
- **Product category**: name, description and related products.
- **Variant**: a named group of related products.
- Product metadata components describe memo pads, flip charts or boxes. Size components describe three-dimensional measurements or sheet counts.

Products and categories are localized and published through Strapi’s draft-and-publish workflow. Product images use the configured upload provider.

## Production and URLs

The Kubernetes manifests in `deploy/` route the storefront at [remeslovkostce.cz](https://remeslovkostce.cz), the Strapi admin at [panel.remeslovkostce.cz](https://panel.remeslovkostce.cz), and API requests under `/api` on the main domain. Runtime credentials and database/S3 secrets are expected from Kubernetes secrets. More specifically, they are pulled from Hashicorp Vault with the help of `external-secrets-operator`. Objects storage uses MinIO.