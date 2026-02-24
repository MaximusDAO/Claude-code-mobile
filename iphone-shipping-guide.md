# Ship Real Products From Your iPhone With Claude Code

A practical guide to building and deploying software entirely from your phone.

---

## Why This Works Now

Claude Code runs in the cloud. Your iPhone is just the window. When you open a Claude Code session on the web or the Claude iOS app and connect it to a GitHub repo, Claude gets a full virtual machine — terminal, package manager, build tools, git — and works autonomously. You describe what you want. Claude writes the code, commits it, and opens a pull request. You review and merge from your phone's browser. The deployment platform picks up the merge and ships it.

No laptop required at any step.

---

## Step 0: Pick a Plan

Claude Code requires a paid Anthropic subscription. Here are the tiers that include it:

| Plan | Price | Claude Code Access | Best For |
|------|-------|--------------------|----------|
| **Pro** | $20/month | Yes (included) | Getting started, side projects, occasional use |
| **Max 5x** | $100/month | Yes (5x Pro usage) | Regular builders shipping weekly |
| **Max 20x** | $200/month | Yes (20x Pro usage) | Daily power users, multiple parallel tasks |
| **Team** | $25/user/month (standard) / $150/user/month (premium) | Premium seats include Claude Code | Small teams |
| **Enterprise** | Custom | Yes | Organizations with compliance needs |

**Recommendation:** Start with **Pro at $20/month**. It gives you Claude Code access and enough usage to ship a real project. Upgrade to Max when you hit rate limits regularly. The Max plan at $200/month has been shown to be roughly 18x cheaper than equivalent API usage for heavy coding workflows.

The free plan does not include Claude Code.

---

## Step 1: Set Up GitHub (From Your iPhone)

Everything starts with a GitHub account and a repository.

### Create a GitHub Account

1. Open Safari (or any browser) on your iPhone
2. Go to **github.com** and tap **Sign up**
3. Use your email, create a username and password
4. Verify your email — you now have a GitHub account

### Create a Repository

1. On github.com, tap the **+** icon in the top right, then **New repository**
2. Name it something real — `landing-page`, `data-dashboard`, `my-contract`, whatever you're building
3. Set it to **Public** (required for free GitHub Pages hosting; private works with Vercel)
4. Check **Add a README file**
5. Tap **Create repository**

That's it. You have a repo with a main branch ready to go.

---

## Step 2: Connect Claude Code to Your Repo

### Option A: Claude Code on the Web (Recommended for iPhone)

1. Go to **claude.ai** in your iPhone browser
2. Sign in with your Anthropic account (Pro or Max)
3. Open **Claude Code** from the interface
4. Connect your GitHub account when prompted — this installs the Claude GitHub App and lets Claude access your repos
5. Select the repository you just created
6. You're in. You now have a cloud session with a full development environment cloned from your repo

### Option B: Claude iOS App

1. Download the **Claude** app from the App Store
2. Sign in with your Anthropic account
3. Access Claude Code sessions directly from the app
4. Connect to GitHub the same way — select a repo, start building

### Granting Repository Access

When you first connect, Claude will ask to install a GitHub App on your account. You can choose:

- **All repositories** — easiest, lets you jump between projects
- **Select repositories** — more locked down, grant access one repo at a time

For private repos, you must explicitly grant access through the GitHub App settings.

---

## Step 3: Set Environment Privileges

Before Claude can build and deploy, the session environment needs the right permissions.

### What Claude Code Gets Automatically

Each web session spins up an isolated VM with:
- Node.js, Python, and common runtimes pre-installed
- `npm`, `pip`, `cargo`, and other package managers
- `git` configured and authenticated to your GitHub
- Full terminal access

### What You May Need to Configure

