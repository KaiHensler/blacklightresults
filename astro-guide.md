# The Complete Astro Beginner Guide for Your Agency Website

A no-assumptions guide to building your web development & AI automation agency site with Astro.

---

## Part 1: What You Need Before You Start

### Prerequisites to Install

Before touching Astro, you need two things on your computer:

**1. Node.js (version 18 or higher)**

Node.js is a JavaScript runtime — it lets you run JavaScript outside a browser. Astro needs it to build your site.

- Go to [https://nodejs.org](https://nodejs.org)
- Download the **LTS** (Long Term Support) version
- Run the installer, accept all defaults
- Verify it worked by opening your terminal (Terminal on Mac, PowerShell on Windows) and typing:

```bash
node --version
# Should show something like v20.x.x or v22.x.x
```

**2. A Code Editor — VS Code**

- Download from [https://code.visualstudio.com](https://code.visualstudio.com)
- Install the **Astro** extension (search "Astro" in the extensions panel — it's the one by the Astro team)
- Install the **Tailwind CSS IntelliSense** extension (you'll need this later)

**3. A Package Manager — npm (comes with Node.js)**

When you installed Node.js, you automatically got `npm` (Node Package Manager). This is how you install libraries and dependencies. You don't need to install it separately.

```bash
npm --version
# Should show a version number
```

### Understanding the Terminal

You'll use the terminal a lot. Here are the only commands you need to know:

| Command | What it does | Example |
|---------|-------------|---------|
| `cd` | Change directory (navigate folders) | `cd my-agency-site` |
| `cd ..` | Go up one folder | `cd ..` |
| `ls` (Mac) / `dir` (Windows) | List files in current folder | `ls` |
| `mkdir` | Create a new folder | `mkdir my-project` |
| `ctrl + c` | Stop a running process | (press in terminal) |

---

## Part 2: Creating Your Astro Project

### Step 1: Create the Project

Open your terminal and navigate to where you want your project to live (e.g., your Desktop or a projects folder):

```bash
# Navigate to where you want the project
cd ~/Desktop

# Create a new Astro project
npm create astro@latest
```

Astro's setup wizard will ask you questions. Here's exactly what to pick:

```
Where should we create your new project?
> ./agency-site

How would you like to start your new project?
> Empty          ← Pick this. Templates add confusion.

Do you plan to write TypeScript?
> No             ← Pick this. You're learning; don't add complexity.

Install dependencies?
> Yes

Initialize a new git repository?
> Yes
```

### Step 2: Navigate into Your Project and Start It

```bash
cd agency-site
npm run dev
```

You should see:

```
🚀 astro  v5.x.x ready in xxx ms

┃ Local    http://localhost:4321/
┃ Network  use --host to expose
```

Open `http://localhost:4321/` in your browser. You should see a blank page or Astro's welcome. **This is your dev server** — it auto-refreshes when you change files.

### Step 3: Install Tailwind CSS

Stop the dev server (`ctrl + c` in terminal), then:

```bash
npx astro add tailwind
```

Say "Yes" to everything it asks. This automatically configures Tailwind for you.

Now restart your dev server:

```bash
npm run dev
```

---

## Part 3: Project Structure — The Most Important Section

This is where most beginners go wrong. Understanding this hierarchy saves you hours of confusion later.

### Your Project Folder Structure

After setup, your project looks like this:

```
agency-site/
├── public/              ← Static assets (images, fonts, favicons)
│   └── favicon.svg
├── src/                 ← ALL your source code lives here
│   ├── components/      ← Reusable UI pieces
│   ├── content/         ← Blog posts and other content (Markdown)
│   ├── layouts/         ← Page templates (header/footer wrappers)
│   ├── pages/           ← Each file = a URL route
│   └── styles/          ← Global CSS files
├── astro.config.mjs     ← Astro configuration
├── tailwind.config.mjs  ← Tailwind configuration
├── package.json         ← Project dependencies and scripts
└── tsconfig.json        ← Ignore this (TypeScript config)
```

Let's break down each folder:

### `src/pages/` — Your Routes (URLs)

**This is the most important folder.** Every file here becomes a page on your site.

```
src/pages/
├── index.astro          → yoursite.com/
├── about.astro          → yoursite.com/about
├── contact.astro        → yoursite.com/contact
├── services/
│   ├── index.astro      → yoursite.com/services
│   ├── web-dev.astro    → yoursite.com/services/web-dev
│   └── ai-automation.astro → yoursite.com/services/ai-automation
└── blog/
    ├── index.astro      → yoursite.com/blog (blog listing page)
    └── [...slug].astro  → yoursite.com/blog/any-post-title (dynamic route)
```

**Rules:**
- File name = URL path (lowercase, hyphens for spaces)
- `index.astro` in a folder = the folder's root URL
- Folders create URL segments
- `[...slug].astro` is a dynamic route (used for blog posts — more on this later)

### `src/layouts/` — Page Wrappers

Layouts wrap your pages. They contain things that appear on every page: the `<html>` tag, `<head>`, navigation, footer.

Think of a layout as a picture frame. The page content is the picture; the layout is the frame around it.

### `src/components/` — Reusable Pieces

Components are reusable chunks of UI. A navigation bar, a service card, a testimonial block, a CTA button — anything you use more than once.

### `src/content/` — Your Blog Posts

This is where your Markdown blog posts live. Astro has a built-in system called **Content Collections** that makes managing blog posts incredibly easy.

### `public/` — Static Files

Files here are served as-is, with no processing. Put images, fonts, PDFs, your `robots.txt`, and favicon here.

**Important:** Files in `public/` are referenced from the root URL:
- `public/logo.png` → `<img src="/logo.png">`
- `public/images/hero.jpg` → `<img src="/images/hero.jpg">`

---

## Part 4: Understanding .astro Files

Every `.astro` file has two parts separated by `---` fences:

```astro
---
// PART 1: The "frontmatter" (runs on the server at build time)
// Import components, fetch data, define variables
import Navigation from '../components/Navigation.astro';

const pageTitle = "My Agency";
const services = ["Web Development", "AI Automation", "SEO"];
---

<!-- PART 2: The template (HTML + expressions) -->
<html>
  <head>
    <title>{pageTitle}</title>
  </head>
  <body>
    <Navigation />
    <h1>{pageTitle}</h1>
    <ul>
      {services.map(service => <li>{service}</li>)}
    </ul>
  </body>
</html>
```

**Key concepts:**

1. **Frontmatter (`---` block):** JavaScript that runs at build time. This is where you import components, define variables, and fetch data. This code NEVER reaches the browser.

2. **Template (below the `---`):** HTML-like syntax. Use `{curly braces}` to insert JavaScript expressions.

3. **Components are used like HTML tags:** `<Navigation />` renders the Navigation component right there.

4. **No `useState`, no reactivity by default.** Astro components are static. They render once at build time and produce plain HTML. If you need interactivity (like a toggle menu), you'll use an "island" — covered later.

---

## Part 5: Building Your Agency Site Step by Step

### Step 1: Create the Base Layout

Create the file `src/layouts/BaseLayout.astro`:

```astro
---
// This layout wraps every page on your site
interface Props {
  title: string;
  description: string;
}

const { title, description } = Astro.props;
---

<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content={description} />
    <title>{title} | Your Agency Name</title>
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />

    <!-- Open Graph for social sharing -->
    <meta property="og:title" content={title} />
    <meta property="og:description" content={description} />
    <meta property="og:type" content="website" />
  </head>
  <body class="min-h-screen bg-white text-gray-900">
    <nav>
      <!-- Navigation will go here -->
    </nav>

    <main>
      <slot />
      <!-- <slot /> is where page content gets inserted -->
    </main>

    <footer>
      <!-- Footer will go here -->
    </footer>
  </body>
</html>
```

**What `<slot />` does:** When a page uses this layout, the page's content replaces `<slot />`. Think of it as a placeholder.

### Step 2: Create Your Homepage

Edit `src/pages/index.astro`:

```astro
---
import BaseLayout from '../layouts/BaseLayout.astro';
---

<BaseLayout title="Home" description="Web development and AI automation agency">
  <section class="max-w-6xl mx-auto px-4 py-20">
    <h1 class="text-5xl font-bold mb-6">
      We Build Fast Websites & AI Automations
    </h1>
    <p class="text-xl text-gray-600 max-w-2xl">
      Your agency tagline goes here. Keep it clear and benefit-focused.
    </p>
  </section>
</BaseLayout>
```

**What's happening:** The homepage imports the BaseLayout, passes a title and description as "props" (data), and everything between the opening and closing `<BaseLayout>` tags gets inserted where `<slot />` is in the layout.

### Step 3: Create a Reusable Component

Create `src/components/ServiceCard.astro`:

```astro
---
interface Props {
  title: string;
  description: string;
  icon: string;
}

const { title, description, icon } = Astro.props;
---

<div class="border border-gray-200 rounded-xl p-6 hover:shadow-lg transition-shadow">
  <span class="text-3xl mb-4 block">{icon}</span>
  <h3 class="text-xl font-semibold mb-2">{title}</h3>
  <p class="text-gray-600">{description}</p>
</div>
```

Now use it on your homepage:

```astro
---
import BaseLayout from '../layouts/BaseLayout.astro';
import ServiceCard from '../components/ServiceCard.astro';
---

<BaseLayout title="Home" description="Web development and AI automation agency">
  <section class="max-w-6xl mx-auto px-4 py-20">
    <h1 class="text-5xl font-bold mb-6">
      We Build Fast Websites & AI Automations
    </h1>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mt-12">
      <ServiceCard
        title="Web Development"
        description="Fast, modern websites built with cutting-edge tech."
        icon="🌐"
      />
      <ServiceCard
        title="AI Automation"
        description="Automate repetitive tasks with intelligent AI workflows."
        icon="🤖"
      />
      <ServiceCard
        title="SEO & AEO"
        description="Get found by both search engines and AI assistants."
        icon="📈"
      />
    </div>
  </section>
</BaseLayout>
```

### Step 4: Set Up Your Blog with Content Collections

This is one of Astro's best features.

**4a. Define your content collection.**

Create `src/content.config.ts`:

```ts
import { defineCollection, z } from 'astro:content';
import { glob } from 'astro/loaders';

const blog = defineCollection({
  loader: glob({ pattern: '**/*.{md,mdx}', base: './src/content/blog' }),
  schema: z.object({
    title: z.string(),
    description: z.string(),
    pubDate: z.coerce.date(),
    author: z.string().default('Your Name'),
    image: z.string().optional(),
    tags: z.array(z.string()).default([]),
    draft: z.boolean().default(false),
  }),
});

export const collections = { blog };
```

**What this does:** It tells Astro "I have a collection called 'blog'. Each post must have a title, description, and publish date. Author, image, tags, and draft status are optional with defaults."

**4b. Create your first blog post.**

Create `src/content/blog/first-post.md`:

```md
---
title: "Why Your Business Needs AI Automation in 2026"
description: "Discover how AI automation can save your business 20+ hours per week."
pubDate: 2026-02-13
author: "Your Name"
tags: ["ai", "automation", "business"]
---

## The Problem

Most businesses waste hours on repetitive tasks that AI can handle...

## The Solution

AI automation tools can handle:

- Email responses and sorting
- Data entry and processing
- Customer support triage
- Report generation

## Getting Started

Here's what we recommend for businesses just starting with AI automation...
```

**4c. Create the blog listing page.**

Create `src/pages/blog/index.astro`:

```astro
---
import BaseLayout from '../../layouts/BaseLayout.astro';
import { getCollection } from 'astro:content';

// Get all blog posts, filter out drafts, sort by date (newest first)
const posts = (await getCollection('blog'))
  .filter(post => !post.data.draft)
  .sort((a, b) => b.data.pubDate.valueOf() - a.data.pubDate.valueOf());
---

<BaseLayout title="Blog" description="Insights on web development and AI automation">
  <section class="max-w-4xl mx-auto px-4 py-20">
    <h1 class="text-4xl font-bold mb-12">Blog</h1>

    <div class="space-y-8">
      {posts.map(post => (
        <article class="border-b border-gray-200 pb-8">
          <time class="text-sm text-gray-500">
            {post.data.pubDate.toLocaleDateString('en-US', {
              year: 'numeric', month: 'long', day: 'numeric'
            })}
          </time>
          <h2 class="text-2xl font-semibold mt-1">
            <a href={`/blog/${post.id}`} class="hover:text-blue-600 transition-colors">
              {post.data.title}
            </a>
          </h2>
          <p class="text-gray-600 mt-2">{post.data.description}</p>
          <div class="flex gap-2 mt-3">
            {post.data.tags.map(tag => (
              <span class="text-xs bg-gray-100 text-gray-600 px-2 py-1 rounded">
                {tag}
              </span>
            ))}
          </div>
        </article>
      ))}
    </div>
  </section>
</BaseLayout>
```

**4d. Create the individual blog post page.**

Create `src/pages/blog/[...slug].astro`:

```astro
---
import BaseLayout from '../../layouts/BaseLayout.astro';
import { getCollection, render } from 'astro:content';

// Generate a page for every blog post
export async function getStaticPaths() {
  const posts = await getCollection('blog');
  return posts.map(post => ({
    params: { slug: post.id },
    props: { post },
  }));
}

const { post } = Astro.props;
const { Content } = await render(post);
---

<BaseLayout title={post.data.title} description={post.data.description}>
  <article class="max-w-3xl mx-auto px-4 py-20">
    <time class="text-sm text-gray-500">
      {post.data.pubDate.toLocaleDateString('en-US', {
        year: 'numeric', month: 'long', day: 'numeric'
      })}
    </time>
    <h1 class="text-4xl font-bold mt-2 mb-8">{post.data.title}</h1>

    <!-- This renders your Markdown content as HTML -->
    <div class="prose prose-lg max-w-none">
      <Content />
    </div>
  </article>
</BaseLayout>
```

**What `getStaticPaths` does:** At build time, Astro calls this function to know which pages to create. It says "for each blog post, create a page at `/blog/post-id` and pass the post data as props."

**Adding a new blog post from here on is as simple as creating a new `.md` file in `src/content/blog/`.** No databases, no CMS, no API calls. That's it.

### Step 5: Install the Tailwind Typography Plugin (for Blog Styling)

The `prose` class used above comes from a Tailwind plugin that beautifully styles Markdown content:

```bash
npm install @tailwindcss/typography
```

Then update your Tailwind config. Open `tailwind.config.mjs`:

```js
export default {
  content: ['./src/**/*.{astro,html,js,jsx,md,mdx,ts,tsx}'],
  theme: {
    extend: {},
  },
  plugins: [
    require('@tailwindcss/typography'),
  ],
};
```

---

## Part 6: Adding Interactivity (Islands)

Astro ships zero JavaScript by default. When you need something interactive (a mobile menu toggle, a contact form, an animated counter), you use **islands**.

An island is an interactive component that "hydrates" (becomes interactive) on the client. The rest of the page stays static HTML.

### Example: Interactive Mobile Menu with Preact

First, add Preact (lightweight alternative to React):

```bash
npx astro add preact
```

Create `src/components/MobileMenu.jsx`:

```jsx
import { useState } from 'preact/hooks';

export default function MobileMenu() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <div class="md:hidden">
      <button
        onClick={() => setIsOpen(!isOpen)}
        class="p-2"
        aria-label="Toggle menu"
      >
        {isOpen ? '✕' : '☰'}
      </button>

      {isOpen && (
        <div class="absolute top-16 left-0 right-0 bg-white shadow-lg p-4">
          <a href="/" class="block py-2">Home</a>
          <a href="/services" class="block py-2">Services</a>
          <a href="/blog" class="block py-2">Blog</a>
          <a href="/contact" class="block py-2">Contact</a>
        </div>
      )}
    </div>
  );
}
```

Use it in your layout with a **client directive**:

```astro
---
import MobileMenu from '../components/MobileMenu.jsx';
---

<nav>
  <!-- Desktop nav links (hidden on mobile) -->
  <div class="hidden md:flex gap-6">
    <a href="/">Home</a>
    <a href="/services">Services</a>
    <a href="/blog">Blog</a>
    <a href="/contact">Contact</a>
  </div>

  <!-- Mobile menu (interactive island) -->
  <MobileMenu client:load />
</nav>
```

### Client Directives Explained

| Directive | When JS loads | Use for |
|-----------|--------------|---------|
| `client:load` | Immediately on page load | Navigation menus, critical UI |
| `client:visible` | When element scrolls into view | Below-the-fold content, animations |
| `client:idle` | After page finishes loading | Non-critical widgets, analytics |
| `client:media="(max-width: 768px)"` | Only on matching screen size | Mobile-only components |

**Without a `client:` directive, a .jsx component renders its initial HTML but has NO interactivity.** This is the most common beginner mistake.

---

## Part 7: SEO and AEO Setup

### Essential SEO Component

Create `src/components/SEO.astro`:

```astro
---
interface Props {
  title: string;
  description: string;
  image?: string;
  article?: boolean;
  publishDate?: Date;
}

const {
  title,
  description,
  image = '/og-default.jpg',
  article = false,
  publishDate,
} = Astro.props;

const canonicalURL = new URL(Astro.url.pathname, Astro.site);
---

<!-- Primary Meta Tags -->
<title>{title} | Your Agency Name</title>
<meta name="title" content={title} />
<meta name="description" content={description} />
<link rel="canonical" href={canonicalURL} />

<!-- Open Graph / Facebook -->
<meta property="og:type" content={article ? 'article' : 'website'} />
<meta property="og:url" content={canonicalURL} />
<meta property="og:title" content={title} />
<meta property="og:description" content={description} />
<meta property="og:image" content={new URL(image, Astro.site)} />

<!-- Twitter -->
<meta property="twitter:card" content="summary_large_image" />
<meta property="twitter:url" content={canonicalURL} />
<meta property="twitter:title" content={title} />
<meta property="twitter:description" content={description} />
<meta property="twitter:image" content={new URL(image, Astro.site)} />

{publishDate && (
  <meta property="article:published_time" content={publishDate.toISOString()} />
)}
```

Then update your BaseLayout to use it:

```astro
---
import SEO from '../components/SEO.astro';

const { title, description, image, article, publishDate } = Astro.props;
---

<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <SEO title={title} description={description} image={image} article={article} publishDate={publishDate} />
  </head>
  <!-- ... rest of layout -->
</html>
```

### AEO: Schema.org Structured Data

For AI engines (ChatGPT, Perplexity, Google AI Overviews) to understand and cite your content, add structured data.

Create `src/components/SchemaOrg.astro`:

```astro
---
interface Props {
  type: 'Organization' | 'Article' | 'Service' | 'FAQPage';
  data: Record<string, any>;
}

const { type, data } = Astro.props;

const schema = {
  '@context': 'https://schema.org',
  '@type': type,
  ...data,
};
---

<script type="application/ld+json" set:html={JSON.stringify(schema)} />
```

Use it on your homepage:

```astro
<SchemaOrg
  type="Organization"
  data={{
    name: "Your Agency Name",
    url: "https://yourdomain.com",
    description: "Web development and AI automation agency",
    sameAs: [
      "https://twitter.com/youragency",
      "https://linkedin.com/company/youragency"
    ],
    serviceType: ["Web Development", "AI Automation", "SEO"],
  }}
/>
```

Use it on blog posts:

```astro
<SchemaOrg
  type="Article"
  data={{
    headline: post.data.title,
    description: post.data.description,
    datePublished: post.data.pubDate.toISOString(),
    author: { '@type': 'Person', name: post.data.author },
  }}
/>
```

### Sitemap and RSS

```bash
npx astro add sitemap
```

Add your site URL in `astro.config.mjs`:

```js
import { defineConfig } from 'astro/config';
import tailwind from '@astrojs/tailwind';
import sitemap from '@astrojs/sitemap';

export default defineConfig({
  site: 'https://yourdomain.com',
  integrations: [tailwind(), sitemap()],
});
```

Your sitemap will be automatically generated at `/sitemap-index.xml` when you build.

---

## Part 8: Deployment

### Building for Production

```bash
npm run build
```

This creates a `dist/` folder with pure static HTML, CSS, and minimal JS. This is what gets deployed.

### Preview Locally Before Deploying

```bash
npm run preview
```

### Deploy to Cloudflare Pages (Recommended — Free)

1. Push your code to GitHub
2. Go to [dash.cloudflare.com](https://dash.cloudflare.com) → Pages → Create a project
3. Connect your GitHub repo
4. Build settings:
   - Build command: `npm run build`
   - Build output directory: `dist`
5. Deploy

Every time you push to GitHub, your site auto-deploys. Free SSL, global CDN, custom domain support.

### Alternative: Deploy to Vercel (Also Free)

```bash
npm install -g vercel
vercel
```

Follow the prompts. Similar auto-deploy from GitHub.

---

## Part 9: Common Mistakes to Avoid

These are the mistakes that cause the most backtracking. Read this section carefully.

### Mistake 1: Not Planning Your URL Structure First

**Problem:** You start building pages randomly and end up with messy URLs like `/services-page` and `/our-services/web-development-services` that you later need to change, breaking links and SEO.

**Solution:** Plan your site map before writing any code:

```
/                           ← Homepage
/services                   ← Services overview
/services/web-development   ← Individual service
/services/ai-automation     ← Individual service
/blog                       ← Blog listing
/blog/post-slug             ← Individual post
/about                      ← About page
/contact                    ← Contact page
/case-studies               ← Portfolio/case studies (add later)
```

Write this down. Stick to it. Use lowercase, hyphens, and keep it shallow (max 2 levels deep).

### Mistake 2: Not Using a Layout from Day One

**Problem:** You copy-paste the `<html>`, `<head>`, and navigation into every page. Then you need to change the nav and have to edit 15 files.

**Solution:** Create your BaseLayout first (as shown in Part 5). Every page should use it from the start. If you need variations (e.g., a blog layout with a sidebar), create a second layout that wraps or extends the base.

### Mistake 3: Putting Everything in One Giant Component

**Problem:** Your homepage becomes 500 lines of HTML in a single file. It's impossible to find anything or reuse sections.

**Solution:** Break your page into components early:

```
src/components/
├── Header.astro           ← Site navigation
├── Footer.astro           ← Site footer
├── Hero.astro             ← Homepage hero section
├── ServiceCard.astro      ← Individual service card
├── TestimonialCard.astro  ← Individual testimonial
├── CTASection.astro       ← Call-to-action section
└── BlogPostCard.astro     ← Blog post preview card
```

**Rule of thumb:** If a section is longer than ~50 lines or used more than once, make it a component.

### Mistake 4: Forgetting `client:` Directives on Interactive Components

**Problem:** You create a React/Preact component with `useState` or click handlers, but nothing is interactive on the page.

**Solution:** You MUST add a `client:` directive when using the component:

```astro
<!-- WRONG: Renders static HTML only, no interactivity -->
<ContactForm />

<!-- RIGHT: JavaScript loads and makes it interactive -->
<ContactForm client:load />
```

### Mistake 5: Importing Images Wrong

**Problem:** Images in `src/` don't show up, or images are massive and slow.

**Solution:** Know the two ways to handle images:

```astro
<!-- Method 1: Images in public/ — simple, no optimization -->
<img src="/images/hero.jpg" alt="Hero" />

<!-- Method 2: Images in src/ — optimized by Astro (recommended) -->
---
import heroImage from '../assets/hero.jpg';
import { Image } from 'astro:assets';
---
<Image src={heroImage} alt="Hero" width={1200} />
```

Use Method 2 for most images. Astro automatically converts them to modern formats (WebP/AVIF) and optimizes file size.

Create an `src/assets/` folder for images you want optimized.

### Mistake 6: Not Setting Up Content Collections Properly

**Problem:** You try to add blog posts as `.astro` files in `pages/blog/`, manually writing HTML for each post. Later, you can't query, filter, or sort them.

**Solution:** Always use Content Collections for blog posts (as shown in Part 5, Step 4). The upfront setup pays off immediately — you get type-safe frontmatter, automatic validation, and easy querying.

### Mistake 7: Hardcoding Data That Should Be Dynamic

**Problem:** You hardcode your service names, team members, or testimonials directly in the HTML. Updating them means hunting through template code.

**Solution:** Keep data separate from templates:

Create `src/data/services.js`:

```js
export const services = [
  {
    title: "Web Development",
    description: "Fast, modern websites built with cutting-edge tech.",
    icon: "🌐",
    slug: "web-development",
  },
  {
    title: "AI Automation",
    description: "Automate repetitive tasks with intelligent AI workflows.",
    icon: "🤖",
    slug: "ai-automation",
  },
  {
    title: "SEO & AEO",
    description: "Get found by both search engines and AI assistants.",
    icon: "📈",
    slug: "seo-aeo",
  },
];
```

Then in your page:

```astro
---
import { services } from '../data/services.js';
import ServiceCard from '../components/ServiceCard.astro';
---

{services.map(service => <ServiceCard {...service} />)}
```

Now updating a service means editing one data file, and it updates everywhere.

### Mistake 8: Ignoring the `astro.config.mjs` Site URL

**Problem:** Your sitemap, canonical URLs, and OG images all have `localhost` or `undefined` as the domain.

**Solution:** Set `site` in your config immediately:

```js
export default defineConfig({
  site: 'https://yourdomain.com',
  // ... rest of config
});
```

Even if you don't have the domain yet, use a placeholder. You can change it later.

### Mistake 9: Not Using Git Commits Frequently

**Problem:** You make a big change that breaks something and can't get back to the working version.

**Solution:** Commit after every working change:

```bash
git add .
git commit -m "Add blog listing page"
```

Do this every time something works. It takes 5 seconds and saves hours.

### Mistake 10: Over-Engineering from the Start

**Problem:** You spend weeks setting up a headless CMS, authentication, dark mode, i18n, animations, and a design system before having a single page live.

**Solution:** Follow this order:
1. Get all pages built with basic content and styling → **Deploy**
2. Add the blog with Content Collections → **Deploy**
3. Add SEO/AEO metadata → **Deploy**
4. Polish design and animations → **Deploy**
5. Add nice-to-haves (dark mode, CMS, etc.) → **Deploy**

Ship early. Improve continuously.

---

## Part 10: Essential Terminal Commands Reference

```bash
# Development
npm run dev          # Start dev server (localhost:4321)
npm run build        # Build for production
npm run preview      # Preview production build locally

# Installing packages
npm install <package>           # Add a dependency
npx astro add <integration>    # Add an Astro integration

# Git
git add .                       # Stage all changes
git commit -m "message"         # Commit with a message
git push                        # Push to GitHub

# Troubleshooting
rm -rf node_modules && npm install  # Nuclear option: reinstall everything
npm run build                       # Check for build errors
```

---

## Part 11: Your Recommended File Structure (Final)

Here's the complete structure you should be working toward:

```
agency-site/
├── public/
│   ├── favicon.svg
│   ├── og-default.jpg          ← Default social sharing image
│   └── robots.txt
├── src/
│   ├── assets/                 ← Images for Astro optimization
│   │   ├── hero.jpg
│   │   └── team/
│   ├── components/
│   │   ├── Header.astro
│   │   ├── Footer.astro
│   │   ├── SEO.astro
│   │   ├── SchemaOrg.astro
│   │   ├── Hero.astro
│   │   ├── ServiceCard.astro
│   │   ├── BlogPostCard.astro
│   │   ├── CTASection.astro
│   │   └── MobileMenu.jsx      ← Interactive island
│   ├── content/
│   │   └── blog/
│   │       ├── first-post.md
│   │       └── second-post.md
│   ├── data/
│   │   ├── services.js
│   │   └── navigation.js
│   ├── layouts/
│   │   └── BaseLayout.astro
│   ├── pages/
│   │   ├── index.astro
│   │   ├── about.astro
│   │   ├── contact.astro
│   │   ├── services/
│   │   │   ├── index.astro
│   │   │   ├── web-development.astro
│   │   │   └── ai-automation.astro
│   │   └── blog/
│   │       ├── index.astro
│   │       └── [...slug].astro
│   ├── styles/
│   │   └── global.css
│   └── content.config.ts
├── astro.config.mjs
├── tailwind.config.mjs
└── package.json
```

---

## Quick Start Checklist

- [ ] Install Node.js and VS Code
- [ ] Create Astro project with `npm create astro@latest`
- [ ] Add Tailwind with `npx astro add tailwind`
- [ ] Set `site` URL in `astro.config.mjs`
- [ ] Create BaseLayout with SEO component
- [ ] Plan URL structure on paper
- [ ] Build pages using the layout
- [ ] Set up Content Collections for blog
- [ ] Add structured data (Schema.org)
- [ ] Add sitemap integration
- [ ] Deploy to Cloudflare Pages or Vercel
- [ ] Commit to git after every working change
