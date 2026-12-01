- [Project](#project)
- [setup](#setup)
  - [wix](#wix)
  - [setup AI flow and roles](#setup-ai-flow-and-roles)
  - [opertions](#opertions)

-------------------------------------

## Project

- ⚙️ Tech Stack
    - **Astro** is a content-focused web framework that renders pages to HTML on the server and ships almost zero JavaScript by default. Its islands architecture hydrates only the interactive components that need it. In this project, that means the storefront loads instantly and only the 3D customizer runs in the browser.
    - **React** is a component-based JavaScript library for building interactive user interfaces. Here it powers the interactive islands inside the Astro pages, most importantly the 3D product configurator.
    - Three.js is a JavaScript library for rendering 3D graphics in the browser with WebGL. It handles the scene, lighting, materials and models behind every sneaker in the store.
    - **React Three Fiber** is a React renderer for Three.js that lets you build 3D scenes declaratively with components and hooks. Together with Drei's ready-made helpers, it turns the sneaker models into a customizer where shoppers can rotate the shoe and recolor its parts.
    - **Wix Headless** gives you Wix's commerce backend through APIs and SDKs while you build the frontend yourself. It provides the product catalog, categories, cart, checkout, member accounts, SEO and an owner dashboard, and the Wix CLI handles local development, builds and releases.
    - **PostHog** is a product analytics platform that combines event tracking, funnels, session replays and feature flags. In this store it shows where shoppers drop off, replays their sessions, and runs A/B tests to measure whether the 3D experience sells more.
    - **TypeScript** is a strongly typed superset of JavaScript that adds static type checking to your code. It catches errors during development and keeps the store's components, API calls and 3D logic reliable as the codebase grows.
    - **Tailwind CSS** is a utility-first CSS framework for building custom designs directly in your markup. It keeps the storefront's styling consistent and responsive without switching between separate stylesheets.
- 🔋 Features
    - 👉 3D Product Viewer: Spin and inspect every sneaker from any angle in a real-time 3D scene.
    - 👉 Part-by-Part Customizer: Recolor individual parts of the shoe, like the laces and sole, and see the changes instantly.
    - 👉 Buy Your Exact Design: The configuration you build carries into the cart, so you check out the exact pair you designed.
    - 👉 Product Catalog & Categories: Browse sneakers by category, with product data managed in the Wix store backend.
    - 👉 Cart & Checkout: A full cart and checkout flow powered by Wix eCommerce.
    - 👉 Member Accounts: Shoppers can sign up, log in and manage their accounts.
    - 👉 Owner Dashboard: Store owners manage products, orders and the business from a dedicated dashboard.
    - 👉 SEO Ready: Server-rendered pages with SEO metadata managed through Wix.
    - 👉 Funnel Analytics & Session Replays: See exactly where shoppers drop off and replay their sessions to understand why.
    - 👉 A/B Testing: Run experiments to measure whether the 3D experience drives more sales.
    - 👉 Optimized 3D Models: A built-in script compresses and optimizes the 3D models and textures so they load fast in the browser.
    - 👉 Near-Zero JavaScript Pages: Astro ships static HTML and only hydrates the 3D customizer, keeping pages fast.

## setup

### wix

- create account in wix website
- `npm create @wix/new@latest headless`
  - start with `blank` template
  - Visit site https://headless-wtkffqcosry-honggzb-1407.wix-site-host.com
  - Open Business Manager https://manage.wix.com/dashboard/db450a11-dbdc-490b-bf83-976f01b940de
  - `cd honggzb`
  - `npm run dev`
  - install wix skills:
    - `npx skills add wix/skills`
    - https://dev.wix.com/docs/overview/ai-the-wix-platform/wix-skills

### setup AI flow and roles

- create `prompts/template.md` and `prompts/readme.md`
- flow
  - knowledge
  - memory
  - plan
  - report

### opertions

- **design system**: colors, font types, spacing, components, ...
  - `build the design system exactly as shown in prompt-assets\wix-design-system.png`
  - `prompts\01-design-system.md` will created
- **home page**: wix data
  - `Build the complete home from prompt-assets/wix-home.png, the whole landing page from the header and hero down to the footer, using only our design system components. Use placeholder data shaped like the store data types the wix headless kit skill ships so we can swap in real wix data later. Match the design at desktop and phone width, then release it`
  - `explain how src/pages/index.astro is put together. Which parts run on the server, which parts ship Javascript to the browser, and why?`
  - `show me where the placeholder data's types come from, and what should break if a product in mock.ts was missing its price`
- **auth page**:
  - `build the sign in and create account pages from prompt-assets\wix-sign-in.png and prompt-assets\wix-sign-up.png , using only our design system components`
  - `include field validation, loading and error states, the password visibility toggle and the continue with google button, and make both pages work on phones`
  - `don't connect real sign in yet`
- **product page**
  - ``

> reference
- https://github.com/jsmastery-pro/kix
- https://jsmastery.com/video-kit/e2bdc49f-a8bd-43be-ba52-948e8bc62f0a
- https://jsmastery.com/skills
