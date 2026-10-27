# 🛍️ Lumina's Gadgets: Premium Shopify E-Commerce Storefront

<p align="center">
  <img src="https://img.shields.io/badge/Shopify-Horizon%20Theme%20v3.4.0-95BF47?style=for-the-badge&logo=shopify&logoColor=white" alt="Shopify" />
  <img src="https://img.shields.io/badge/Liquid-Templating%20Engine-4A90E2?style=for-the-badge" alt="Liquid" />
  <img src="https://img.shields.io/badge/Architecture-Online%20Store%202.0-7E57C2?style=for-the-badge" alt="Online Store 2.0" />
  <img src="https://img.shields.io/badge/Live%20Demo-Active-00C853?style=for-the-badge" alt="Live Demo" />
  <img src="https://img.shields.io/badge/Assignment-Digital%20Heroes-FF6F00?style=for-the-badge" alt="Digital Heroes" />
</p>

A production-grade e-commerce theme prototype engineered for **Lumina's Gadgets**, a modern electronics and tech accessories storefront. Built on **Shopify's Online Store 2.0 (OS 2.0)** architecture using the **Horizon Theme (v3.4.0)**, this project demonstrates custom section schemas, dynamic JSON templates, Liquid templating, and conversion-optimized merchandising.

---

## 🌐 Live Store Showcase

- 🔗 **Live Storefront**: [luminas-gadgetes.myshopify.com](https://luminas-gadgetes.myshopify.com/)
- 🔑 **Visitor Access Password**: `Test@123`

---

## 🎯 Objective

Developed as a capstone e-commerce assignment for **Digital Heroes**, the project aims to create a responsive, high-converting digital electronics retail experience.

Key focus areas include:
- **Online Store 2.0 Modularization**: Complete transition from legacy Liquid structures to modular JSON templates, enabling merchant drag-and-drop section customization.
- **Consumer Electronics Merchandising**: Optimizing product discovery with dynamic collection filtering, rich product variant pickers, fast cart drawers, and brand storytelling.
- **Performance & Responsiveness**: Ensuring ultra-fast page load benchmarks and touch-first usability across mobile, tablet, and desktop viewports.

---

## ✨ Key Features

- **📱 Fully Responsive Mobile-First Design**:
  - Precision-engineered UI with sleek dark accents, high-contrast CTA buttons, and fluid typography.
- **🧩 Online Store 2.0 JSON Templates**:
  - **`index.json`**: Dynamic homepage with hero visual, featured gadget collections, promo banners, and trust badges.
  - **`product.json`**: Detailed product displays with gallery zoom, stock indicators, specs tabs, and related recommendations.
  - **`collection.json` & `list-collections.json`**: Grid layout with sorting, price filters, and category facets.
  - **`cart.json`**: Seamless drawer and page checkout flows with order note support.
- **🎨 Centralized Brand Settings (`settings_data.json`)**:
  - Global color system, typography presets, button radius definitions, and social media connectivity.
- **🔒 Password Protection Gate (`password.liquid`)**:
  - Custom branded VIP / pre-launch lock screen with newsletter capture and visitor authentication.

---

## 🛠️ Tech Stack & Platform

| Component | Technology | Description |
|---|---|---|
| **E-Commerce Platform** | [Shopify](https://www.shopify.com/) | Online Store 2.0 hosting and commerce engine |
| **Theme Base** | Shopify Horizon (v3.4.0) | Clean, high-performance base theme |
| **Templating Language** | Shopify Liquid | Dynamic server-side rendering and object parsing |
| **Template Schema** | JSON (OS 2.0) | Declarative section and block hierarchy |
| **Styling & Assets** | Modern CSS3, SVG Icons | Custom brand palettes and layout styling |

---

## 📁 Repository Structure

```plaintext
Luminas-Gadgetes-Shopify/
├── 404.json                 # Not Found error page template
├── article.json             # Blog article detail template
├── blog.json                # Tech blog listing template
├── cart.json                # Shopping cart schema
├── collection.json          # Product category grid template
├── list-collections.json    # Master category index template
├── index.json               # Homepage dynamic section layout
├── page.contact.json        # Customer support & contact form template
├── page.json                # Generic policy / content page template
├── password.json            # Pre-launch password settings
├── password.liquid          # Custom branded store access lock screen
├── product.json             # High-converting product page layout
├── search.json              # Catalog search results template
├── settings_data.json       # Storewide typography, brand colors & theme configurations
├── theme_export__...zip     # Complete packaged theme archive for 1-click import
└── README.md                # Store documentation and setup guide
```

---

## ⚙️ Installation & Deployment

### Method 1: Import via Shopify Admin (Recommended)
1. Log into your [Shopify Admin](https://admin.shopify.com/).
2. Navigate to **Online Store** > **Themes**.
3. In the **Theme Library** section, click **Add theme** > **Upload zip file**.
4. Upload `theme_export__luminas-gadgetes-myshopify-com-horizon__18MAR2026-0733am.zip` from this repository.
5. Click **Actions** > **Publish** to make it your live theme.

### Method 2: Deploy via Shopify CLI
```bash
# Install Shopify CLI
npm install -g @shopify/cli @shopify/theme

# Log in to your development store
shopify theme init --clone-url https://github.com/kunalnevage10-lgtm/Luminas-Gadgetes-Shopify.git

# Push changes directly
shopify theme push --store luminas-gadgetes.myshopify.com
```

---

## 🛡️ License

Theme assets and configuration are provided for educational and portfolio demonstration purposes. All rights to base theme architecture remain with [Shopify](https://www.shopify.com/).
