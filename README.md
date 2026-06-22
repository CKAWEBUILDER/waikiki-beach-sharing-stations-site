# Waikiki Beach Sharing Stations Website

Static outreach website for the public-facing Waikiki Beach Sharing Stations proposal.

## Agent Start

Before any Codex, Claude Code, Replit, or design-agent session, read:

1. `MEMORY.md`
2. `PROGRESS.md`
3. `COMMUNITY_OUTREACH_ROADMAP.md` when working on support, signers, Discord, Facebook, volunteers, or nonprofit outreach.

These files define the project vision, public/private boundary, agent roles, and handoff protocol.

## Local Preview

```bash
python3 -m http.server 3000
```

Then open `http://localhost:3000`.

## Petition Link

Update `config.js` when a real support form is ready:

```js
window.WBSS_CONFIG = {
  petitionUrl: "https://your-form-link.example"
};
```

Use a form that collects only what is needed:

- Name
- ZIP code or neighborhood
- Optional comment
- Email for verification

Do not publish supporter email addresses.

## Replit

This folder is Replit-ready as a static site. Import or upload only this `site/` folder, not the full private planning repo, because the full repo contains internal strategy notes.

For the public site repo, import:

https://github.com/CKAWEBUILDER/waikiki-beach-sharing-stations-site

Do not import the private planning repo into Replit for public deployment.
