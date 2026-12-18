# Next.js — Solved Question Bank (50 Questions)

*(Formatted for examination writing: each **3-mark** answer is structured to fill ~1 exam page, and each **6-mark** answer is structured to fill ~2 exam pages when written with a one-line gap between points.)*

---

## Part 1 — Foundations

### 01. Introduction to Next.js

### **Q1.** What is Next.js? Explain any four of its key features, giving a suitable example of each. **[3]**

**Answer:**

**What is Next.js?**
* Next.js is an open-source, full-stack **React framework** developed by Vercel for building fast, SEO-friendly, production-ready web applications.
* It extends React by adding server-side rendering, file-based routing, API endpoints, caching, and built-in performance optimizations out of the box.

**Four Key Features of Next.js:**
1. **File-Based Routing:**
   * Routes are created automatically based on folders and `page.tsx` files inside the `app/` directory.
   * *Example:* Creating `app/about/page.tsx` automatically creates the `/about` URL without manually configuring a router.
2. **Server-Side Rendering (SSR) & Static Site Generation (SSG):**
   * Pages can be pre-rendered into complete HTML on the server before reaching the browser, improving SEO and initial load speed.
   * *Example:* A blog post pre-rendered at build time (SSG) or a live user dashboard rendered per request (SSR).
3. **Built-in Image & Font Optimization:**
   * Provides `<Image>` (`next/image`) and `next/font` to automatically resize images, convert to WebP/AVIF, lazy-load, and prevent layout shifts.
   * *Example:* `<Image src="/hero.jpg" width={800} height={400} alt="Hero" />`.
4. **Full-Stack Backend Capabilities (Route Handlers & Server Actions):**
   * Developers can write backend API endpoints (`route.ts`) and server mutations (`"use server"`) inside the same project.
   * *Example:* Creating `app/api/products/route.ts` to expose a `GET` and `POST` REST API.

---

### **Q2.** What is the difference between a library and a framework? Explain why React is called a library and Next.js is called a framework, with examples. **[3]**

**Answer:**

**Difference Between a Library and a Framework:**
* The core difference is **Inversion of Control (who calls whom)**.
* **Library:** A collection of reusable functions/components that **your code calls** whenever needed. You control the application architecture and flow.
* **Framework:** Provides a complete structure and rules where the **framework calls your code** at specific lifecycle points. It dictates folder structure, routing, and build setup.

| Feature | Library (React) | Framework (Next.js) |
| :--- | :--- | :--- |
| **Control Flow** | Developer controls the flow and calls the library. | Framework controls the flow and calls developer code. |
| **Scope** | Solves one specific problem (building UI). | Solves full application needs (routing, SSR, API, SEO). |
| **Setup** | Requires adding third-party packages for routing/SSR. | Comes with built-in conventions and tools. |

**Why React is a Library:**
* React focuses strictly on building user interfaces using components and state.
* *Example:* In plain React, you must separately install `react-router-dom` for routing and `react-helmet` for SEO tags.

**Why Next.js is a Framework:**
* Next.js enforces a specific structure (`app/layout.tsx`, `page.tsx`, `route.ts`) and automatically manages routing, bundling, server rendering, and optimization.
* *Example:* Placing `page.tsx` inside `app/contact/` causes Next.js to automatically register and render `/contact`.

---

### **Q3.** What problems does a traditional React single-page application (SPA) have? How does Next.js solve them? **[3]**

**Answer:**

**Problems in a Traditional React SPA:**
1. **Poor SEO (Empty Initial HTML):**
   * The server sends an almost empty HTML file (`<div id="root"></div>`) and a large JavaScript bundle. Search engine crawlers may struggle to index dynamic content properly.
2. **Slow Initial Page Load (Blank Screen):**
   * Users see a blank white screen or spinner until the browser downloads, parses, and executes the entire JavaScript bundle and fetches API data.
3. **No Built-in Routing or Backend:**
   * Developers must manually install and configure external routers, state/data libraries, and a separate backend server for APIs.
4. **Heavy Client-Side JavaScript Bundle:**
   * All component code and libraries are shipped to the browser, slowing down low-end mobile devices.

**How Next.js Solves These Problems:**
1. **Pre-rendering (SSR & SSG):** Sends fully populated HTML from the server on the first request, giving instant visibility and strong SEO.
2. **React Server Components (RSC):** Runs heavy logic and data fetching on the server so zero server-component JavaScript is sent to the browser.
3. **Built-in File-Based Routing & Full-Stack APIs:** Provides `app/` routing, `route.ts` API endpoints, and Server Actions out of the box.
4. **Automatic Code Splitting & Asset Optimization:** Loads only the JavaScript needed for the current page and optimizes images/fonts automatically.

---

### 02. Project Setup & Structure

### **Q4.** What is the `public/` folder? How are the files inside it accessed in the browser? Explain with an example. **[3]**

**Answer:**

**What is the `public/` Folder?**
* The `public/` folder is a special directory located at the root of a Next.js project used to store **static assets** that do not need processing by the bundler.
* Common files placed in `public/` include images, logos, `favicon.ico`, PDFs, `robots.txt`, and downloadable documents.

**How Files Inside `public/` Are Accessed:**
* Next.js serves every file inside `public/` directly from the **base URL (`/`)** of the application.
* You **never** include `/public` in the URL path; writing `/public/logo.png` will result in a `404 Not Found` error.
* *Rule:* Do not create a file in `public/` with the exact same path as a route in `app/`, as they will conflict.

**Example:**
* Suppose you place an image at: `public/images/logo.png`
* In the browser, it is accessed at: `http://localhost:3000/images/logo.png`
* In a React component, it is referenced as:
```tsx
import Image from "next/image";

export default function Header() {
  return <Image src="/images/logo.png" alt="Site Logo" width={120} height={40} />;
}
```

---

### **Q5.** With a suitable diagram, explain the folder and file structure of a Next.js App Router project, and describe the purpose of each important folder and configuration file. **[6]**

**Answer:**

#### 1. Folder and File Structure Diagram
```text
my-next-app/
├── app/                      # Core App Router directory (routes & UI)
│   ├── layout.tsx            # Root layout (required: <html> and <body>)
│   ├── page.tsx              # Home page route ("/")
│   ├── globals.css           # Global CSS / Tailwind imports
│   ├── loading.tsx           # Loading UI fallback (Suspense)
│   ├── error.tsx             # Error boundary UI ("use client")
│   ├── not-found.tsx         # Custom 404 page
│   ├── about/
│   │   └── page.tsx          # Static route ("/about")
│   └── api/
│       └── products/
│           └── route.ts      # Backend API Route Handler ("/api/products")
├── components/               # Reusable UI components (Navbar, Button, etc.)
├── lib/                      # Utility functions, DB helpers, Zod schemas
├── public/                   # Static assets served from "/" (logo.png, etc.)
├── proxy.ts                  # Request interception (Next.js 16)
├── .env.local                # Local environment variables (secrets)
├── next.config.ts            # Next.js framework configuration
├── tsconfig.json             # TypeScript compiler configuration
└── package.json              # Dependencies and scripts (dev, build, start)
```

#### 2. Purpose of Important Folders
1. **`app/`:** The heart of the App Router. Every folder represents a URL segment, and special files (`page.tsx`, `layout.tsx`, `route.ts`) define pages, shared layouts, and API endpoints.
2. **`public/`:** Stores static files (images, icons, PDFs) served directly at the root URL (`/`).
3. **`components/`:** Holds reusable UI pieces (e.g., `Header.tsx`, `ProductCard.tsx`) shared across multiple pages.
4. **`lib/`:** Contains non-UI helper code such as database connection utilities, validation schemas, and formatting functions.

#### 3. Purpose of Important Special & Configuration Files
1. **`app/layout.tsx`:** The mandatory Root Layout that wraps the entire application and defines the `<html>` and `<body>` tags.
2. **`app/page.tsx`:** Makes a folder publicly accessible as a web page; `app/page.tsx` renders `/`.
3. **`next.config.ts`:** Configures Next.js behavior such as allowed external image domains (`images.remotePatterns`), redirects, and compiler options.
4. **`.env.local`:** Stores local environment secrets (e.g., `DATABASE_URL`). Variables prefixed with `NEXT_PUBLIC_` are exposed to the browser; others remain server-only.
5. **`package.json`:** Lists project dependencies (`next`, `react`, `react-dom`) and scripts (`npm run dev`, `npm run build`, `npm start`).
6. **`tsconfig.json`:** Configures TypeScript settings and path aliases (such as `@/*` pointing to the project root or `src/`).

---

### **Q6.** Compare the Pages Router and the App Router with a folder structure of each. Explain the special files used in each router, and when each router should be used. **[6]**

**Answer:**

#### 1. Overview
Next.js supports two routing systems: the legacy **Pages Router** (`pages/`) and the modern **App Router** (`app/`), which is the recommended default in Next.js 13–16+.

#### 2. Folder Structure Comparison
```text
# Pages Router (Legacy)                # App Router (Modern)
pages/                                 app/
├── _app.tsx        (Global wrapper)   ├── layout.tsx      (Root layout)
├── _document.tsx   (HTML/Body)        ├── page.tsx        ("/")
├── index.tsx       ("/")              ├── loading.tsx     (Suspense UI)
├── about.tsx       ("/about")         ├── error.tsx       (Error boundary)
├── products/                          ├── not-found.tsx   (404 page)
│   └── [id].tsx    ("/products/1")    ├── about/
└── api/                               │   └── page.tsx    ("/about")
    └── users.ts    ("/api/users")     ├── products/[id]/
                                       │   └── page.tsx    ("/products/1")
                                       └── api/users/
                                           └── route.ts    ("/api/users")
```

