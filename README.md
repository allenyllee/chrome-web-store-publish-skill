# Chrome Web Store Publish Skill

A reusable Codex skill for preparing, validating, packaging, documenting,
uploading, and submitting Manifest V3 browser extensions to the Chrome Web
Store.

It turns a release into an auditable workflow instead of treating the Store
dashboard as a one-off manual checklist.

## What it covers

- assess an extension repository for Chrome Web Store readiness;
- verify Manifest V3 identity, permissions, service workers, and packaged code;
- prepare production icons, screenshots, promotional images, and listing copy;
- write privacy disclosures, permission justifications, and reviewer notes;
- build and inspect the final production ZIP;
- work with the Chrome Web Store Developer Dashboard;
- diagnose email, privacy-policy, asset, and submission blockers;
- create and diagnose tag-driven GitHub Actions publishing workflows;
- preserve validated release artifacts and recover safely from partial runs;
- verify submission success and record the resulting item status;
- clean up and version the release materials needed for future updates.

The detailed dashboard-field reference includes common listing assets,
permission-justification examples, reviewer workflows, and submission checks.

## Safety boundaries

The skill separates assessment, preparation, upload, and submission into
different authorization phases.

In particular, it requires fresh, explicit user confirmation immediately before
the final **Submit for review** action. Preparing or uploading a draft does not
authorize submission.

It also avoids requesting account passwords and does not assume that an
open-source fork can take control of the original extension's Store listing.

## Installation

Clone the repository into your personal Codex skills directory:

```sh
git clone \
  https://github.com/allenyllee/chrome-web-store-publish-skill.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/chrome-web-store-publish"
```

Start a new Codex session or reload the skills catalog after installation.

## Usage

Invoke it explicitly with `$chrome-web-store-publish`:

```text
$chrome-web-store-publish assess whether this extension is ready for the
Chrome Web Store.
```

```text
$chrome-web-store-publish prepare the production package, listing assets,
privacy disclosures, and reviewer instructions, but do not submit it.
```

```text
$chrome-web-store-publish upload this validated release using my existing
signed-in browser session and stop before final submission.
```

```text
$chrome-web-store-publish check the current submission blockers and status.
```

## Repository structure

```text
.
├── README.md
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── dashboard-fields.md
    └── github-actions-publishing.md
```

- `SKILL.md` contains the core release and safety workflow.
- `agents/openai.yaml` provides Codex UI metadata.
- `references/dashboard-fields.md` contains dashboard-specific preparation and
  validation guidance.
- `references/github-actions-publishing.md` covers automated release gates,
  browser-test reliability, tag safety, artifact traceability, and failure
  recovery.

Chrome Web Store requirements can change. The skill instructs Codex to verify
current policy wording, field requirements, dimensions, and deadlines against
the live dashboard and official Chrome documentation.
