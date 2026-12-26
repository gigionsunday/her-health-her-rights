# Her Rights, Her Health

A bilingual, responsive educational website about women's health and patient dignity in Iraq.

## Run locally

Open `index.html` in a modern browser. This static MVP has no build step or runtime dependencies.

## Scope and safeguards

- The assistant is a local, curated demonstration, not a medical or legal service. It does not send or save questions.
- The demo uses no third-party scripts, remote fonts, API keys, or network-backed chat service.
- Medical content is educational and links to cited sources. It is not a diagnosis or substitute for professional care.
- Rights content separates broad ethical principles from Iraqi legal claims. No Iraqi law is asserted without a verified legal source.
- The Iraqi complaint channels and contact details shown on the site were confirmed for this project by an Iraqi clinician; hours and procedures may change, so users should check with the relevant agency.
- Rights guidance describes general patient-centred and ethical principles, not specific Iraqi legal advice. Iraqi legal claims should be reviewed by qualified local counsel before being added.

## Deployment

Deploy this static site with the Vercel CLI from the project root:

```sh
npx vercel
npx vercel --prod
```

The first command links the local directory to a Vercel project; the second publishes a production deployment. No build step or runtime dependencies are required. GitHub Actions is not used for deployment.

## Future assistant integration

If a model-backed assistant is added, send requests only to a same-origin server endpoint. Keep provider credentials in server-side environment secrets, never in browser code. Minimize request data, avoid retaining prompts by default, enforce request-size and rate limits, and constrain responses to reviewed source material. Keep the current no-diagnosis, no-prescribing, no-definitive-legal-advice boundaries and explain uncertainty; do not describe the service as confidential unless that has been independently established.

## Structure

- `index.html`: accessible application shell and SEO metadata
- `styles.css`: responsive editorial design system
- `app.js`: bilingual page content, navigation, library search, and local assistant demo