#### 3. Special Files in Each Router
* **Pages Router Special Files:**
  * `_app.tsx`: Wraps all pages to share global CSS and state.
  * `_document.tsx`: Customizes the `<html>` and `<body>` tags.
  * `404.tsx` / `500.tsx`: Custom error pages.
  * `pages/api/*.ts`: API routes using `(req, res)` handlers.
* **App Router Special Files:**
  * `layout.tsx`: Persistent shared UI (root layout holds `<html>` and `<body>`).
  * `page.tsx`: Unique UI for a route segment.
  * `loading.tsx`: Automatic React `<Suspense>` loading fallback.
  * `error.tsx` & `global-error.tsx`: Segment-level and root-level error boundaries.
  * `not-found.tsx`: Custom 404 UI triggered by `notFound()`.
  * `route.ts`: Web-standard `Request`/`Response` API Route Handlers.

#### 4. Key Differences Table
| Feature | Pages Router | App Router |
| :--- | :--- | :--- |
| **Root Directory** | `pages/` | `app/` |
| **Default Components** | All components are Client Components. | Server Components by default (`"use client"` opt-in). |
| **Data Fetching** | `getStaticProps`, `getServerSideProps`. | `async`/`await` directly inside Server Components. |
| **Layouts** | Single global `_app.tsx`; manual nested layouts. | Built-in nested, persistent `layout.tsx` per folder. |
| **Mutations** | API Routes only. | Server Actions (`"use server"`) + Route Handlers. |

#### 5. When to Use Each Router
* **Use App Router:** For **all new Next.js projects** to benefit from React Server Components, smaller client bundles, streaming `<Suspense>`, nested layouts, and Server Actions.
* **Use Pages Router:** Only when **maintaining existing legacy applications** that already rely heavily on `pages/` or third-party libraries not yet compatible with Server Components.

---

### 03. Routing and Navigation

### **Q7.** What is the difference between catch-all `[...slug]` and optional catch-all `[[...slug]]` routes? Give example URLs that each one matches. **[3]**

**Answer:**

**Difference Between `[...slug]` and `[[...slug]]`:**
* Both routes match **multiple nested URL segments** and expose them to the page as an array of strings (`slug`).
* **Catch-all Route (`[...slug]`):** Requires **at least one** segment after the parent folder. It does **not** match the base parent URL itself.
* **Optional Catch-all Route (`[[...slug]]`):** Matches **zero or more** segments. It matches both the base parent URL (where `slug` is `undefined`) and any number of nested segments.

| Route File | Matches `/docs`? | Matches `/docs/intro`? | Matches `/docs/react/hooks`? |
| :--- | :--- | :--- | :--- |
| `app/docs/[...slug]/page.tsx` | **No** (404) | Yes (`["intro"]`) | Yes (`["react", "hooks"]`) |
| `app/docs/[[...slug]]/page.tsx` | **Yes** (`undefined`) | Yes (`["intro"]`) | Yes (`["react", "hooks"]`) |

**Example:**
* For `app/shop/[...slug]/page.tsx`:
  * Matches `/shop/electronics` $\rightarrow$ `slug = ["electronics"]`
  * Matches `/shop/electronics/laptops/gaming` $\rightarrow$ `slug = ["electronics", "laptops", "gaming"]`
  * Does **not** match `/shop`.
* For `app/shop/[[...slug]]/page.tsx`:
  * Matches `/shop` $\rightarrow$ `slug = undefined` (can display all products).
  * Also matches `/shop/electronics/laptops`.

---

### **Q8.** What are route groups `(group)`? Explain how they help organize routes without changing the URL, with a folder structure. **[3]**

**Answer:**

**What Are Route Groups?**
* A **route group** is created by wrapping a folder name in parentheses, such as `(auth)` or `(shop)`.
* Next.js **omits** the parenthesized folder name from the final URL path, allowing developers to logically group related routes or apply separate layouts without affecting URLs.

**Key Benefits:**
1. **Clean Project Organization:** Group pages by feature (e.g., `(marketing)`, `(auth)`, `(dashboard)`) while keeping clean URLs.
2. **Multiple Layouts Without URL Prefixes:** Each route group can have its own `layout.tsx` (e.g., `(auth)` has a centered card layout without a navbar, while `(shop)` has a full header and footer).

**Folder Structure Example:**
```text
app/
├── (auth)/
│   ├── layout.tsx        # Minimal auth layout (no navbar)
│   ├── login/
│   │   └── page.tsx      # URL: /login  (NOT /auth/login)
│   └── register/
│       └── page.tsx      # URL: /register
└── (shop)/
    ├── layout.tsx        # Main shop layout (with navbar & footer)
    ├── cart/
    │   └── page.tsx      # URL: /cart   (NOT /shop/cart)
    └── checkout/
        └── page.tsx      # URL: /checkout
```

---

### **Q9.** What is the difference between the `<Link>` component and the HTML `<a>` tag? Why should `<Link>` be used for navigation inside a Next.js application? **[3]**

**Answer:**

**Difference Between `<Link>` and `<a>`:**
| Feature | `<Link>` (`next/link`) | HTML `<a>` Tag |
| :--- | :--- | :--- |
| **Navigation Type** | **Client-side navigation** (SPA-like transition). | **Full-page browser reload** from the server. |
| **Speed** | Very fast; fetches only the new route's payload. | Slower; reloads HTML, CSS, and JS from scratch. |
| **Prefetching** | Automatically prefetches linked routes in the background. | No automatic prefetching. |
| **Layout & State** | Preserves shared layout state (e.g., search input, scroll). | Destroys all React state on every click. |

**Why `<Link>` Should Be Used for Internal Navigation:**
1. **Instant Page Transitions:** Because `<Link>` prefetches visible routes in production, clicking a link feels instantaneous.
2. **State Preservation:** Shared layouts (`layout.tsx`) stay mounted, keeping navbar inputs, audio players, or sidebar states intact.
3. **Lower Bandwidth Usage:** Only the changed page segment is downloaded instead of re-downloading the entire document and scripts.
4. *(Note: Standard `<a>` tags should still be used for external websites like `https://google.com`.)*

---

### **Q10.** Explain file-based routing in the App Router with folder structures and examples. Your answer should cover: (i) static routes and nested routes, (ii) dynamic routes such as `[id]`, and how the page reads the route parameter, (iii) catch-all `[...slug]` and optional catch-all `[[...slug]]` routes, (iv) navigation using `<Link>` and `useRouter()`. **[6]**

**Answer:**

#### 1. Overview of File-Based Routing
In the Next.js App Router, every folder inside `app/` maps to a URL segment. A route becomes publicly accessible only when it contains a `page.tsx` file.

#### (i) Static Routes and Nested Routes
* **Static Routes:** Fixed folder names map directly to URLs.
* **Nested Routes:** Folders placed inside other folders create multi-level URL paths.
```text
app/
├── page.tsx                  # "/"
├── about/
│   └── page.tsx              # "/about"
└── dashboard/
    ├── page.tsx              # "/dashboard"
    └── settings/
        └── page.tsx          # "/dashboard/settings" (Nested route)
```

#### (ii) Dynamic Routes (`[id]`) and Reading Parameters
* Wrapping a folder name in square brackets (`[id]`) creates a dynamic segment that matches any value (e.g., `/products/101`, `/products/abc`).
* In Next.js 15/16, `params` is a Promise and must be awaited inside the `async` page component:
```tsx
// app/products/[id]/page.tsx
export default async function ProductPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  return <h1>Product Details for ID: {id}</h1>;
}
```

#### (iii) Catch-All `[...slug]` and Optional Catch-All `[[...slug]]` Routes
* **Catch-all (`app/docs/[...slug]/page.tsx`):** Matches 1 or more segments (`/docs/a`, `/docs/a/b`) and returns `slug` as an array `["a", "b"]`. Does **not** match `/docs`.
* **Optional Catch-all (`app/docs/[[...slug]]/page.tsx`):** Matches 0 or more segments, including `/docs` itself (where `slug` is `undefined`).

#### (iv) Navigation Using `<Link>` and `useRouter()`
1. **Declarative Navigation with `<Link>`:** Used for clickable links in JSX with automatic prefetching and client-side transitions.
   ```tsx
   import Link from "next/link";
   <Link href="/products/101">View Product</Link>
   ```
2. **Programmatic Navigation with `useRouter()`:** Used inside Client Components (`"use client"`) after events like login or form submission.
   ```tsx
   "use client";
   import { useRouter } from "next/navigation";

   export default function LoginButton() {
     const router = useRouter();
     return (
       <button onClick={() => router.replace("/dashboard")}>
         Go to Dashboard
       </button>
     );
   }
   ```
   * `router.push("/path")` adds to history; `router.replace("/path")` replaces current history entry; `router.back()` goes back.

---

### 04. Layouts

### **Q11.** What is layout persistence? What stays the same when a user moves between pages that share a layout? **[3]**

**Answer:**

**What is Layout Persistence?**
* **Layout persistence** is a core feature of the Next.js App Router where a `layout.tsx` component **remains mounted** and is **not re-rendered** when a user navigates between sibling or child pages that share it.
* Only the `{children}` slot (the inner `page.tsx`) swaps out during navigation.
* *(In contrast, `template.tsx` re-mounts on every navigation.)*

