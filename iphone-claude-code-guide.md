# Ship Real Products From Your iPhone With Claude Code

A practical guide to building and deploying software entirely from an iPhone using Claude Code on the web.

---

## What This Is

Claude Code is Anthropic's agentic coding tool. It reads your repo, writes code, runs commands, and pushes commits. The web version at [claude.ai/code](https://claude.ai/code) runs in any browser — including Safari on iPhone. That means you can build full applications, push to GitHub, and deploy to production without ever opening a laptop.

This guide covers the full workflow: account setup, pricing, connecting repos, deploying, and starter prompts to get shipping immediately.

---

## Pricing Tiers

Claude Code usage is tied to your Anthropic plan:

| Plan | Price | What You Get |
|------|-------|-------------|
| **Pro** | $20/month | Access to Claude Code with standard usage limits. Good for side projects and light daily use. You will hit rate limits on heavy sessions. |
| **Max 5x** | $100/month | 5x the usage of Pro. Enough for sustained daily building — multiple repos, longer sessions, bigger codebases. |
| **Max 20x** | $200/month | 20x the usage of Pro. For power users shipping multiple products or working on large codebases all day. |
| **Team** | $30/user/month (billed monthly) | Pro-level usage per seat plus collaboration features. For teams shipping together. |
| **Enterprise** | Custom pricing | SSO, audit logs, higher limits, dedicated support. |

**Which should you pick?** Start with Pro ($20). If you're regularly hitting rate limits mid-session, upgrade to Max 5x. Most individual builders find Max 5x is the sweet spot for serious daily use.

---

## Step 1: Create a GitHub Account

If you don't have one yet:

