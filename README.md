# Living Water International Ministry Website

A modern, fast church website built with [Astro](https://astro.build) and [Decap CMS](https://decapcms.org).

**Live site:** [livingwater.cccvasp.org](https://livingwater.cccvasp.org)

---

## Quick Start

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or later
- [Git](https://git-scm.com/)

### Install & Run

```bash
# Clone the repository
git clone https://github.com/your-org/living-water-site.git
cd living-water-site

# Install dependencies
npm install

# Start development server (with live reload)
npm run dev
```

Open [http://localhost:4321](http://localhost:4321) in your browser.

### Build for Production

```bash
npm run build     # Generates static files in /dist
npm run preview   # Preview the production build locally
```

---

## Project Structure

```
living-water-site/
├── public/
│   ├── admin/           # Decap CMS admin interface
│   │   ├── index.html
│   │   └── config.yml   # CMS field configuration
│   ├── images/          # Static images
│   └── favicon.svg
├── src/
│   ├── components/      # Reusable UI components
│   │   ├── Header.astro
│   │   └── Footer.astro
│   ├── content/         # Markdown content (managed via CMS)
│   │   ├── sermons/     # Sermon entries
│   │   ├── events/      # Event entries
│   │   └── small-groups/# Small group entries
│   ├── layouts/
│   │   └── BaseLayout.astro
│   ├── pages/           # Website pages (routes)
│   │   ├── index.astro       # Home
│   │   ├── about.astro       # About Us
│   │   ├── sermons.astro     # Worship & Sermons
│   │   ├── events.astro      # Events
│   │   ├── small-groups.astro# Small Groups
│   │   ├── youth.astro       # Youth & Young Adults
│   │   └── contact.astro     # Contact / Visit Us
│   ├── styles/
│   │   └── global.css
│   └── content.config.ts     # Content collection schemas
├── astro.config.mjs
├── package.json
└── README.md
```

---

## How to Update Content

### Option 1: Decap CMS (Recommended for Non-Technical Users)

1. Go to [livingwater.cccvasp.org/admin/](https://livingwater.cccvasp.org/admin/)
2. Sign in with your GitHub account
3. Use the visual editor to add or edit sermons, events, and small groups
4. Click **Publish** — changes go live automatically

### Option 2: Edit Markdown Files Directly (For Developers)

1. Navigate to `src/content/sermons/`, `src/content/events/`, or `src/content/small-groups/`
2. Create or edit a `.md` file with the appropriate front matter (see existing files for examples)
3. Commit and push to `main` — the site rebuilds automatically

### Adding a New Sermon

Create a file like `src/content/sermons/2026-03-01-sermon-title.md`:

```markdown
---
title: "Sermon Title"
speaker: "Pastor Name"
date: "2026-03-01"
series: "Series Name"
scripture: "Book Chapter:Verse"
description: "A short description of the message."
audioUrl: "https://link-to-audio"
videoUrl: "https://link-to-video"
---

Optional sermon notes in Markdown here.
```

### Adding a New Event

Create a file like `src/content/events/2026-03-15-event-name.md`:

```markdown
---
title: "Event Name"
date: "2026-03-15"
time: "6:00 PM - 8:00 PM"
location: "Church Fellowship Hall"
description: "Short description of the event."
featured: true
---

More details in Markdown here.
```

---

## Deployment

### GitHub Pages

1. Push to the `main` branch
2. Set up GitHub Pages to deploy from GitHub Actions
3. Add a CNAME record: `livingwater.cccvasp.org` → `your-org.github.io`

### Netlify (Alternative)

1. Connect the GitHub repo to Netlify
2. Build command: `npm run build`
3. Publish directory: `dist`
4. Add custom domain in Netlify settings

---

## Setting Up Decap CMS

1. Update `public/admin/config.yml`:
   - Replace `your-github-org/living-water-site` with your actual GitHub repository
2. Set up GitHub OAuth:
   - Register an OAuth app at [github.com/settings/developers](https://github.com/settings/developers)
   - Or use Netlify Identity / Git Gateway for easier setup
3. Team members need GitHub access to the repository to use the CMS

---

## For Teen Volunteers — Onboarding Guide

Welcome to the Living Water website team! This guide walks you through everything
you need to get set up. Don't worry if this is your first time — we'll help you
through each step.

### Step 1: Create Your Own GitHub Account

Every volunteer uses their **own personal GitHub account** (not a shared church
account). This keeps things secure and lets us see who made each change.

1. Go to [github.com/signup](https://github.com/signup)
2. Sign up with your personal email address
3. Choose a username (e.g., `sarah-park` or `kevin-wang-2026`)
4. Verify your email address

> **Important:** You do NOT need the church's GitHub password. Everyone uses their
> own account and gets invited to the project.

### Step 2: Get Added to the Repository

Ask the **Website Coordinator** or **Technical Lead** to invite you as a
collaborator. They will:

1. Go to the repository on GitHub → **Settings** → **Collaborators**
2. Click **Add people** and search for your GitHub username
3. You'll receive an email invitation — click **Accept**

Once accepted, you can push code and use the CMS.

### Step 3: Set Up SSH Key (Recommended — One-Time Setup)

SSH keys let you push and pull code without typing a password every time.

**On Mac/Linux** — open Terminal:
```bash
# Generate a new SSH key (press Enter for all prompts)
ssh-keygen -t ed25519 -C "your-email@example.com"

# Start the SSH agent
eval "$(ssh-agent -s)"

# Add your key
ssh-add ~/.ssh/id_ed25519

# Copy the public key to your clipboard
# Mac:
pbcopy < ~/.ssh/id_ed25519.pub
# Linux:
cat ~/.ssh/id_ed25519.pub
```

**On Windows** — open Git Bash (installed with Git):
```bash
# Generate a new SSH key
ssh-keygen -t ed25519 -C "your-email@example.com"

# Start the SSH agent
eval "$(ssh-agent -s)"

# Add your key
ssh-add ~/.ssh/id_ed25519

# Copy the public key
clip < ~/.ssh/id_ed25519.pub
```

**Then add the key to your GitHub account:**
1. Go to [github.com/settings/keys](https://github.com/settings/keys)
2. Click **New SSH key**
3. Give it a title (e.g., "My Laptop")
4. Paste the key you copied and click **Add SSH key**

**Test that it works:**
```bash
ssh -T git@github.com
# You should see: "Hi your-username! You've successfully authenticated..."
```

### Step 3 (Alternative): Use a Personal Access Token

If you prefer HTTPS over SSH:

1. Go to [github.com/settings/tokens](https://github.com/settings/tokens?type=beta)
2. Click **Generate new token** (Fine-grained)
3. Give it a name like "Living Water Site"
4. Set an expiration (e.g., 90 days — you can renew it later)
5. Under **Repository access**, select **Only select repositories** → choose the site repo
6. Under **Permissions**, grant **Contents** → Read and Write
7. Click **Generate token** and **copy it immediately** (you won't see it again)

When you clone or push, Git will ask for your username and password. Use your
GitHub username and paste the token as the password.

> **Tip:** To avoid entering the token every time, run:
> ```bash
> git config --global credential.helper store
> ```
> The next time you enter it, Git will remember it.

### Step 4: Clone the Repository and Run Locally

```bash
# Using SSH (if you set up an SSH key):
git clone git@github.com:your-org/living-water-site.git

# Or using HTTPS (if you chose a personal access token):
git clone https://github.com/your-org/living-water-site.git

# Enter the project folder
cd living-water-site

# Install dependencies
npm install

# Start the local development server
npm run dev
```

Open [http://localhost:4321](http://localhost:4321) to see the site on your computer.

### Step 5: Make Changes and Push

```bash
# Check what files you changed
git status

# Stage your changes
git add .

# Commit with a short message describing what you did
git commit -m "Add new sermon for March 2"

# Push to GitHub (the site rebuilds automatically)
git push
```

### Step 6: Use the CMS (For Content-Only Updates)

If you're only adding sermons, events, or small group info, you don't need to
touch any code at all:

1. Go to [livingwater.cccvasp.org/admin/](https://livingwater.cccvasp.org/admin/)
2. Click **Login with GitHub** and authorize the app
3. Use the visual editor to create or edit content
4. Click **Publish** — done!

### Troubleshooting

| Problem | Solution |
|---------|----------|
| `Permission denied (publickey)` | Your SSH key isn't set up correctly. Re-do Step 3 or ask the Technical Lead for help. |
| `remote: Permission to ... denied` | You haven't been added as a collaborator yet. Ask the Website Coordinator. |
| `npm install` fails | Make sure Node.js v18+ is installed: run `node --version` to check. |
| CMS login doesn't work | Make sure you accepted the collaborator invitation email from GitHub. |
| Can't push to `main` | Pull first with `git pull`, resolve any conflicts, then try pushing again. |

### Need Help?

Reach out to the **Technical Lead** on our team group chat. No question is too
basic — we all started somewhere! You can also check the
[GitHub Docs](https://docs.github.com/en/get-started) for general Git tutorials.

---

## For the Website Coordinator — Managing Team Access

### Setting Up the GitHub Organization (One-Time)

1. Go to [github.com/organizations/plan](https://github.com/organizations/plan)
2. Create a free organization (e.g., `cccvasp-livingwater`)
3. Transfer or create the repository under this organization
4. Go to **Settings** → **Member privileges** → set base permissions to **Write**

### Adding a New Volunteer

1. Go to the repository → **Settings** → **Collaborators and teams**
2. Click **Add people**
3. Search by their GitHub username and select **Write** access
4. They'll get an email invitation to accept

### Removing a Volunteer

When someone graduates or steps down:
1. Go to **Settings** → **Collaborators and teams**
2. Click the **X** next to their name
3. Their access is revoked immediately — no shared passwords to change

### Access Levels Quick Reference

| Role | GitHub Permission | What They Can Do |
|------|-------------------|------------------|
| Teen Developer | Write | Push code, use CMS, create branches |
| Content Creator | Write | Use CMS to add sermons/events/groups |
| Technical Lead | Admin | Manage settings, add/remove collaborators |
| Website Coordinator | Admin (Owner) | Full control, manage billing and org settings |

---

## Tech Stack

- **[Astro](https://astro.build)** — Static site generator (fast, modern, easy to learn)
- **[Decap CMS](https://decapcms.org)** — Git-based content management (browser editor)
- **Vanilla CSS** — No framework dependencies, easy to customize
- **Markdown** — Simple content format for sermons, events, and groups