**What Stays the Same During Navigation:**
1. **React State:** Any `useState` values inside the layout (such as an open/closed sidebar toggle, a search bar's typed text, or a shopping cart drawer state) are preserved.
2. **DOM Elements & Scroll Position:** Shared UI elements like the top navigation bar, sidebar menu, and footer stay in place without flickering or losing scroll position.
3. **Active Media / Connections:** An audio/video player or WebSocket connection placed in a shared layout continues running uninterrupted while the user browses different pages.

---

### **Q12.** How is a nested layout created? Explain with an example of a dashboard layout that has a sidebar. **[3]**

**Answer:**

**How a Nested Layout Is Created:**
* A nested layout is created by placing a `layout.tsx` file inside a specific route folder (such as `app/dashboard/layout.tsx`).
* Next.js automatically wraps that folder's `page.tsx` and all of its child routes inside the nested layout, which itself is wrapped inside the Root Layout (`app/layout.tsx`).
* Unlike the root layout, a nested layout **must not** contain `<html>` or `<body>` tags; it simply returns JSX wrapping `{children}`.

**Example: Dashboard Layout with a Sidebar**
```tsx
// app/dashboard/layout.tsx
import Link from "next/link";

export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div style={{ display: "flex", minHeight: "100vh" }}>
      <aside style={{ width: "220px", padding: "20px", background: "#f4f4f4" }}>
        <h3>Dashboard Menu</h3>
        <nav>
          <Link href="/dashboard">Overview</Link><br />
          <Link href="/dashboard/analytics">Analytics</Link><br />
          <Link href="/dashboard/settings">Settings</Link>
        </nav>
      </aside>
      <main style={{ flex: 1, padding: "20px" }}>{children}</main>
    </div>
  );
}
```
* Visiting `/dashboard/settings` renders: `RootLayout` $\rightarrow$ `DashboardLayout` $\rightarrow$ `SettingsPage`.

---

### **Q13.** What are layouts in the Next.js App Router? Explain the root layout and nested layouts with suitable examples and a folder structure. **[6]**

**Answer:**

#### 1. What Are Layouts in the App Router?
* A **layout** (`layout.tsx`) is a shared UI wrapper rendered across multiple pages.
* Layouts accept a `children` prop, which Next.js populates with the active child `page.tsx` or another nested `layout.tsx`.
* Layouts are **persistent**: when navigating between pages sharing a layout, the layout keeps its React state and does not re-mount.

#### 2. Folder Structure
```text
app/
├── layout.tsx                # Root Layout (applies to ENTIRE app)
├── page.tsx                  # "/" (uses Root Layout)
└── dashboard/
    ├── layout.tsx            # Nested Layout (applies ONLY to /dashboard/*)
    ├── page.tsx              # "/dashboard"
    └── profile/
        └── page.tsx          # "/dashboard/profile"
```

#### 3. Root Layout (`app/layout.tsx`)
* **Mandatory:** Every App Router project must have a top-level `app/layout.tsx`.
* **HTML Shell:** It is the only layout that must define the `<html>` and `<body>` tags.
* **Global Elements:** Ideal for global CSS (`globals.css`), fonts (`next/font`), global metadata, and a site-wide Navbar/Footer.
```tsx
// app/layout.tsx
import "./globals.css";

export const metadata = { title: "My Next.js App" };

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <header>Global Site Navbar</header>
        {children}
        <footer>Global Site Footer</footer>
      </body>
    </html>
  );
}
```

#### 4. Nested Layouts (`app/dashboard/layout.tsx`)
* **Scoped UI:** Created inside any subfolder to provide section-specific UI (e.g., a dashboard sidebar or account tabs).
* **Composition:** Nested layouts automatically compose inside parent layouts. They must **not** include `<html>` or `<body>` tags.
```tsx
// app/dashboard/layout.tsx
export default function DashboardLayout({ children }: { children: React.ReactNode }) {
  return (
    <section className="dashboard-wrapper">
      <aside>Dashboard Sidebar</aside>
      <div>{children}</div>
    </section>
  );
}
```
* **Resulting Hierarchy for `/dashboard/profile`:** `RootLayout` $\rightarrow$ `DashboardLayout` $\rightarrow$ `ProfilePage`.

---

## Part 2 — Rendering & Data

### 05. Server & Client Components

### **Q14.** Explain Server Components and Client Components with an example of each. When should you use a Client Component instead of a Server Component? **[3]**

**Answer:**

**Server Components (Default in App Router):**
* Render exclusively on the server and send rendered HTML/RSC payload to the browser with **zero component JavaScript** added to the client bundle.
* Can be `async`, directly query databases, and safely use secret API keys.
```tsx
// app/posts/page.tsx (Server Component)
export default async function PostsPage() {
  const res = await fetch("https://api.example.com/posts");
  const posts = await res.json();
  return <ul>{posts.map((p: any) => <li key={p.id}>{p.title}</li>)}</ul>;
}
```

**Client Components (`"use client"`):**
* Marked with `"use client"` at the top of the file; hydrated and interactive in the browser.
```tsx
"use client";
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>Count: {count}</button>;
}
```

**When to Use a Client Component:**
1. When you need **interactivity and event listeners** (`onClick`, `onChange`, `onSubmit`).
2. When you need **React Hooks** (`useState`, `useEffect`, `useActionState`, `useRouter`).
3. When you need **Browser APIs** (`window`, `document`, `localStorage`, geolocation).

---

### **Q15.** What is the `"use client"` directive? Explain with an example why hooks such as `useState` and event handlers such as `onClick` can be used only in Client Components. **[3]**

**Answer:**

**What is the `"use client"` Directive?**
* `"use client"` is a special React directive placed at the **very top of a file** (before any `import` statements) to declare a boundary between Server and Client code.
* Any component defined in that file—and any child component it imports—becomes part of the **client JavaScript bundle** sent to the browser.

**Why `useState` and `onClick` Work Only in Client Components:**
* **Server Components run once on the server** to produce static output and have no live browser environment, DOM event loop, or persistent memory per user click.
* **`useState`** requires a live React runtime in the browser to store changing values and trigger re-renders.
* **`onClick`** attaches a JavaScript event listener to a browser DOM node, which only exists after client-side hydration.
* Attempting to use `useState` or `onClick` in a Server Component causes a build/runtime error.

**Example:**
```tsx
"use client"; // Required for useState and onClick
import { useState } from "react";

export default function LikeButton() {
  const [liked, setLiked] = useState(false);
  return (
    <button onClick={() => setLiked(!liked)}>
      {liked ? "Liked ❤️" : "Like 🤍"}
    </button>
  );
}
```

---

### **Q16.** How can a Server Component pass data to a Client Component? What kind of data can be passed as props? **[3]**

**Answer:**

**How a Server Component Passes Data to a Client Component:**
* A Server Component fetches data on the server (using `async`/`await` or a database query) and renders the Client Component directly, passing the fetched data as **standard JSX props**.
```tsx
// app/products/page.tsx (Server Component)
import AddToCartButton from "@/components/AddToCartButton";

export default async function ProductPage() {
  const product = { id: 101, name: "Wireless Mouse", price: 1499 };
  return (
    <div>
      <h1>{product.name}</h1>
      <AddToCartButton product={product} />
    </div>
  );
}
```

**What Kind of Data Can Be Passed as Props?**
* Because data must cross the network boundary from Server to Browser, props must be **serializable** (convertible to JSON/RSC format):
  * **Allowed:** Strings, numbers, booleans, `null`, `undefined`, plain objects, arrays, Dates, and Server Actions.
  * **Not Allowed:** Regular JavaScript functions (event handlers), class instances, live database connections, or `Symbol`s.
  * **Security Rule:** Never pass sensitive secrets (like `DATABASE_URL` or private API keys) as props to a Client Component, as they will be exposed in the browser.

---

### 06. Data Fetching & UI States

### **Q17.** Explain the special files `loading.tsx`, `error.tsx` and `not-found.tsx` with an example of each, and state when each one is shown to the user. **[3]**

**Answer:**

1. **`loading.tsx` (Loading State):**
   * **When shown:** Displayed automatically while an `async` Server Component page is fetching data (Next.js wraps the page in `<Suspense>`).
   * **Example:**
     ```tsx
     // app/products/loading.tsx
     export default function Loading() {
       return <p>Loading products...</p>;
     }
     ```
2. **`error.tsx` (Error Boundary):**
   * **When shown:** Displayed when an unexpected runtime error is thrown inside a route segment or its children. It **must** be a Client Component (`"use client"`) and receives `error` and `reset`.
   * **Example:**
     ```tsx
     // app/products/error.tsx
     "use client";
     export default function Error({ error, reset }: { error: Error; reset: () => void }) {
       return (
         <div>
           <p>Something went wrong: {error.message}</p>
           <button onClick={() => reset()}>Try Again</button>
         </div>
       );
     }
     ```
3. **`not-found.tsx` (404 State):**
   * **When shown:** Displayed when a user visits a non-existent URL or when a Server Component explicitly calls `notFound()` from `next/navigation`.
   * **Example:**
     ```tsx
     // app/not-found.tsx
     export default function NotFound() {
       return <h1>404 — Page or Product Not Found</h1>;
     }
     ```

---

### **Q18.** What is the difference between server-side and client-side data fetching? Explain with an example of each, and state which one is preferred for loading the initial data of a page. **[3]**

**Answer:**

**Difference Between Server-Side and Client-Side Data Fetching:**
| Feature | Server-Side Fetching | Client-Side Fetching |
| :--- | :--- | :--- |
| **Where It Runs** | On the server (`async` Server Component). | In the browser (`useEffect` + `fetch`). |
| **Security** | Can safely use secret API keys & DB directly. | Cannot hide secrets; must call public APIs. |
| **SEO & Speed** | Data is already in the initial HTML (great SEO). | Browser loads empty shell first, then fetches. |

**Server-Side Example:**
```tsx
// Server Component
export default async function UsersPage() {
  const res = await fetch("https://api.example.com/users");
  const users = await res.json();
  return <div>Total Users: {users.length}</div>;
}
```

**Client-Side Example:**
```tsx
"use client";
import { useEffect, useState } from "react";

export default function LiveSearch() {
  const [data, setData] = useState([]);
  useEffect(() => {
    fetch("/api/users").then((r) => r.json()).then(setData);
  }, []);
  return <div>Total Users: {data.length}</div>;
}
```

**Which Is Preferred for Initial Page Data?**
* **Server-side data fetching** is strongly preferred for initial page data because it eliminates client-side loading waterfalls, keeps secrets safe, reduces client JS, and delivers complete SEO-ready HTML immediately.

---

### **Q19.** What is `<Suspense>`? How is it used to show a loading UI for one slow section of a page? Explain with an example. **[3]**

**Answer:**

**What is `<Suspense>`?**
* `<Suspense>` is a built-in React component that lets you display a **fallback UI** (like a skeleton or spinner) while an `async` child component finishes loading data.
* In Next.js App Router, `<Suspense>` enables **streaming**: fast parts of a page render immediately while slow sections stream in as soon as their data arrives.

**Showing Loading UI for One Slow Section:**
* Instead of blocking the entire page with `loading.tsx`, wrap **only the slow `async` Server Component** inside `<Suspense fallback={...}>`.
* Content outside `<Suspense>` renders right away without waiting.

**Example:**
```tsx
import { Suspense } from "react";
import SlowReviews from "@/components/SlowReviews";

export default async function ProductPage() {
  const product = await fetchProductDetails(); // Fast fetch

  return (
    <div>
      <h1>{product.title}</h1>
      <p>Price: ₹{product.price}</p>

      {/* Only the slow reviews section shows a fallback */}
      <Suspense fallback={<p>Loading customer reviews...</p>}>
        <SlowReviews productId={product.id} />
      </Suspense>
    </div>
  );
}
```

---

### **Q20.** Explain data fetching in Server Components with examples. Cover fetching data with `async`/`await`, fetching independent data in parallel, showing a loading UI with `loading.tsx` and `<Suspense>`, and handling errors and missing data. **[6]**

**Answer:**

#### 1. Fetching Data with `async`/`await`
In the App Router, Server Components can be declared `async`, allowing you to `await` `fetch()` or database queries directly without `useEffect` or `useState`.
```tsx
// app/products/page.tsx
export default async function ProductsPage() {
  const res = await fetch("https://api.example.com/products");
  const products = await res.json();
  return <ul>{products.map((p: any) => <li key={p.id}>{p.name}</li>)}</ul>;
}
```

#### 2. Fetching Independent Data in Parallel
Using sequential `await` calls creates a **request waterfall** (waiting for request 1 before starting request 2). To fetch independent data simultaneously, use **`Promise.all()`**:
```tsx
export default async function DashboardPage() {
  const [user, orders] = await Promise.all([
    fetch("https://api.example.com/user").then((r) => r.json()),
    fetch("https://api.example.com/orders").then((r) => r.json()),
  ]);
  return <h1>Welcome {user.name} — {orders.length} Orders</h1>;
}
```

#### 3. Showing Loading UI (`loading.tsx` & `<Suspense>`)
* **Route-level loading (`loading.tsx`):** Placing `loading.tsx` in a folder automatically wraps `page.tsx` in a `<Suspense>` boundary, showing a skeleton while the whole page loads.
* **Component-level loading (`<Suspense>`):** Wrapping a single slow component streams it independently:
```tsx
<Suspense fallback={<p>Loading recommendations...</p>}>
  <RecommendedProducts />
</Suspense>
```

#### 4. Handling Errors and Missing Data
* **Missing Data (404):** If a requested item does not exist (`!res.ok` or `null`), call `notFound()` from `next/navigation` to render the nearest `not-found.tsx`.
* **Unexpected Errors:** If an error is thrown (e.g., network failure), the nearest `error.tsx` (a `"use client"` component receiving `error` and `reset`) catches it and lets the user retry.
```tsx
import { notFound } from "next/navigation";

export default async function ProductDetail({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const res = await fetch(`https://api.example.com/products/${id}`);
  if (res.status === 404) notFound(); // Triggers not-found.tsx
  if (!res.ok) throw new Error("Failed to load product"); // Triggers error.tsx
  const product = await res.json();
  return <h1>{product.name}</h1>;
}
```

---

### 07. Rendering

### **Q21.** What is the difference between static rendering and dynamic rendering? Give two examples of pages for each. **[3]**

**Answer:**

**Difference Between Static and Dynamic Rendering:**
| Feature | Static Rendering (Default) | Dynamic Rendering |
| :--- | :--- | :--- |
| **When HTML Is Built** | Once at **build time** (or via background revalidation). | On the server **at request time** for every visitor. |
| **Speed & Caching** | Extremely fast; cached and served from a CDN. | Slightly slower; cannot be globally cached per user. |
| **Triggers** | No dynamic functions used (default behavior). | Triggered by `cookies()`, `headers()`, `searchParams`, `cache: "no-store"`, or `export const dynamic = "force-dynamic"`. |

**Two Examples of Static Rendering:**
1. **Company About Us / Terms of Service Page:** Content is identical for every visitor and rarely changes.
2. **Marketing Landing Page or Documentation Page:** Pre-built HTML loads instantaneously worldwide.

**Two Examples of Dynamic Rendering:**
1. **User Profile / Account Dashboard:** Shows personalized data based on the logged-in user's session cookie.
2. **Shopping Cart / Live Search Results Page:** Depends on real-time user state and URL query parameters (`?q=laptop`).

---

### **Q22.** What is Incremental Static Regeneration (ISR)? Explain with an example of a blog page that updates every hour. **[3]**

**Answer:**

**What is Incremental Static Regeneration (ISR)?**
* **ISR** allows you to update static pages **after** you have built and deployed your site, without rebuilding the entire application.
* It uses a **stale-while-revalidate** strategy:
  1. Visitors receive the cached static page instantly.
  2. Once the revalidation interval expires, the **next visitor** still sees the old cached page immediately, while Next.js regenerates a fresh page in the background.
  3. Once regeneration completes, all subsequent visitors receive the updated page.

**Example: Blog Page Updating Every Hour (3600 Seconds)**
```tsx
// app/blog/page.tsx
export const revalidate = 3600; // Revalidate at most once every 1 hour

