# Waikiki Beach Sharing Stations Website

Static outreach website for the public-facing Waikiki Beach Sharing Stations proposal.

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

