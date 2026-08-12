![Banner](docs/images/cms-banner.png)

# The Empower Publishing Engine

> A client-owned publishing platform that transforms Google Workspace into a modern headless content management system.

---

## Overview

The Empower Publishing Engine allows organisations to publish content directly from Google Workspace without relying on traditional CMS platforms.

Content is written in familiar Google Docs, managed through Google Sheets, automatically converted into Markdown, committed to GitHub, and deployed through Vercel.

We no longer need to rely on WordPress, databases, CMS licences or be trapped by vendor lock-in.
No vendor lock-in.

![Architecture](docs/images/publishing-engine-architecture.png)

---

## Why I Built It

Most publishing systems expect organisations to change the way they work. Content authors are asked to learn unfamiliar editors, marketing teams become dependent on proprietary content management systems, and businesses gradually find themselves locked into platforms that charge increasing subscription fees while making it difficult to move elsewhere.

The Empower Publishing Engine was built from a different philosophy. Instead of forcing people into a new way of working, it automates the process around the tools they already know. Writers continue creating content in Google Docs, editors manage publication status through Google Sheets, and the publishing engine quietly handles everything else in the background.

Once an article is marked as ready, the system converts it into production-ready MDX, extracts and uploads images, commits the content to GitHub using the GitHub REST API, and triggers a new deployment through Vercel. In around forty-five seconds, the article is available on the live website without anyone manually copying files, logging into a CMS or touching source code.

The result is a publishing workflow that feels familiar to non-technical teams while delivering all the benefits of modern software engineering, including version control, automated deployments, complete infrastructure ownership and the freedom to evolve without vendor lock-in.

---

## The Workflow

![Workflow](docs/images/workflow-to-website.png)

1. Write content in Google Docs
2. Register the document in Google Sheets
3. Publish with one click
4. Google Apps Script converts the document into MDX
5. Images are uploaded automatically
6. Content is committed to GitHub
7. Vercel deploys the website
8. Live in around 45 seconds

---

## Architecture

The platform consists of six components.

| Component | Responsibility |
|------------|----------------|
| Google Docs | Content authoring |
| Google Sheets | Editorial control panel |
| Google Apps Script | Publishing engine |
| GitHub | Version-controlled content repository |
| Vercel/Netlify etc | Continuous deployment |
| Astro/Next.js | Static website |

---

## Features

- Google Workspace native
- Client-owned infrastructure
- Zero monthly CMS fees
- Version controlled
- Automatic image handling
- Automatic frontmatter generation (.md or .mdx)
- GitHub REST API integration
- Vercel auto deployment
- Static site generation
- Secure OAuth authentication
- Editorial approval workflow
- Metadata management

---

## Benefits

### Your content stays yours

Everything lives inside services you already own.

There is no proprietary database and no hidden export process.

---

### No vendor lock-in

Every document exists as a Google Doc.

Every article becomes Markdown.

Every deployment is version controlled.

If you ever stop using the platform, your content remains accessible.

---

### Built for non-technical teams

Editors never touch Git.

Writers never touch Markdown.

Developers never copy and paste.

The automation handles every stage.

---

## Typical Use Cases

- Company websites
- Blogs
- Knowledge bases
- Case studies
- Documentation
- Internal publishing
- Marketing websites
- Charity websites
- Multi-author editorial teams

---

## Built With

<p>

<img src="https://img.shields.io/badge/Google_Docs-4285F4?style=for-the-badge&logo=googledocs&logoColor=white">

<img src="https://img.shields.io/badge/Google_Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white">

<img src="https://img.shields.io/badge/Apps_Script-34A853?style=for-the-badge">

<img src="https://img.shields.io/badge/GitHub_REST_API-181717?style=for-the-badge&logo=github">

<img src="https://img.shields.io/badge/Astro-FF5D01?style=for-the-badge&logo=astro">

<img src="https://img.shields.io/badge/MDX-000000?style=for-the-badge">

<img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel">

</p>

---

## Repository

This repository documents the architecture and engineering approach behind the Empower Publishing Engine.

Production implementations remain private.

---

## Philosophy

> Your Content.
>
> Your System.
>
> Your Freedom.

---

## Looking for a client-owned publishing platform?

The Empower Publishing Engine is available as a bespoke implementation for organisations that want to replace traditional CMS platforms with a modern, automated publishing workflow built on Google Workspace.
<p align="center">
  <strong>➡️ Learn more at https://empowerautomation.co.uk/publishing-engine</strong>
</p>

<p align="center">
  <a href="https://empowerautomation.co.uk/publishing-engine">
    <img src="docs/images/automation-banner.png" alt="Learn more about the Empower Publishing Engine">
  </a>
</p>