- **Environment variables / secrets**: If your project needs API keys (e.g., for a database, third-party API, or deployment token), you can set these in your repo's GitHub Actions secrets or pass them in your prompt context
- **GitHub Pages**: Enable under repo **Settings > Pages > Source > Deploy from branch > main**
- **Vercel**: Connect your GitHub repo to Vercel at vercel.com — it auto-deploys on push to main
- **Custom domains**: Configure in GitHub Pages settings or your Vercel dashboard

### Session Start Hook (Optional)

You can create a `.claude/settings.json` in your repo to run setup commands automatically when Claude Code starts a session. This is useful for installing dependencies or running initial configuration.

---

## Step 4: Build Something — Starter Prompts

Here are real prompts you can paste into Claude Code to ship actual products from your iPhone.

### Product Landing Page

```
Create a responsive product landing page for a SaaS tool called "ShipFast".
Include: hero section with headline and CTA, features grid (3 features with icons),
pricing section (free/pro/enterprise tiers), FAQ accordion, and a footer.
Use vanilla HTML, CSS, and JavaScript — no frameworks. Make it look modern with
a dark theme. Add an email signup form that posts to a configurable endpoint.
Put everything in index.html so it works with GitHub Pages. Commit and push.
```

### Data Collection Dashboard

```
Build a client-side data collection and visualization dashboard. It should:
1. Have a form where users can input data points (date, category, value)
2. Store data in localStorage
3. Display an interactive table with sort and filter
4. Show a summary chart using Chart.js loaded from CDN
5. Include export to CSV functionality
All in a single index.html file for GitHub Pages deployment. Use clean,
professional styling. Commit to main and push.
```

### Solidity Smart Contract

```
Create a Solidity smart contract project with:
1. An ERC-20 token contract called "BuildToken" (symbol: BLD) with:
   - 1 million total supply
   - Minting function (owner only)
   - Burn function
   - Transfer with event logging
2. A Hardhat project structure with hardhat.config.js
3. A deployment script for Sepolia testnet
4. Unit tests using Hardhat + Chai covering all functions
5. A README.md with deployment instructions
Commit everything and push.
```

### Markdown Research Report

```
Create a detailed markdown report on [YOUR TOPIC]. Structure it with:
- Executive summary
- Key findings with data points
- Analysis with subheadings
- Conclusions and recommendations
- Sources section
Write it as report.md in the root of the repo. Make it publication-ready
with proper markdown formatting, tables where useful, and clear section breaks.
Commit and push.
```

### API Proxy / Serverless Function (Vercel)

```
Create a Vercel-ready project with:
1. A static index.html frontend with a search input
2. An api/search.js serverless function that proxies requests to
   [some public API] and returns formatted JSON
3. vercel.json configured for the API routes
4. A README explaining how to deploy
Commit and push. I'll connect this repo to Vercel for deployment.
```

---

## Step 5: Deploy to Production

### Option A: GitHub Pages (Free, Simple, Static)

**Best for:** Landing pages, documentation, portfolios, client-side apps, reports, anything that's HTML/CSS/JS with no server-side logic.

**How to enable:**

1. Go to your repo on github.com (on your phone)
2. Tap **Settings** > **Pages**
3. Under **Source**, select **Deploy from a branch**
4. Choose **main** branch, root folder `/`
5. Tap **Save**

Your site is live at `https://yourusername.github.io/repo-name/` within a minute. Every push to main auto-deploys.

**When to use GitHub Pages:**
- Your project is pure HTML/CSS/JS (no backend)
- You want zero configuration
- You don't need serverless functions, server-side rendering, or environment variables at runtime
- You want truly free hosting with no usage limits that matter for small projects
- You're publishing a report, docs, or a simple tool

### Option B: Vercel (Free Tier, Dynamic)

**Best for:** Next.js apps, React/Vue/Svelte projects, anything needing serverless API routes, preview deployments per PR, or server-side rendering.

**How to connect:**

1. Go to **vercel.com** in your phone browser
2. Sign up / sign in with your GitHub account
3. Tap **Add New Project**
4. Import your GitHub repo
5. Vercel auto-detects the framework and configures the build
6. Tap **Deploy**

