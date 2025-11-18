
![Arkarz logo](https://github.com/user-attachments/assets/6a6b9dd4-8ffc-4bc3-92d5-62c4a4b4bda0)

# 1. Introduction
## 1.1 Purpose
The purpose of Arkarz-Perfums is to provide a user-friendly online platform that makes authentic Arabian perfumes widely accessible and easy to purchase. The site focuses on affordable, high-quality fragrances which seeks to ensure that the user does not have to worry about which one to choose, since it is a niche perfumery.
## 1.2 Scope
Arkarz-Perfums covers the development and delivery of a responsive e-commerce web application for selling authentic Arabian perfumes. The primary objective is to provide a streamlined shopping experience that emphasizes gender-neutral fragrances, clear product information (notes, concentration, origin), and affordable pricing.
## 1.3 Product perspective
### 1.3.1 Product perspective
Arkarz-Perfums is a standalone web-based e-commerce application designed to sell authentic Arabian perfumes. It will function as the customer-facing storefront and includes an administrative back office for inventory and order management.
###  1.3.2 Product functions
- Product catalog management: Browse products, category listing, filtering by family/concentration/notes, search and pagination.
- Product detail display: Show images, scent notes, concentration, origin, price, SKU, stock, and reviews.
- User account management: User registration, login, password recovery, profile editing, and order history.
- Shopping cart & checkout: Add/remove/update quantities, shipping address form, order summary, simulated payment, and confirmation.
- Order processing & tracking: Create orders, update status (pending, confirmed, shipped), and notify customers via email.
- Administration panel: CRUD for products, categories, promotions; manage stock; view and update orders; import/export products.
- Reviews & ratings: Registered users may submit product reviews and star ratings (moderation by admin).
### 1.3 User characteristics
End customers will range in age from teenagers to adults who want to smell good, stand out, and be asked about their fragrance. They also want to avoid the overwhelming price of perfumes. It can also be for older people who want to try different fragrances and find online shopping accessible to everyone.
### 1.3.4 Limitations
The limitations will be that we only carry Arabic perfumes, meaning that if someone isn't looking for these types of perfumes, they'll lose interest in browsing the site. In addition, an internet connection is required to view real-time prices and make purchases.
# 2. References
[1] React – A JavaScript library for building user interfaces, Meta. Online. Available: https://reactjs.org/

[2]  HTML - https://developer.mozilla.org/en-US/docs/Web/HTML

[3] MySQL Documentation, MySQL Reference Manual, Oracle Corporation. Online. Available: https://dev.mysql.com/doc/

[4] Django Software Foundation, Django Documentation. Online. Available: https://docs.djangoproject.com/

[5] CSS - https://developer.mozilla.org/en-US/docs/Web/CSS

# 3. Specific requirements
## 3.1 External interfaces
Databases as sql for example to store user information and passwords so they can log in and save their data and use a recommendation system based on what they're most interested in.
## 3.2 Functions
- FR-01 | Allow users to register with email and password. | User can create an account; data stored in DB; confirmation email sent.
- FR-02 | Display product catalog with pagination. | Products load in pages; navigation works; total count shown.
- FR-03 | Filter products by category, concentration, and fragrance family. | Filters return relevant products; multiple filters can be combined.
- FR-04 | Search products by name or description (autocomplete optional). | Search returns correct matches; handles partial terms.
- FR-05 | Show detailed product page with images and attributes. | Page loads with product name, description, price, stock, and images.
- FR-06 | Add product to shopping cart and update quantities. | Cart reflects added items and updated totals; persists during session.
- FR-07 | Checkout flow with shipping form and order summary. | User enters details, reviews summary, submits order successfully.
- FR-08 | Admin panel: CRUD products (name, price, stock, images). | Admin can create, edit, delete, and view products from dashboard.
- FR-09 | Admin panel: view and update orders’ status. | Orders list visible; status changes persist in DB and reflect for customer.
- FR-10 | Promotions page and discount application. | Discounts applied correctly at checkout; shown in order summary.
- FR-11 | Registered users can post product reviews and ratings. | Review stored; average rating recalculated; visible on product page.
## 3.3 Usability requirements
- US-01 | Home and product pages must load in under 2 seconds under normal demo conditions. | Page load time measured with standard tools (e.g., Lighthouse) is ≤ 2s on average test hardware/network.
- US-02 | All forms must have inline validation and clear error messages. | User sees descriptive error messages for invalid inputs; cannot submit until corrected.
- US-03 | Navigation must be consistent across the site, with breadcrumbs on product detail pages. | Navigation menus appear in the same position/style on all pages; breadcrumbs show correct hierarchy.
- US-04 | The UI must be fully responsive for mobile, tablet, and desktop. | Layout adapts without horizontal scroll; all functions usable on each device type.
- US-05 | Basic accessibility must be ensured through proper ARIA labels and sufficient contrast ratios. | WCAG 2.1 AA contrast checks passed; key elements have ARIA attributes; keyboard navigation works.
## 3.4 Performance requirements
- PF-01 | Home page and main catalog pages must load within 2 seconds under normal demo conditions. | Measured load time ≤ 2s on mid-range hardware with 10 Mbps connection.
- PF-02 | API endpoints must respond within 500 ms for 90% of requests under nominal load. | Response time logs confirm ≤ 500 ms for 90th percentile requests.
- PF-03 | The system must support at least 20 concurrent users during the demo without errors or significant slowdown. | Load test with 20 simulated concurrent sessions completes without HTTP errors or timeouts.
- PF-04 | Product searches must return results in under 1 second for typical catalog size (~200 products). | Search queries execute within 1s in staging environment.
- PF-05 | Daily database backups must complete in under 5 minutes and be restorable within 10 minutes. | Backup and restore test meets time limits in a controlled environment.
## 3.5 Logical database requirements

- DB-01 | Support one-to-many relationships between categories and products. | Each product belongs to exactly one category; each category may have multiple products.
- DB-02 | Store a historical record of product prices. | Changes to product price are logged with timestamp; history retrievable via query.
- DB-03 | Create indexes on search-relevant fields (e.g., product name, SKU). | Database indexes exist; search queries on indexed fields return results faster than on non-indexed fields.
- DB-04 | Ensure ACID-compliant transactions when creating orders and decrementing stock. | Order creation and stock updates occur in a single transaction; either both succeed or both fail.
- DB-05 | Perform daily backups of the database. | Automated backup script runs daily; backup files can be restored without data loss in test scenario.
## 3.6 Design constraints
Technology stack — The backend must be implemented using either Django (Python) or Express (Node.js), and the frontend must use a modern JavaScript framework such as React or Vue.js. This ensures alignment with team skills and course requirements.

Database — The system must use MySQL as the relational database management system. This is a requirement for compatibility with the project guidelines and to allow consistent deployment and testing.

Application type — The product must be a responsive web application accessible through modern browsers (Chrome, Firefox, Edge, Safari) on desktop and mobile devices. Native mobile applications are out of scope.

Security standards — All communications must be encrypted using HTTPS (TLS 1.2 or higher). User passwords must be stored securely using a strong hashing algorithm (e.g., bcrypt) with appropriate salting.

Payment integration — Only sandbox or simulated payment gateways are allowed for demonstration purposes. No live financial transactions will be processed.

Hosting — The system must be deployable to a cloud-based hosting environment (e.g., Railway, Render, Vercel) compatible with the chosen stack, without reliance on specialized hardware.

Language and localization — The default interface language will be English, with optional support for Arabic. All documentation must be provided in English to meet academic submission requirements.

Version control — All source code and documentation must be maintained in a GitHub repository with proper commit history, branches, and tags.

Documentation — The SRS, database schema, deployment instructions, and demonstration video must be delivered alongside the working application as per the project guidelines.

# Deployment Diagram
<img width="1534" height="1144" alt="DiagramaDeDespliegue drawio" src="https://github.com/user-attachments/assets/c753b819-d1ed-4459-9523-16c3be04d8b8" />

# Component Diagram
<img width="931" height="831" alt="Diagrama_de_Componentes drawio" src="https://github.com/user-attachments/assets/734c2e75-917f-45ef-bd19-1af8757ff400" />

### Referencia
[https://creately.com/blog/es/diagramas/tutorial-de-diagrama-de-componentes/
https://www.uml-diagrams.org/examples/online-shopping-uml-component-diagram-example.html](https://cdn-us-06.visual-paradigm.com/node/on/w/hfjeidkt/rest/diagrams/shares/diagram/b180fd1d-0f6f-4e13-bcb8-ae664a031419/preview?p=1)

# Relational Database
<img width="859" height="551" alt="RelationalDataBase (1)" src="https://github.com/user-attachments/assets/85d1faed-75fb-4a5b-9464-a7fd0bc1cbaa" />

# Video
https://youtu.be/PrHMfg7Xp7E?si=HyiTeZITze-NsEs9