export default async function BlogPage() {
  const res = await fetch("https://api.example.com/posts");
  const posts = await res.json();

  return (
    <main>
      <h1>Latest Blog Posts</h1>
      {posts.map((post: any) => (
        <article key={post.id}>{post.title}</article>
      ))}
    </main>
  );
}
```
* *(Alternatively, you can configure per-request revalidation using `fetch(url, { next: { revalidate: 3600 } })`.)*

---

### **Q23.** What is `generateStaticParams`? Explain how it is used to pre-render dynamic routes, with an example. **[3]**

**Answer:**

**What is `generateStaticParams`?**
* `generateStaticParams()` is an exported `async` function used inside a **dynamic route** (such as `app/blog/[slug]/page.tsx`) to tell Next.js which parameter values should be **statically pre-rendered at build time**.
* It replaces `getStaticPaths` from the Pages Router.
* It returns an array of objects where each key matches the dynamic folder name.

**How It Works:**
* During `npm run build`, Next.js calls `generateStaticParams()`, receives the list of IDs/slugs, and generates a static HTML file for each one.

**Example:**
```tsx
// app/blog/[slug]/page.tsx
export async function generateStaticParams() {
  const posts = await fetch("https://api.example.com/posts").then((r) => r.json());
  return posts.map((post: { slug: string }) => ({
    slug: post.slug,
  }));
}

