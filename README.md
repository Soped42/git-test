# GitTest

> We build modern, resilient, and scalable capabilities tailored to your goals. Launch faster, operate smarter, and outperform expectations.

Built automatically with **Ultron Autonomous Website Factory** on 2026-11-27.

## 🌐 Production Architecture
- **Framework**: Semantic Jamstack (HTML5 / Tailwind CSS / Vanilla JS)
- **Quality Standards**: WCAG AA Accessible, Mobile-First, 100/100 Core Web Vitals Ready
- **SEO & Social Graph**: OpenGraph, Twitter Cards, XML Sitemap, Schema.org JSON-LD

## 🚀 Deployment Options
### 1. Direct one.com Hosting Deployment
You can deploy directly to one.com via SFTP:
```bash
ultron deploy git-test --target onecom
```

### 2. GitHub Export & Automated CI/CD
Initialize and push to GitHub:
```bash
ultron deploy git-test --target github
```
Whenever commits are pushed to `main`, GitHub Actions (`.github/workflows/deploy.yml`) will automatically sync the production files to your one.com webspace.

### 3. Local Preview
Preview the site locally:
```bash
ultron serve git-test --port 8080
```
