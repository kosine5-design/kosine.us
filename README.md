# kosine.us

Official website for KOSINE.

## Deployment

This site auto-deploys to SiteGround when changes are pushed to `main`.

**Stack:**
- Hosting: SiteGround
- CI/CD: GitHub Actions
- Management: NEXUS Command Center

## Local Development

```bash
# Clone
git clone https://github.com/kosine5-design/kosine.us.git

# Make changes to site files

# Push to deploy
git add .
git commit -m "Update site"
git push
```

## Commands

From NEXUS Command Center:
- `kosine-deploy` - Manual deployment
- `kosine-status` - Server status
- `kosine-pull` - Pull from server
- `ssh siteground` - SSH access

---

Managed by **NEXUS Command Center**