export default async function BlogPost({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  return <h1>Blog Post: {slug}</h1>;
}
```

---

### **Q24.** Explain the rendering methods in Next.js: Client-Side Rendering (CSR), Server-Side Rendering (SSR), Static Site Generation (SSG, including `generateStaticParams`) and Incremental Static Regeneration (ISR). For each method, explain how it works with an example and one suitable use case, and end with a comparison table. **[6]**

**Answer:**

#### 1. Client-Side Rendering (CSR)
* **How it works:** The server sends a minimal HTML shell and JavaScript bundle. The browser runs JavaScript (`"use client"` + `useEffect`) to fetch data and build the UI.
* **Example:**
  ```tsx
  "use client";
  useEffect(() => { fetch("/api/stats").then(r => r.json()).then(setStats); }, []);
  ```
* **Use Case:** Interactive admin charts or private tools that do not require SEO.

#### 2. Server-Side Rendering (SSR / Dynamic Rendering)
* **How it works:** HTML is generated fresh on the server for **every incoming request**. Triggered by `cookies()`, `headers()`, `cache: "no-store"`, or `export const dynamic = "force-dynamic"`.
* **Example:**
  ```tsx
  export const dynamic = "force-dynamic";
  export default async function Dashboard() {
    const res = await fetch("https://api.example.com/me", { cache: "no-store" });
    return <h1>Dashboard</h1>;
  }
  ```
* **Use Case:** Personalized user dashboards or real-time banking/order status pages.

#### 3. Static Site Generation (SSG)
* **How it works:** HTML is generated **once at build time** (`npm run build`) and served from a CDN. For dynamic routes like `[slug]`, `generateStaticParams()` supplies the list of paths to pre-build.
* **Example:**
  ```tsx
  export async function generateStaticParams() {
    return [{ slug: "intro" }, { slug: "setup" }];
  }
  ```
* **Use Case:** Documentation sites, About pages, and static marketing pages.

#### 4. Incremental Static Regeneration (ISR)
* **How it works:** Static pages are cached and served instantly, then regenerated in the background after a set `revalidate` interval without a full rebuild.
* **Example:** `export const revalidate = 300;` (updates at most once every 5 minutes).
* **Use Case:** Large e-commerce product catalogs or news portals whose prices/articles update periodically.

#### 5. Comparison Table
| Method | When HTML Is Built | Speed | Data Freshness | SEO | Best Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CSR** | In the browser | Slow initial | Real-time | Poor | Private interactive widgets |
| **SSR** | On every request | Moderate | Always fresh | Excellent | User dashboards, checkout |
| **SSG** | At build time | Fastest (CDN) | Static until rebuild | Excellent | Blogs, docs, landing pages |
| **ISR** | Build time + background | Fastest (CDN) | Fresh after interval | Excellent | E-commerce catalogs, news |

---

### 08. Caching & Revalidation

### **Q25.** What is the difference between `revalidatePath()` and `revalidateTag()`? When should each one be used? **[3]**

**Answer:**

**Difference Between `revalidatePath()` and `revalidateTag()`:**
Both functions (imported from `next/cache`) perform **on-demand revalidation** inside Server Actions or Route Handlers, but they target cached data differently:

| Feature | `revalidatePath(path)` | `revalidateTag(tag)` |
| :--- | :--- | :--- |
| **Target** | Clears cache for a **specific URL path** (e.g., `"/products"`). | Clears cache for **all `fetch` requests** tagged with a label (e.g., `"products"`). |
| **Setup Needed** | No extra setup on `fetch()`. | Requires tagging fetches: `fetch(url, { next: { tags: ["products"] } })`. |
| **Scope** | Route-based (affects one route or layout). | Data-based (updates multiple routes sharing that data at once). |

**When to Use Each:**
* **Use `revalidatePath()`:** When a mutation affects only one known page (e.g., after creating a new todo on `/todos`, call `revalidatePath("/todos")`).
* **Use `revalidateTag()`:** When the same data appears across **multiple pages** (e.g., a product price appears on `/`, `/products`, and `/products/101` — tagging all of them with `"products"` lets a single `revalidateTag("products")` refresh every page).

---

### **Q26.** Explain the `fetch` cache options `cache: "force-cache"`, `cache: "no-store"` and `next: { revalidate }` with an example of each. **[3]**

**Answer:**

Next.js extends the native Web `fetch()` API with caching options to control how server-side data is stored and refreshed:

1. **`cache: "force-cache"` (Static / Cached):**
   * Stores the response in the Next.js Data Cache and reuses it across requests until manually revalidated or rebuilt.
   * *Example:*
     ```tsx
     const res = await fetch("https://api.example.com/categories", {
       cache: "force-cache",
     });
     ```
2. **`cache: "no-store"` (Dynamic / Never Cached):**
   * Completely skips the Data Cache and fetches fresh data from the origin server on **every single request**. Opts the route into dynamic rendering.
   * *Example:*
     ```tsx
     const res = await fetch("https://api.example.com/cart", {
       cache: "no-store",
     });
     ```
3. **`next: { revalidate: seconds }` (Time-Based ISR):**
   * Caches the response for the specified number of seconds, then regenerates it in the background when a new request arrives after expiry.
   * *Example:*
     ```tsx
     const res = await fetch("https://api.example.com/products", {
       next: { revalidate: 60 }, // Revalidate every 60 seconds
     });
     ```

---

### **Q27.** Explain caching and revalidation in Next.js. Your answer should cover: (i) what caching is and why Next.js caches data and pages, (ii) time-based revalidation using `export const revalidate`, with an example, (iii) on-demand revalidation using `revalidatePath()` and `revalidateTag()`, with an example of each, (iv) the difference between time-based and on-demand revalidation. **[6]**

**Answer:**

#### (i) What Caching Is and Why Next.js Caches
* **Caching** is storing previously fetched data or rendered HTML so future requests can be served instantly without repeating expensive database queries or API calls.
* **Why Next.js caches:** Reduces server load, lowers database/API costs, and delivers near-instant page loads to users.
* **Revalidation** is the process of purging stale cache entries and fetching fresh data.

#### (ii) Time-Based Revalidation (`export const revalidate`)
* Automatically refreshes cached data after a fixed number of seconds (stale-while-revalidate).
```tsx
// app/news/page.tsx
export const revalidate = 300; // Refresh at most once every 5 minutes

export default async function NewsPage() {
  const articles = await fetch("https://api.example.com/news").then((r) => r.json());
  return <div>{articles.length} Articles</div>;
}
```

#### (iii) On-Demand Revalidation (`revalidatePath` & `revalidateTag`)
Triggered immediately after a data mutation (e.g., in a Server Action or Webhook):
1. **`revalidatePath()`:** Clears cache for a specific route.
   ```tsx
   "use server";
   import { revalidatePath } from "next/cache";

   export async function addPost() {
     // ...save post to DB
     revalidatePath("/blog"); // Refreshes /blog immediately
   }
   ```
2. **`revalidateTag()`:** Clears all cached fetches sharing a tag.
   ```tsx
   // In page: fetch(url, { next: { tags: ["products"] } })
   "use server";
   import { revalidateTag } from "next/cache";

   export async function updatePrice() {
     // ...update price in DB
     revalidateTag("products"); // Refreshes all pages using "products"
   }
   ```

#### (iv) Difference Between Time-Based and On-Demand Revalidation
| Aspect | Time-Based Revalidation | On-Demand Revalidation |
| :--- | :--- | :--- |
| **Trigger** | Automatic after a set time interval (e.g., 60s). | Manual event (form submit, CMS webhook, admin edit). |
| **Freshness** | Data may be stale until the timer expires. | Updates **immediately** when data changes. |
| **Best For** | News feeds, weather, periodic stock prices. | E-commerce edits, CMS publishing, user CRUD actions. |

---

### **Q28.** Explain the caching layers in Next.js (Request Memoization, Data Cache, Full Route Cache and Client Router Cache) with a simple diagram and an example of each. **[6]**

**Answer:**

#### 1. Architecture Diagram of the 4 Caching Layers
```text
[ Browser ]                                [ Next.js Server ]
┌─────────────────────────┐                ┌──────────────────────────────────┐
│ 4. Client Router Cache  │  ── Request ─▶ │ 3. Full Route Cache (HTML + RSC) │
│ (Visited segments in    │                │             │                    │
│  browser memory)        │                │             ▼                    │
└─────────────────────────┘                │ 1. Request Memoization           │
                                           │    (Single render deduping)      │
                                           │             │                    │
                                           │             ▼                    │
                                           │ 2. Data Cache                    │
                                           │    (Persistent fetch results)    │
                                           └──────────────────────────────────┘
```

#### 2. Detailed Explanation & Examples
1. **Request Memoization (Server — Single Render):**
   * **Purpose:** Automatically deduplicates identical `GET` `fetch()` calls (same URL and options) made in multiple components during a **single render pass**.
   * **Example:** If both `layout.tsx` and `page.tsx` call `fetch("https://api.example.com/user")`, Next.js executes the HTTP request only **once**. Cleared when rendering finishes.
2. **Data Cache (Server — Persistent Across Requests):**
   * **Purpose:** Stores the results of `fetch()` requests across multiple user requests and deployments.
   * **Example:** `fetch("https://api.example.com/products", { cache: "force-cache" })` serves cached JSON to thousands of users until revalidated via `revalidateTag()` or `next: { revalidate }`.
3. **Full Route Cache (Server — Persistent Across Requests):**
   * **Purpose:** Stores the pre-rendered **HTML and React Server Component (RSC) payload** of static routes at build time.
   * **Example:** Visiting `/about` serves the cached HTML/RSC directly from the server without re-running React rendering. Bypassed by dynamic routes (`cookies()`, `force-dynamic`).
4. **Client Router Cache (Browser — User Session):**
   * **Purpose:** Stores visited and prefetched route segments in the **browser's memory** during a user's session.
   * **Example:** Clicking Back/Forward between `/products` and `/about` displays the cached layout/page instantaneously. Can be refreshed manually via `router.refresh()`.

---

## Part 3 — Forms & Backend

### 09. Forms & Validation

### **Q29.** Why is server-side validation needed even when client-side validation is used? **[3]**

**Answer:**

Client-side validation improves user experience by giving instant feedback, but it can **never** be trusted for security. Server-side validation is mandatory for the following reasons:

1. **Client-Side Code Can Be Bypassed:**
   * Anyone can open browser DevTools, disable JavaScript, remove HTML `required` attributes, or modify client-side validation logic.
2. **Direct API / Server Action Requests:**
   * Attackers can send raw HTTP `POST` requests directly to your Route Handler or Server Action using tools like `curl`, Postman, or scripts—completely skipping your browser form.
3. **Data Integrity & Database Safety:**
   * Server-side validation (e.g., using Zod) guarantees that malformed, missing, or malicious payloads (such as negative prices or invalid emails) never corrupt your database.
4. **Business Rule Enforcement:**
   * Checks that depend on server state—like "is this email already registered?" or "is this product still in stock?"—can only be verified accurately on the server.

---

### **Q30.** What is React Hook Form? Explain `register`, `handleSubmit` and `formState.errors` with an example of a login form. **[3]**

**Answer:**

**What is React Hook Form?**
* **React Hook Form** is a lightweight, high-performance library for managing forms and validation in React/Next.js.
* It uses **uncontrolled components** (refs), which drastically reduces unnecessary re-renders compared to managing every input with `useState`.

**Key Properties from `useForm()`:**
1. **`register(name, rules)`:** Connects an `<input>` element to React Hook Form and attaches validation rules (e.g., `required`, `minLength`).
2. **`handleSubmit(onSubmit)`:** Wraps your submit handler, prevents default browser reload, runs validation, and calls `onSubmit(data)` only if all fields are valid.
3. **`formState.errors`:** An object containing validation error messages for any field that failed validation.

**Example: Login Form**
```tsx
"use client";
import { useForm } from "react-hook-form";

export default function LoginForm() {
  const { register, handleSubmit, formState: { errors } } = useForm();

  const onSubmit = (data: any) => console.log("Submitted:", data);

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input
        {...register("email", { required: "Email is required" })}
        placeholder="Email"
      />
      {errors.email && <p>{String(errors.email.message)}</p>}

      <input
        type="password"
        {...register("password", {
          required: "Password is required",
          minLength: { value: 6, message: "Min 6 characters" },
        })}
        placeholder="Password"
      />
      {errors.password && <p>{String(errors.password.message)}</p>}

      <button type="submit">Login</button>
    </form>
  );
}
```

---

### **Q31.** What is Zod? Explain how to create a Zod schema for a registration form (name, email, password), how the data is validated, and how errors are shown to the user. Also explain how React Hook Form is used with Zod, with examples. **[6]**

**Answer:**

#### 1. What is Zod?
* **Zod** is a TypeScript-first **schema declaration and validation library**.
* It lets you define the exact shape and rules of your data once and reuse that same schema on both the **client** (React Hook Form) and the **server** (Server Actions / Route Handlers).

#### 2. Creating a Registration Schema
```tsx
// lib/schemas.ts
import { z } from "zod";