1. Open Safari on your iPhone
2. Go to [github.com](https://github.com)
3. Tap **Sign up**
4. Enter your email, create a password, choose a username
5. Verify your email
6. You now have a GitHub account with unlimited public and private repos

If you already have an account, just make sure you're signed in to GitHub in Safari before proceeding.

---

## Step 2: Create a Repository

Still in Safari on your iPhone:

1. Go to [github.com/new](https://github.com/new)
2. Enter a **Repository name** (e.g., `my-landing-page`, `data-dashboard`, `smart-contract`)
3. Add a short description
4. Choose **Public** or **Private**
5. Check **Add a README file** — this gives the repo an initial commit so Claude Code can connect to it
6. Tap **Create repository**

Keep the repo URL handy. It looks like: `https://github.com/yourusername/your-repo-name`

---

## Step 3: Connect Claude Code to Your Repo

1. Open Safari and go to [claude.ai](https://claude.ai)
2. Sign in with your Anthropic account (or create one and pick a plan)
3. Start a new conversation and select **Claude Code** — or go directly to [claude.ai/code](https://claude.ai/code)
4. Claude Code will prompt you to connect a GitHub repository
5. Authorize the GitHub integration when prompted — this lets Claude Code read and write to your repos
6. Select the repository you just created
7. Claude Code now has access to your codebase

---

## Step 4: Set Environment Privileges

When Claude Code needs to run commands (installing packages, running builds, executing scripts), it will ask for permission. On the web:

- You'll see prompts like **"Claude wants to run: npm install"** — tap **Allow** or **Allow All** for the session
- For build and deploy commands, Claude Code needs shell access — grant it when prompted
- If you're using environment variables (API keys, secrets), you can set them through the session or instruct Claude to create `.env` files (make sure `.env` is in your `.gitignore`)

**Tip for iPhone:** The permissions flow is the same as on desktop. The main difference is screen size — rotate to landscape when reviewing longer diffs if it helps.

---

## Deploying to Production

### Option A: GitHub Pages (Free, From Main Branch)

**When to use it:** Static sites. Landing pages, documentation, portfolios, marketing sites, reports, simple apps built with vanilla HTML/CSS/JS or static site generators.

**How it works:**

1. Tell Claude Code to build your site with the output in the root or a `/docs` folder
2. Push to `main`
3. Go to your repo on GitHub → **Settings** → **Pages**
4. Under Source, select **Deploy from a branch** → pick `main` and `/root` (or `/docs`)
5. Your site is live at `https://yourusername.github.io/your-repo-name`

**What you'd tell Claude Code:**

> "Build a landing page for [product]. Use vanilla HTML, CSS, and JS. Put all files in the root directory. Make sure index.html is the entry point. Push to main when done."

**GitHub Pages is ideal when:**
- Your site is purely static (no server, no database, no API routes)
- You want zero cost and zero configuration
- You're publishing reports, docs, or simple marketing sites
- You want automatic deploys on every push to main

### Option B: Vercel (Free Tier Available)

**When to use it:** Dynamic apps. Anything with server-side rendering, API routes, serverless functions, databases, authentication, or a framework like Next.js, SvelteKit, or Nuxt.

**How it works:**

1. Go to [vercel.com](https://vercel.com) and sign in with your GitHub account
2. Click **Import Project** and select your repo
3. Vercel auto-detects the framework and configures the build
4. Every push to `main` triggers an automatic deploy
5. You get a URL like `https://your-project.vercel.app`

**What you'd tell Claude Code:**

> "Build a Next.js app with [features]. Set up the project with the app router. Push to main when ready — I have Vercel connected for auto-deploy."

**Vercel is ideal when:**
- You're using a framework (Next.js, SvelteKit, Remix, Nuxt, Astro)
- You need API routes or serverless functions
- You need server-side rendering or dynamic content
- You want preview deployments on pull requests
- You need environment variables managed through a dashboard

### Option C: Other Platforms

- **Netlify** — Similar to Vercel, good for Jamstack sites and serverless functions
- **Railway** — Good for full-stack apps with databases, background jobs, cron tasks
- **Fly.io** — Good for containerized apps that need to run in specific regions
- **Cloudflare Pages** — Fast, free tier, good for static and edge-rendered sites

For most people starting out: **GitHub Pages for static, Vercel for everything else.**

---

## Publishing Markdown Reports on mdx.limo

[mdx.limo](https://mdx.limo) renders MDX files directly from GitHub as clean, readable web pages. This is useful for publishing research, analysis, reports, or documentation without setting up a site.

**How to use it:**

1. Have Claude Code create a `.mdx` file in your repo (e.g., `report.mdx`)
2. Push it to `main`
3. Your report is viewable at: `https://mdx.limo/yourusername/your-repo-name/main/report.mdx`

**What you'd tell Claude Code:**

> "Write up the analysis as an MDX file called report.mdx. Include charts using inline components if needed. Push to main."

This is great for one-off reports, research summaries, weekly updates, or sharing structured analysis without building a full site.

---

## Starter Prompts

Here are tested prompts you can paste directly into Claude Code on your iPhone to start building immediately.

### Product Landing Page

```
Build a responsive landing page for a product called [Your Product Name].

It should have:
- A hero section with headline, subheadline, and a CTA button
- A features section with 3-4 feature cards
- A pricing section with 3 tiers
- A footer with links
- Clean, modern design using vanilla HTML, CSS, and JS
- Mobile-first responsive layout
- index.html as the entry point in the root directory

Use a color scheme based on [color]. Make it production-ready.
Push to main when complete.
```

### Data Collection App

```
Build a simple data collection web app using Next.js and the app router.

It should have:
- A form where users can submit [type of data, e.g., "feedback", "survey responses", "email signups"]
- Form validation on the client side
- An API route that receives submissions and stores them in a JSON file (or logs them — keep it simple)
- A /submissions page that displays all collected data in a table
- Clean UI using Tailwind CSS
- Mobile-friendly layout

Initialize the project, install dependencies, and push to main.
```

### Solidity Smart Contract

```
Write a Solidity smart contract for [describe what it does, e.g., "an ERC-20 token called MyToken with symbol MTK and 1 million supply"].

Include:
- The contract code in contracts/MyToken.sol
- A Hardhat project setup with hardhat.config.js
- A deployment script in scripts/deploy.js
- A basic test in test/MyToken.test.js
- A README explaining how to compile, test, and deploy

Use OpenZeppelin contracts where appropriate. Target Solidity ^0.8.20.
Push everything to main.
```

### Dashboard / Internal Tool

```
Build a dashboard that displays [describe data, e.g., "sales metrics", "user analytics", "project status"].

Use Next.js with the app router and Tailwind CSS. Include:
- A sidebar navigation
- A main content area with cards showing key metrics
- A chart or graph section (use recharts or chart.js)
- A data table with sorting
- Mock data that's easy to replace with real API calls later
- Dark mode support

Push to main when complete.
```

### Markdown Report / Analysis

```
Create a detailed MDX report analyzing [topic].

Structure it with:
- An executive summary
- Key findings with supporting data
- Methodology section
- Conclusions and recommendations
- Clean formatting with headers, bullet points, and tables

Save it as report.mdx in the root of the repo.
Push to main so I can view it on mdx.limo.
```

---

## iPhone-Specific Tips

- **Use landscape mode** when reviewing diffs or reading longer code blocks
- **Use Safari's tab groups** to keep GitHub, Claude Code, and your deployed site in separate tabs
- **Copy-paste prompts** from your Notes app — write detailed prompts in Notes first, then paste into Claude Code
- **Bookmark your deploy URL** to your home screen for quick checking
- **Use GitHub Mobile app** alongside Safari for managing issues, PRs, and notifications
- **Session management** — Claude Code sessions on the web can be long-running. If you get disconnected, you can resume where you left off

---

## Typical Workflow on iPhone

Here's what the actual day-to-day looks like:

1. **Open Safari** → go to claude.ai/code
2. **Connect your repo** (or continue an existing session)
3. **Describe what you want built** in plain English — be specific about tech stack, features, and file structure
4. **Review the changes** Claude Code makes — read the diffs, approve the commands
5. **Tell Claude Code to push** to main (or to a feature branch if you want to review first)
6. **Check your deploy** — GitHub Pages rebuilds automatically, Vercel redeploys automatically
7. **Iterate** — describe what to change, fix, or add next

That's it. No IDE, no terminal, no laptop. Just your iPhone, a browser, and clear prompts.

---

## What You Can Realistically Build From an iPhone

This isn't a toy workflow. People are shipping real things:

- **Marketing sites and landing pages** — GitHub Pages
- **Full-stack web apps** — Next.js on Vercel
- **APIs and backends** — Node/Python on Railway or Fly.io
- **Smart contracts** — Solidity projects pushed to GitHub, deployed via Hardhat scripts
- **Data dashboards** — React apps with chart libraries
- **Chrome extensions** — built and packaged, ready for the Chrome Web Store
- **NPM packages** — built, tested, and published
- **Reports and documentation** — MDX on mdx.limo or GitHub Pages

The constraint isn't the device. It's how clearly you can describe what you want.

---

*Built and pushed from an iPhone using Claude Code.*