Every push to main deploys to production. Every PR gets a unique preview URL.

**When to use Vercel:**
- You're using a framework (Next.js, SvelteKit, Nuxt, etc.)
- You need serverless API routes (`/api/*` functions)
- You want automatic preview deployments for pull requests
- You need environment variables injected at build or runtime
- You're building something dynamic that GitHub Pages can't handle

### Quick Decision Guide

| Question | GitHub Pages | Vercel |
|----------|-------------|--------|
| Pure static HTML/CSS/JS? | Yes | Overkill |
| Need serverless functions? | No | Yes |
| Using Next.js / React framework? | Awkward | Perfect |
| Want zero config? | Yes | Close |
| Need preview deploys per PR? | No | Yes |
| Cost | Free | Free tier (generous limits) |
| Custom domain | Yes (free) | Yes (free) |

---

## Step 6: Publish Reports and Docs on mdx.limo

For markdown reports, research docs, or any written content you generate with Claude Code, **mdx.limo** is the fastest way to publish.

### What is mdx.limo?

[mdx.limo](https://www.mdx.limo/) is a free markdown publishing platform. No signup required. You write or paste markdown, get a shareable link instantly. It supports both `.md` and `.mdx` (markdown with JSX components).

### How to Use It

1. Have Claude Code generate a markdown report in your repo
2. Open the raw markdown file on GitHub from your phone
3. Copy the content
4. Go to **mdx.limo** and paste it
5. Get an instant shareable link

### When mdx.limo Makes Sense

- You want to share a report or analysis without deploying a whole site
- You need a quick, clean rendered view of markdown
- You're publishing research, meeting notes, or documentation for others to read
- You want to share Claude Code's output with someone who doesn't use GitHub

### Alternative: Publish Markdown via GitHub Pages

If you want a permanent URL tied to your repo, just commit your `.md` files and enable GitHub Pages. GitHub renders markdown files natively. Your `report.md` becomes accessible at `https://yourusername.github.io/repo-name/report` (with a Jekyll theme) or you can use a static site generator.

---

## The Full Workflow (iPhone Only)

Here's the end-to-end loop:

```
1. Open claude.ai or Claude iOS app
2. Start a Claude Code session → connect to your GitHub repo
3. Describe what you want to build in plain English
4. Claude writes the code, tests it, commits, and pushes
5. Merge the PR from your phone (github.com in Safari)
6. GitHub Pages / Vercel auto-deploys to production
7. Share the live URL
```

You can run multiple Claude Code sessions in parallel on different repos. Start a landing page in one session, a smart contract in another, and a data dashboard in a third. Each one works independently and creates its own PR when done.

---

## Tips for Effective iPhone Prompting

- **Be specific about file structure.** Say "put everything in index.html" or "use standard Next.js project structure" — don't leave Claude guessing.
- **Specify the deployment target.** Say "this will deploy on GitHub Pages" or "this is a Vercel project" so Claude configures accordingly.
- **Ask for commits.** End prompts with "commit and push to main" or "create a PR" to keep the git workflow moving.
- **Use follow-up messages.** Claude Code sessions persist. You can say "now add a contact form to the landing page" and Claude will build on the existing code.
- **Request tests.** Say "include unit tests" or "add a test script in package.json" — Claude will write and run them.
- **Start simple, iterate.** Ship a working V1 first, then prompt for improvements in follow-up messages.

---

## What You Can Realistically Ship From Your iPhone

- Static marketing and landing pages
- Client-side web apps (dashboards, calculators, tools)
- Full-stack Next.js applications (via Vercel)
- Smart contracts with test suites
- Python scripts and data pipelines
- API endpoints and serverless functions
- Documentation sites
- Research reports and analyses
- Open source packages published to npm
- GitHub Actions and CI/CD pipelines

The constraint isn't the device — it's the idea. Claude Code runs in the cloud with full tooling. Your iPhone is just the remote control.