export const registerSchema = z.object({
  name: z.string().min(2, "Name must be at least 2 characters"),
  email: z.string().email("Please enter a valid email address"),
  password: z.string().min(8, "Password must be at least 8 characters"),
});

export type RegisterInput = z.infer<typeof registerSchema>;
```

#### 3. Validating Data & Handling Errors with `safeParse()`
* `parse()` throws an exception on invalid data.
* **`safeParse()`** is preferred because it returns `{ success: true, data }` or `{ success: false, error }` without crashing:
```tsx
const result = registerSchema.safeParse(rawData);
if (!result.success) {
  const fieldErrors = result.error.flatten().fieldErrors;
  // Example: { email: ["Please enter a valid email address"] }
}
```

#### 4. Using React Hook Form with Zod (`zodResolver`)
By installing `@hookform/resolvers`, you pass `zodResolver(registerSchema)` into `useForm()`. React Hook Form automatically validates against the Zod schema and populates `formState.errors`.
```tsx
"use client";
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { registerSchema, RegisterInput } from "@/lib/schemas";

export default function RegisterForm() {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm<RegisterInput>({
    resolver: zodResolver(registerSchema),
  });

  const onSubmit = (data: RegisterInput) => {
    console.log("Valid Registration Data:", data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register("name")} placeholder="Full Name" />
      {errors.name && <p style={{ color: "red" }}>{errors.name.message}</p>}

      <input {...register("email")} placeholder="Email" />
      {errors.email && <p style={{ color: "red" }}>{errors.email.message}</p>}

      <input type="password" {...register("password")} placeholder="Password" />
      {errors.password && <p style={{ color: "red" }}>{errors.password.message}</p>}

      <button type="submit">Register</button>
    </form>
  );
}
```

---

### 10. Server Actions

### **Q32.** What is the difference between expected errors and unexpected errors in Server Actions? Explain how each should be handled, with examples. **[3]**

**Answer:**

**1. Expected Errors:**
* **Definition:** Predictable, user-recoverable errors that happen during normal usage (e.g., invalid email format, empty form field, duplicate username, wrong password).
* **How to Handle:** Do **not** `throw` them. Instead, **return them as plain state objects** from the Server Action and display them nicely in the form using `useActionState`.
* **Example:**
  ```tsx
  "use server";
  export async function createUser(prevState: any, formData: FormData) {
    const email = formData.get("email") as string;
    if (!email.includes("@")) {
      return { error: "Please enter a valid email address." }; // Expected error
    }
    return { success: true };
  }
  ```

**2. Unexpected Errors:**
* **Definition:** Unpredictable system failures or bugs (e.g., database server crashes, network outage, unhandled null reference).
* **How to Handle:** Allow them to **throw** (or throw a clean `Error`), which is automatically caught by the nearest **`error.tsx`** error boundary so the user sees a fallback screen with a Retry button.
* **Example:**
  ```tsx
  if (!dbConnected) {
    throw new Error("Database connection failed."); // Caught by error.tsx
  }
  ```

---

### **Q33.** How can a Server Action be called outside a form, for example from a button click? Explain with an example. **[3]**

**Answer:**

**Calling a Server Action Outside a `<form>`:**
* Server Actions are normal `async` functions on the server that can be imported directly into a Client Component (`"use client"`) and invoked inside any event handler such as `onClick` or `onChange`.
* To track the loading/pending state cleanly without blocking the UI, wrap the call inside React's **`useTransition()`** hook (`isPending`, `startTransition`).

**Example: Delete Button Calling a Server Action**
```tsx
// app/actions.ts
"use server";
import { revalidatePath } from "next/cache";

export async function deleteProduct(id: string) {
  await db.products.delete(id);
  revalidatePath("/products");
}
```
```tsx
// components/DeleteButton.tsx
"use client";
import { useTransition } from "react";
import { deleteProduct } from "@/app/actions";

export default function DeleteButton({ id }: { id: string }) {
  const [isPending, startTransition] = useTransition();

  return (
    <button
      disabled={isPending}
      onClick={() => startTransition(() => deleteProduct(id))}
    >
      {isPending ? "Deleting..." : "Delete Product"}
    </button>
  );
}
```

---

### **Q34.** What are Server Actions? Explain the following with examples: (i) the `"use server"` directive and where Server Actions can be defined, (ii) using a Server Action with a `<form>`, (iii) validating the form data inside a Server Action, (iv) showing errors and a pending state using `useActionState`, (v) revalidating data and redirecting the user after a successful change. **[6]**

**Answer:**

#### Overview
**Server Actions** are asynchronous functions that execute strictly on the server (via automatic HTTP `POST` requests) to handle form submissions and data mutations without manually creating API routes.

#### (i) The `"use server"` Directive & Where They Are Defined
1. **Top of a dedicated file (Recommended):** Putting `"use server";` at line 1 of `app/actions.ts` turns every exported function in that file into a Server Action (importable in both Server and Client Components).
2. **Inline inside a Server Component:** Putting `"use server";` at the top of an `async` function inside a Server Component.

#### (ii), (iii) & (v) Form Action, Zod Validation, Revalidation & Redirect
```tsx
// app/actions.ts
"use server";
import { z } from "zod";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";

const todoSchema = z.object({
  title: z.string().min(3, "Title must be at least 3 characters"),
});

export async function createTodo(prevState: any, formData: FormData) {
  // (iii) Validate FormData on the server
  const parsed = todoSchema.safeParse({ title: formData.get("title") });
  if (!parsed.success) {
    return { error: parsed.error.issues[0].message };
  }

  // Save to database...
  // (v) Revalidate cached list and redirect
  revalidatePath("/todos");
  redirect("/todos");
}
```

#### (iv) Connecting to `<form>` with `useActionState` (Errors & Pending State)
`useActionState` (from `react`) returns `[state, formAction, isPending]`:
```tsx
// components/TodoForm.tsx
"use client";
import { useActionState } from "react";
import { createTodo } from "@/app/actions";

export default function TodoForm() {
  const [state, formAction, isPending] = useActionState(createTodo, null);

  return (
    <form action={formAction}>
      <input name="title" placeholder="Enter todo..." required />
      <button type="submit" disabled={isPending}>
        {isPending ? "Saving..." : "Add Todo"}
      </button>
      {state?.error && <p style={{ color: "red" }}>{state.error}</p>}
    </form>
  );
}
```

---

### 11. Backend & API Route Handlers

### **Q35.** How does a Route Handler read route parameters, query parameters and the request body? Explain with examples. **[3]**

**Answer:**

Route Handlers (`route.ts`) use the standard Web `NextRequest` and `NextResponse` APIs:

1. **Reading Route Parameters (Dynamic Segments):**
   * Accessed from the second argument (`{ params }`). In Next.js 15/16, `params` is a Promise and must be awaited.
   ```tsx
   // app/api/products/[id]/route.ts
   export async function GET(
     request: NextRequest,
     { params }: { params: Promise<{ id: string }> }
   ) {
     const { id } = await params;
     return NextResponse.json({ productId: id });
   }
   ```
2. **Reading Query Parameters (e.g., `/api/products?q=phone&page=2`):**
   * Accessed via `request.nextUrl.searchParams.get("key")`.
   ```tsx
   const query = request.nextUrl.searchParams.get("q");
   const page = request.nextUrl.searchParams.get("page");
   ```
3. **Reading the Request Body (JSON):**
   * Accessed asynchronously using `await request.json()`.
   ```tsx
   export async function POST(request: NextRequest) {
     const body = await request.json(); // e.g., { name: "Laptop", price: 50000 }
     return NextResponse.json({ created: body }, { status: 201 });
   }
   ```

---

### **Q36.** Explain the common HTTP status codes 200, 201, 400, 401, 404 and 500, and when a Route Handler should return each one. **[3]**

**Answer:**

Returning accurate HTTP status codes allows frontend apps and external API clients to handle responses reliably:

1. **`200 OK`:**
   * **Meaning:** Request succeeded normally.
   * **When to return:** Returning a list of items (`GET`), a single item, or a successful update (`PATCH`).
2. **`201 Created`:**
   * **Meaning:** A new resource was successfully created on the server.
   * **When to return:** After inserting a new record in a `POST` handler (`NextResponse.json(newItem, { status: 201 })`).
3. **`400 Bad Request`:**
   * **Meaning:** The client sent invalid or malformed input.
   * **When to return:** When Zod validation fails or required JSON fields are missing.
4. **`401 Unauthorized`:**
   * **Meaning:** The user is not authenticated (not logged in).
   * **When to return:** When a session cookie or auth token is missing or expired.
5. **`404 Not Found`:**
   * **Meaning:** The requested resource does not exist.
   * **When to return:** When looking up `/api/products/999` and no product matches ID `999`.
6. **`500 Internal Server Error`:**
   * **Meaning:** An unexpected server-side failure occurred.
   * **When to return:** Inside a `catch` block when the database crashes or an unhandled exception occurs.

---

### **Q37.** What is a Route Handler, and how does it differ from a Server Action? Using a products API as an example: (i) design the file and folder structure for the products API and its dynamic product route, (ii) explain the CRUD operations `GET` (list all and get one), `POST` (create), `PATCH` (update) and `DELETE` (delete), with suitable status codes. **[6]**

**Answer:**

#### 1. What is a Route Handler & How It Differs from a Server Action?
* A **Route Handler** (`route.ts`) creates a standard public HTTP REST API endpoint supporting `GET`, `POST`, `PUT`, `PATCH`, and `DELETE`.
* Unlike **Server Actions** (which are `POST`-only RPC functions tightly coupled to your Next.js UI), Route Handlers can be called by **any external client** (mobile apps, webhooks, third-party services, or `fetch()`).

#### (i) Folder Structure for the Products API
```text
app/
└── api/
    └── products/
        ├── route.ts          # Handles /api/products (GET all, POST create)
        └── [id]/
            └── route.ts      # Handles /api/products/:id (GET one, PATCH, DELETE)
