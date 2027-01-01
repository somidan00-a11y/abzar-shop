# ALZA — Project Brief

## Product direction
ALZA is a modern, extensible e-commerce platform. The initial catalogue may focus on tools and equipment, but the platform must not be hard-coded to a single product category. It should be possible to expand into automotive parts and other product domains through administration settings rather than code changes.

## Brand and visual direction
- Brand name / wordmark: **ALZA**
- Target website domain: **alza.co** (availability and ownership still require confirmation)
- Visual style: modern, minimal, premium, internationally oriented, mobile-first.
- Main palette: white and grey.
- Accent palette: turquoise used selectively with white.
- All brand colors must be controlled through centralized design tokens / theme settings so they can be changed without rewriting components.
- The ALZA logo must be original and visually distinct from existing brands and marks.

## Business model
A hybrid marketplace model:
1. The central administrator can create and manage products on behalf of sellers.
2. Approved sellers can have their own accounts and manage permitted product information, pricing, stock, and their own order workflow.
3. The central administrator retains oversight and control across sellers, products, categories, orders, commissions, permissions, and platform settings.

Seller capabilities must be permission-based and configurable. Seller access must not allow changes to global settings, other sellers' records, or platform-wide data unless explicitly granted by the administrator.

## Non-negotiable product requirements
- Dynamic categories: administrators can add, edit, reorder, deactivate, and remove categories without code changes.
- Dynamic product attributes: technical fields are configurable by category (for example, drill voltage/power or vehicle make/model/year/part number).
- Strong, easy-to-use administration dashboard.
- Modular architecture with clear boundaries between catalogue, categories, sellers, customers, orders, payments, shipping, content/theme, and reporting.
- Product images, banners, homepage sections, and page content are administrable.
- Responsive experience, especially on mobile.
- Centralized authorization and auditability for administrative and seller actions.

## Delivery approach
Build in staged increments:
1. Confirm technical architecture and deployment approach.
2. Establish the design system and storefront shell.
3. Build the catalogue and dynamic category/attribute engine.
4. Build administrator and seller workflows with role-based permissions.
5. Add cart, checkout, payment, shipping, and order lifecycle.
6. Test, secure, and prepare production deployment.

## Decisions still open
- Technical stack and hosting/deployment provider.
- Payment gateway and shipping integrations.
- Seller onboarding and approval policy.
- Commission and settlement rules.
- Whether sellers can publish directly or require administrator approval.
- Exact domain ownership / availability for alza.co.

## Implementation principle
Do not hard-code business categories, product fields, theme colors, or seller rules into the user interface. Prefer configuration and data-driven modules. Keep the first implementation simple, secure, and extensible; avoid premature complexity.


## Hosting and ownership decision
- The platform must be deployable on infrastructure controlled by the project owner, including a dedicated server or VPS.
- Avoid hard dependencies on a single proprietary hosting platform.
- Keep application configuration, database, uploaded media, backups, and deployment documentation portable.
- Use environment-based configuration and document a repeatable deployment process.
