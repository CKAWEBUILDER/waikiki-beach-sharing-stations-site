# Shared Project Memory

Read this file at the start of every Codex, Claude Code, Replit, or design-agent session for this repository.

## Project

Name: Waikiki Beach Sharing Stations

Public description: A 90-day community stewardship pilot to keep reusable beach gear out of Waikiki's shoreline debris stream.

Live site: https://ckawebuilder.github.io/waikiki-beach-sharing-stations-site/

Public repo: https://github.com/CKAWEBUILDER/waikiki-beach-sharing-stations-site

Publishing target: Replit, imported from GitHub.

## Current Objective

Create a polished public outreach website that makes the pilot feel serious, credible, local, and easy to share.

The site should:

- Inform visitors about the proposal.
- Invite honest feedback.
- Invite supporters to sign or support the 90-day pilot once a real form link exists.
- Show at least one realistic visual mockup so people can picture the station in real life.
- Treat community and volunteer coordination as part of the opportunity, not an afterthought.
- Help nonprofit, hotel, city, state, and community reviewers understand the idea quickly.
- Avoid making the project look like a power grab, commercial workaround, enforcement campaign, or political attack.

## Core Framing

Use:

- Community stewardship.
- Prevention before cleanup.
- Borrow it. Use it. Rinse it. Return it.
- Align with existing marine-debris efforts rather than duplicate them.
- Small, removable, measurable, noncommercial pilot.
- 90-day review before expansion.
- No enforcement requested.
- No agency endorsement claimed unless written.

Avoid:

- Private legal, permit, or dispute history.
- Private strategy.
- Political names, theories, or accusations.
- Unsupported accusations.
- "Taking back the beach."
- "Fixing Waikiki."
- Anything that sounds like commercial beach rental, instruction, tours, or control over public space.

## Audience

Primary:

- Trusted local reviewers such as Nue.
- Nonprofit marine-debris and beach-cleanup contacts.
- Hotel, surf shop, and small local partner prospects.
- City/state staff or council-facing reviewers.

Secondary:

- Residents, visitors, and supporters who may sign a support form.

## Design Direction

The site should feel:

- Serious but not bureaucratic.
- Local and civic, not corporate.
- Clean, calm, and generous.
- More like a polished public proposal than a startup landing page.
- Shareable by link without needing printed packets.

Do not make it:

- Overly slick.
- Adversarial.
- Tourist-marketing fluffy.
- Cute in a way that weakens credibility.
- Dense like a government PDF.

## Current Site Shape

Files:

- `index.html`: public site content.
- `styles.css`: visual design.
- `config.js`: support-form URL configuration.
- `assets/sharing-station-mockup.png`: AI-generated real-life style station mockup.
- `assets/pilot-visual-overview.png`: main diagram image.
- `assets/pilot-visual-overview.svg`: editable/source diagram.
- `.replit`: Replit static site config.
- `COMMUNITY_OUTREACH_ROADMAP.md`: supporter/community growth plan.

Current support CTA:

- The button uses an email fallback until a real support/petition form exists.
- When a form exists, put the URL in `config.js` as `petitionUrl`.

Recommended support form fields:

- Name.
- ZIP code or neighborhood.
- Optional comment.
- Email for verification.

Do not publish supporter email addresses.

## Agent Roles

Codex role:

- Repository structure.
- Git hygiene.
- Implementation.
- Static site functionality.
- Deployment readiness.
- Guardrails and documentation.

Claude / design-layer role:

- Visual polish.
- Messaging sharpness.
- Narrative flow.
- Emotional tone.
- Design alternatives.
- Identification of cracks, missed opportunities, and places where the project can feel more official without becoming misleading.

Replit role:

- Hosted preview and publishing environment.
- Final visual polish pass.
- Shareable public URL.
- Fast iteration surface for site refinements.

## File Ownership Rules

Before editing, identify your role and intended files.

Safe files for public-site work:

- `index.html`
- `styles.css`
- `config.js`
- `assets/*`
- `README.md`
- `MEMORY.md`
- `PROGRESS.md`
- `CLAUDE_PROJECT_BRIEF.md`
- `.replit`

Do not add private legal, permit, dispute, political, or strategy notes to the public site repo.

If a task needs private strategy, work in the private planning repo instead:

https://github.com/CKAWEBUILDER/waikiki-beach-gear-stewardship

## Collaboration Protocol

At the start of a session:

1. Read `MEMORY.md`.
2. Read `PROGRESS.md`.
3. Inspect `git status`.
4. State the actual objective and which files you intend to edit.
5. Ask Mitch clarifying questions if the audience, CTA, risk boundary, or publishing target is unclear.

During work:

- Keep changes scoped.
- Do not overwrite another agent's recent work without reading it.
- Prefer small commits with clear messages.
- Update `PROGRESS.md` when a meaningful change is made.

Before handing off:

- Run a local preview or equivalent validation.
- Check desktop and mobile layout when changing UI.
- Commit and push if requested.
- Add a short handoff note to `PROGRESS.md`.

## Questions Agents Should Ask Mitch

- Is this for trusted feedback, public outreach, agency review, or supporter collection?
- Should the page ask people to sign, review, introduce, donate gear, or volunteer?
- Are we allowed to publish this revision publicly?
- Is Discord needed now, or only after people ask how to help?
- Is the current language too official, not official enough, or exactly right?
- Could this wording trigger avoidable political, jurisdictional, or commercial-activity friction?