```

#### (ii) CRUD Operations with Status Codes

**1. Collection Route (`app/api/products/route.ts`):**
* **`GET` (List All — Status `200`):** Fetches and returns all products as JSON.
* **`POST` (Create — Status `201` / `400`):** Reads `await request.json()`, validates input (returns `400` if invalid), saves the product, and returns `201 Created`.
```tsx
import { NextRequest, NextResponse } from "next/server";

export async function GET() {
  const products = await db.products.findAll();
  return NextResponse.json(products, { status: 200 });
}

export async function POST(request: NextRequest) {
  const body = await request.json();
  if (!body.name) return NextResponse.json({ error: "Name required" }, { status: 400 });
  const created = await db.products.create(body);
  return NextResponse.json(created, { status: 201 });
}
```

**2. Dynamic Item Route (`app/api/products/[id]/route.ts`):**
* **`GET` (Get One — Status `200` / `404`):** Reads `const { id } = await params`; returns `404` if not found, else `200`.
* **`PATCH` (Partial Update — Status `200` / `404`):** Updates specified fields of the product matching `id`.
* **`DELETE` (Delete — Status `200` / `404`):** Removes the product matching `id` and confirms deletion.
```tsx
export async function GET(_req: NextRequest, { params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const product = await db.products.findById(id);
  if (!product) return NextResponse.json({ error: "Not found" }, { status: 404 });
  return NextResponse.json(product, { status: 200 });
}

export async function PATCH(req: NextRequest, { params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const updates = await req.json();
  const updated = await db.products.update(id, updates);
  return NextResponse.json(updated, { status: 200 });
}

export async function DELETE(_req: NextRequest, { params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  await db.products.delete(id);
  return NextResponse.json({ message: "Deleted" }, { status: 200 });
}
```

---

### **Q38.** Compare Server Actions and Route Handlers in detail. Cover how each is defined and called, who can use each, which HTTP methods each supports, and when each should be used. End with a comparison table. **[6]**

**Answer:**

#### 1. How Each Is Defined and Called
* **Server Actions:** Defined as `async` functions marked with `"use server"` (in `actions.ts` or inside a Server Component). Called directly like JavaScript functions via `<form action={myAction}>`, `useActionState()`, or event handlers (`onClick`).
* **Route Handlers:** Defined by exporting HTTP verb functions (`GET`, `POST`, `PATCH`, `DELETE`) inside a `route.ts` file. Called via standard HTTP requests (`fetch("/api/...")`, Axios, Postman, or mobile apps).

#### 2. Who Can Use Each
* **Server Actions:** Designed exclusively for **your own Next.js web frontend**.
* **Route Handlers:** Accessible by **any HTTP client**—including your Next.js app, React Native/Flutter mobile apps, external webhooks (e.g., Stripe/Razorpay), and third-party services.

#### 3. HTTP Methods Supported
* **Server Actions:** Internally use **`POST` only**.
* **Route Handlers:** Support **all standard HTTP methods** (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`).

#### 4. When Each Should Be Used
* **Use Server Actions** for internal form submissions, button mutations (like/delete/bookmark), and workflows that benefit from progressive enhancement and `useActionState`.
* **Use Route Handlers** for public REST APIs, mobile app backends, payment/CMS webhooks, file downloads, or custom response headers/status codes.

#### 5. Comparison Table
| Feature | Server Actions | Route Handlers |
| :--- | :--- | :--- |
| **File / Directive** | `"use server"` in any `.ts`/`.tsx` file. | `route.ts` inside `app/` (cannot coexist with `page.tsx`). |
| **How Called** | `<form action={fn}>` or direct function call. | `fetch("/api/...")` or external HTTP request. |
| **HTTP Methods** | `POST` only. | `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, etc. |
| **Clients Supported** | Next.js frontend only. | Web, mobile apps, webhooks, third-party APIs. |
| **Return Value** | Serializable JS data / `redirect()` / `revalidatePath()`. | `NextResponse` (JSON, custom status codes, headers). |

---

## Part 4 — Auth & State

### 13. Authentication & Authorization

### **Q39.** What is the difference between authentication and authorization? Explain with examples, and explain why authorization must always be checked on the server. **[3]**

**Answer:**

**Difference Between Authentication and Authorization:**
| Feature | Authentication (AuthN) | Authorization (AuthZ) |
| :--- | :--- | :--- |
| **Core Question** | **"Who are you?"** | **"What are you allowed to do?"** |
| **Process** | Verifying identity via email/password, OAuth, or OTP. | Checking roles/permissions (Admin, User, Owner). |
| **HTTP Code on Failure** | `401 Unauthorized` | `403 Forbidden` |

**Examples:**
* **Authentication:** Logging into an e-commerce site with your email and password to prove you are `saptak@example.com`.
* **Authorization:** Checking whether the logged-in user has the `"admin"` role before allowing them to delete a product, or checking that `order.userId === currentUser.id` before showing an invoice.

**Why Authorization Must Always Be Checked on the Server:**
* Hiding an "Admin Delete" button in the browser UI is **not security**—any user can inspect the client bundle or send a direct `DELETE /api/products/10` request or invoke a Server Action directly.
* Checking roles and ownership on the server (inside Route Handlers and Server Actions) guarantees that unauthorized actions are always blocked before touching the database.

---

### **Q40.** What are cookies, and why are they used to store sessions? Explain the secure cookie options `httpOnly`, `secure`, `sameSite` and `maxAge`, with an example of a session cookie. **[3]**

**Answer:**

**What Are Cookies & Why Are They Used for Sessions?**
* **Cookies** are small pieces of data stored by the browser and **automatically sent** to the server with every HTTP request to the same domain.
* Because HTTP is stateless, cookies store a **session ID or signed token** so the server recognizes the logged-in user across page reloads and Server Component renders (`await cookies()` from `next/headers`).

**Four Secure Cookie Options:**
1. **`httpOnly: true`:** Prevents client-side JavaScript (`document.cookie`) from reading the cookie, protecting against **XSS (Cross-Site Scripting)** token theft.
2. **`secure: true`:** Ensures the cookie is transmitted **only over encrypted HTTPS** connections.
3. **`sameSite: "lax"` (or `"strict"`):** Controls whether cookies are sent on cross-site requests, protecting against **CSRF (Cross-Site Request Forgery)** attacks.
4. **`maxAge: number`:** Sets the cookie's lifetime in seconds (e.g., `60 * 60 * 24 * 7` for 7 days), after which the browser automatically deletes it.

**Example:**
```tsx
import { cookies } from "next/headers";

const cookieStore = await cookies();
cookieStore.set("session_token", token, {
  httpOnly: true,
  secure: process.env.NODE_ENV === "production",
  sameSite: "lax",
  maxAge: 60 * 60 * 24 * 7, // 7 days
  path: "/",
});
```

---

### **Q41.** Explain the common authentication approaches used in web applications, such as session-based and token-based (JWT) authentication. **[3]**

**Answer:**

**1. Session-Based Authentication (Stateful):**
* **How it works:** After verifying credentials, the server creates a session record in a database (or Redis) and sends only a random **Session ID** to the browser in an `httpOnly` cookie.
* On each request, the server looks up the Session ID in the database to identify the user.
* **Pros:** Easy to revoke immediately (just delete the session from the DB to force logout).
* **Cons:** Requires a database/Redis lookup on every authenticated request.

**2. Token-Based / JWT Authentication (Stateless):**
* **How it works:** After login, the server signs a **JSON Web Token (JWT)** containing user info (e.g., `userId`, `role`) using a secret key and sends it to the client (usually in an `httpOnly` cookie or `Authorization: Bearer` header).
* On each request, the server verifies the cryptographic signature **without querying a database**.
* **Pros:** Scales easily across microservices and mobile apps with no server-side session storage.
* **Cons:** Harder to revoke before expiration (requires short expiry times + refresh tokens).

---

### 14. State Management

### **Q42.** What is the difference between local state and global state? Explain with examples, and explain why a library such as Zustand is used for global state. **[3]**

**Answer:**

**Difference Between Local State and Global State:**
| Feature | Local State | Global State |
| :--- | :--- | :--- |
| **Scope** | Belongs to a **single component** (and immediate children via props). | Shared across **many unrelated components** throughout the app. |
| **How Created** | Built-in React `useState` or `useReducer`. | State libraries like **Zustand**, Redux, or React Context. |
| **Examples** | Modal open/close toggle, text inside a search input, form field value. | Shopping cart items, dark/light theme preference, logged-in user UI state. |

**Why a Library Like Zustand Is Used for Global State:**
1. **Eliminates Prop Drilling:** Components deep in the tree can read/update shared state directly without passing props through 5 intermediate components.
2. **Avoids Unnecessary Re-renders:** Unlike React Context (which re-renders every consumer when any value changes), Zustand lets components subscribe to **only the specific slice** of state they need.
3. **No Provider Boilerplate:** Works without wrapping the entire Next.js app in nested `<Provider>` components and supports `persist` middleware for `localStorage`.

---

### **Q43.** What is Zustand? Explain how a Zustand store is created and used in a component, with an example such as a theme or counter store. **[3]**

**Answer:**

**What is Zustand?**
* **Zustand** is a small, fast, and minimal **global state management library** for React and Next.js.
* It creates a custom hook using `create()`, uses `set()` to update state and `get()` to read current state, and requires **no Context Provider**.

**Step 1: Create the Store (`store/useCounterStore.ts`)**
```tsx
import { create } from "zustand";

interface CounterState {
  count: number;
  increment: () => void;
  reset: () => void;
}

export const useCounterStore = create<CounterState>((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  reset: () => set({ count: 0 }),
}));
```

**Step 2: Use the Store in a Client Component**
```tsx
"use client";
import { useCounterStore } from "@/store/useCounterStore";

export default function CounterWidget() {
  const count = useCounterStore((state) => state.count);
  const increment = useCounterStore((state) => state.increment);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>+1</button>
    </div>
  );
}
```

---

## Part 5 — Advanced & Production

### 16. Images, Fonts & Performance

### **Q44.** Explain `next/image` and `next/font` with an example of each, and describe the performance benefits that each one provides. **[3]**

**Answer:**

**1. `next/image` (`<Image>` Component):**
* Automatically optimizes images on demand—converting them to modern formats (**WebP/AVIF**), resizing for each screen size, and **lazy-loading** images below the viewport.
* **Performance Benefit:** Prevents **Cumulative Layout Shift (CLS)** by reserving space via `width`/`height` (or `fill`) and dramatically reduces bandwidth.
* **Example:**
  ```tsx
  import Image from "next/image";
  <Image src="/banner.jpg" alt="Sale Banner" width={1200} height={500} priority />
  ```

**2. `next/font` (Font Optimization):**
* Automatically downloads Google Fonts (or local fonts) **at build time** and self-hosts them from your own domain.
* **Performance Benefit:** Eliminates extra network requests to Google Fonts, protects user privacy, and uses CSS `size-adjust` to achieve **zero layout shift** while fonts load.
* **Example:**
  ```tsx
  import { Inter } from "next/font/google";
  const inter = Inter({ subsets: ["latin"] });

  export default function RootLayout({ children }: { children: React.ReactNode }) {
    return <html className={inter.className}><body>{children}</body></html>;
  }
  ```

---

### **Q45.** What is code splitting? Explain how dynamic imports using `next/dynamic` reduce the bundle size, with an example. **[3]**

**Answer:**

**What is Code Splitting?**
* **Code splitting** is the technique of breaking a large JavaScript bundle into smaller chunks so the browser downloads **only the code required for the current page** instead of the entire application upfront.
* Next.js automatically code-splits by route, and `next/dynamic` lets you manually lazy-load heavy components.

**How `next/dynamic` Reduces Bundle Size:**
* Heavy components (such as rich text editors, charts, or map libraries) that are not immediately visible are excluded from the initial page bundle.
* Their JavaScript chunk is downloaded **only when the component is actually rendered**, improving initial load time and Core Web Vitals.

**Example:**
```tsx
"use client";
import { useState } from "react";
import dynamic from "next/dynamic";

// HeavyChart is NOT included in the initial bundle
const HeavyChart = dynamic(() => import("@/components/HeavyChart"), {
  loading: () => <p>Loading chart...</p>,
  ssr: false, // Optional: skip server rendering for browser-only libs
});

export default function AnalyticsPage() {
  const [showChart, setShowChart] = useState(false);
  return (
    <div>
      <button onClick={() => setShowChart(true)}>Show Chart</button>
      {showChart && <HeavyChart />}
    </div>
  );
}
```

---

### 17. SEO & Metadata

### **Q46.** Explain the Metadata API in Next.js. Explain static metadata using the `metadata` object and dynamic metadata using `generateMetadata()`, with an example of each. **[3]**

**Answer:**

**What is the Metadata API?**
* The Next.js Metadata API lets developers define HTML `<head>` tags (`<title>`, `<meta name="description">`, Open Graph, icons) directly in Server Component `layout.tsx` or `page.tsx` files for strong SEO.

**1. Static Metadata (`export const metadata`):**
* Used when the title and description are fixed and known ahead of time.
```tsx
// app/about/page.tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "About Us | My Shop",
  description: "Learn more about our company and mission.",
};
```

**2. Dynamic Metadata (`export async function generateMetadata()`):**
* Used on dynamic routes (like `/products/[id]`) where metadata depends on route `params` or fetched database/API data.
```tsx
// app/products/[id]/page.tsx
export async function generateMetadata({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const product = await fetch(`https://api.example.com/products/${id}`).then((r) => r.json());
  return {
    title: `${product.name} | My Shop`,
    description: product.summary,
  };
}
```

---

### **Q47.** What are `sitemap.ts` and `robots.ts` in Next.js? Explain the purpose of each in SEO, with an example of each. **[3]**

**Answer:**

Both `app/sitemap.ts` and `app/robots.ts` are special Metadata files that Next.js automatically converts into `/sitemap.xml` and `/robots.txt` for search engines like Google.

**1. `app/sitemap.ts`:**
* **Purpose:** Provides search engine crawlers with a complete, structured list of all indexable URLs on your website along with their last modified date and priority.
* **Example:**
  ```tsx
  import type { MetadataRoute } from "next";

  export default function sitemap(): MetadataRoute.Sitemap {
    return [
      { url: "https://myshop.com", lastModified: new Date(), priority: 1 },
      { url: "https://myshop.com/products", lastModified: new Date(), priority: 0.8 },
    ];
  }
  ```

**2. `app/robots.ts`:**
* **Purpose:** Instructs search engine bots which routes they are **allowed** or **disallowed** to crawl (e.g., blocking `/admin` or `/api`), and points them to the sitemap URL.
* **Example:**
  ```tsx
  import type { MetadataRoute } from "next";

  export default function robots(): MetadataRoute.Robots {
    return {
      rules: { userAgent: "*", allow: "/", disallow: ["/admin/", "/api/"] },
      sitemap: "https://myshop.com/sitemap.xml",
    };
  }
  ```

---

### **Q48.** What are Open Graph tags? Why are they important when a page is shared on social media? Explain with an example. **[3]**

**Answer:**

**What Are Open Graph (OG) Tags?**
* **Open Graph tags** (`<meta property="og:title">`, `og:description`, `og:image`, `og:url`) are standardized metadata tags placed inside a page's `<head>`.
* They tell social media platforms (WhatsApp, LinkedIn, Facebook, X/Twitter, Discord) exactly how to render a rich preview card when someone shares your link.

**Why They Are Important:**
1. **Higher Click-Through Rates (CTR):** A link with an attractive banner image, clean title, and short summary gets far more clicks than a plain raw URL.
2. **Brand Consistency:** Ensures your website displays the right product photo and description instead of a random image scraped from the page.

**Example in Next.js Metadata API:**
```tsx
// app/products/[id]/page.tsx
export const metadata = {
  title: "Noise-Cancelling Headphones",
  openGraph: {
    title: "Noise-Cancelling Headphones — 40% Off",
    description: "Experience studio-quality sound with 30-hour battery life.",
    url: "https://myshop.com/products/headphones",
    images: [{ url: "https://myshop.com/images/headphones-og.jpg", width: 1200, height: 630 }],
    type: "website",
  },
};
```

---

### 18. Proxy & Request Interception

### **Q49.** What is `proxy.ts` in Next.js 16? Explain the difference between a redirect and a rewrite, and how the `matcher` config is used, with an example. **[3]**

**Answer:**

**What is `proxy.ts` in Next.js 16?**
* In Next.js 16, `proxy.ts` (placed at the project root or `src/` alongside `app/`, replacing `middleware.ts`) exports a `proxy(request)` function that **intercepts incoming HTTP requests** before they reach a route.
* It is used for authentication checks, redirects, rewrites, and modifying request/response headers.

**Redirect vs. Rewrite:**
* **Redirect (`NextResponse.redirect()`):** Sends the user to a new URL and **changes the URL shown in the browser address bar** (e.g., `/dashboard` $\rightarrow$ `/login`).
* **Rewrite (`NextResponse.rewrite()`):** Internally serves content from a different destination route while **keeping the original URL unchanged** in the browser bar.

**How `matcher` Config Is Used:**
* By default, `proxy.ts` runs on every request (including static files). Exporting `config.matcher` restricts it to run **only on specific paths** for better performance.

**Example:**
```tsx
// proxy.ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  if (request.nextUrl.pathname === "/old-blog") {
    return NextResponse.redirect(new URL("/blog", request.url));
  }
  return NextResponse.next();
}

export const config = {
  matcher: ["/old-blog", "/dashboard/:path*"],
};
```

---

### **Q50.** Explain how `proxy.ts` can redirect users who are not logged in to the login page, with an example. Why should a proxy be kept lightweight? **[3]**

**Answer:**

**Redirecting Unauthenticated Users in `proxy.ts`:**
* Inside `proxy(request)`, check for the presence of an authentication/session cookie using `request.cookies.get("session_token")`.
* If the cookie is missing on a protected route (such as `/dashboard`), return `NextResponse.redirect(new URL("/login", request.url))`.
* If the cookie exists, return `NextResponse.next()` to let the request proceed.

**Example:**
```tsx
// proxy.ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  const token = request.cookies.get("session_token");

  if (!token) {
    return NextResponse.redirect(new URL("/login", request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*", "/account/:path*"],
};
```

**Why `proxy.ts` Should Be Kept Lightweight:**
1. **Runs Before Every Matched Request:** Any slow logic (like heavy database queries or slow external API calls) adds latency to every single page load.
2. **Optimistic Check Only:** `proxy.ts` should only perform fast checks (like checking if a cookie exists or verifying a lightweight token), while full authorization and database queries should be done inside Server Components, Server Actions, or Route Handlers.