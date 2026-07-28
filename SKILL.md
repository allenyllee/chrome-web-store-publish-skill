---
name: chrome-web-store-publish
description: Prepare, validate, package, document, upload, and submit Manifest V3 browser extensions to the Chrome Web Store. Use when Codex needs to assess store readiness, create listing assets and privacy disclosures, build a production ZIP, operate the Chrome Web Store Developer Dashboard in an existing signed-in browser session, configure or diagnose automated GitHub Actions publishing, recover safely from partial release runs, submit after explicit confirmation, or maintain repository artifacts for future releases.
---

# Chrome Web Store Publish

Prepare a reproducible Chrome Web Store release from source through submission.
Keep repository changes, dashboard mutations, and the irreversible submit action
separately auditable.

## Select the requested scope

Determine which phases the user authorized:

1. **Assess**: inspect readiness and report gaps without changing files or the
   dashboard.
2. **Prepare**: update source, package, policies, listing copy, and assets.
3. **Upload**: create or update a dashboard draft and save its sections.
4. **Submit**: send the saved draft for review.
5. **Maintain**: commit, tag, push, or prepare a later update.

Do not infer authorization for a later phase. In particular, preparing or
uploading a draft does not authorize submission.

## Establish repository and ownership state

Before changing anything:

- inspect `git status --short --branch`, remotes, current branch, recent tags,
  manifests, package scripts, license, privacy policy, and existing store assets;
- preserve unrelated or pre-existing working-tree changes;
- identify the production package command instead of inventing one;
- determine whether this is a new listing, an update owned by the signed-in
  publisher, or an independent fork.

An existing Web Store item cannot be taken over merely because its source is
open source. Updating it requires control of the publisher account or an
official ownership transfer. Publish an independent fork as a new item with a
new extension ID and non-confusing name.

When current Store policies, fields, dimensions, or deadlines matter, verify
them against the live dashboard and official Chrome documentation. Use primary
sources.

## Prepare the release source

Confirm that the production manifests and UI consistently contain:

- Manifest V3 configuration;
- the intended public name and semver version;
- production icons in every referenced size;
- only permissions required by user-facing behavior;
- a packaged service worker and no remotely hosted executable code;
- valid homepage, support, license, attribution, and fork disclosures.

Keep the public privacy policy consistent with actual data handling and
permissions. Publish it at a stable URL accessible without login before
validating the dashboard.

Recommended version-controlled release material:

- source manifests, icons, build configuration, tests, and capture scripts;
- `PRIVACY.md`;
- listing copy and reviewer instructions;
- final screenshots and promotional images;
- editable artwork or prompts needed to reproduce those images.

Keep generated directories and packages such as `node_modules/`, `build/`,
`release/`, ZIP, and XPI files ignored unless the repository explicitly tracks
release binaries.

## Build and validate

Discover and use repository-native commands. A strong release gate normally
includes:

1. dependency installation from the lockfile;
2. lint;
3. unit and integration tests;
4. real Chromium or Brave regression tests;
5. production build;
6. release-package validation.

Verify the final ZIP itself:

- `manifest.json` is at its root;
- name, version, MV3 service worker, and icons are correct;
- tests, source maps, development pages, secrets, and stale branding are absent;
- HTML and JavaScript contain no remote executable imports;
- the archive can be loaded or inspected independently of the source tree.

Treat deprecation or bundle-size warnings separately from failures and report
them accurately.

## Automate publishing safely

Read [references/github-actions-publishing.md](references/github-actions-publishing.md)
before creating, changing, triggering, or diagnosing a tag-driven Chrome Web
Store release.

Treat a tag push that automatically uploads and submits as the final
**Submit for review** action. Obtain explicit user confirmation immediately
before pushing that tag, even when the user previously authorized commits,
builds, draft uploads, or release preparation.

Before triggering an automated release, verify:

- the package, lockfile, production manifests, and tag use the same version;
- the tagged commit belongs to the intended release branch;
- local HEAD, the remote release branch, and the proposed tag resolve as
  intended;
- the exact ZIP to be uploaded passed package validation;
- required repository secrets and variables exist without revealing them.

Preserve the validated ZIP as a workflow artifact and upload that exact file.
After the workflow finishes, verify the Store API result itself, including the
item ID, uploaded version, upload state, submission state, and publication
mode. A green workflow alone is not sufficient evidence of submission.

Never move or reuse a release tag after its package may have reached the Store.
Only move an unpublished tag after inspecting the failed run and proving the
build, upload, and submission steps were skipped. If upload was attempted or
succeeded, follow the recovery matrix in the reference and prefer a new
version when Store state is uncertain.

## Prepare listing and review material

Read [references/dashboard-fields.md](references/dashboard-fields.md) before
creating or editing Store content.

Write listing text from observed functionality. Do not promise cloud sync,
cross-device behavior, analytics, or compatibility the extension does not
provide. Use screenshots of the actual extension, not conceptual mockups.

Create reviewer instructions that fit the dashboard limit and cover the
smallest reliable end-to-end flow. State credentials or external services
clearly; say none are required when that is true.

## Operate the Developer Dashboard

Prefer the user's existing signed-in browser session when the environment can
safely automate it. Do not ask for, read, store, or transmit account passwords.
If the available tools cannot attach to that session, explain the limitation
and give the user the smallest manual step needed.

For each dashboard section:

1. inspect the current DOM and visible labels;
2. fill or upload only the intended fields;
3. save the draft;
4. wait for server-side validation;
5. read validation messages rather than assuming the click succeeded.

Use resolved file paths for native upload dialogs. Treat file-input order and
localized/global asset slots as unstable; identify the target from surrounding
labels or DOM structure before uploading.

After contact-email verification or privacy-policy publication, reload the
dashboard, resave the affected section, and rerun its blocker check.

## Submission safety gate

Before submission, report:

- item name and extension ID;
- package version;
- visibility and regions;
- automatic versus deferred publication setting;
- remaining warnings or blockers;
- whether the submit button is enabled.

Stop and obtain explicit user confirmation immediately before the final
**Submit for review** action. A previous request to prepare, upload, or “finish”
does not satisfy this gate.

For automated publishing, the final confirmation must occur immediately before
the tag push or workflow dispatch that can submit the item.

After confirmation:

1. click the submit action;
2. inspect any final confirmation dialog and preserve the selected publication
   mode;
3. confirm the action;
4. verify a success message and a status such as pending review;
5. record the item ID, version, submission status, and relevant deadline.

Never report success from a button click alone.

## Finish repository maintenance

After dashboard work, inspect the repository again:

- separate substantive changes from line-ending-only noise;
- add `.gitattributes` when cross-platform newline churn is recurring;
- remove redundant generated formats only when a canonical source remains;
- run `git diff --check`;
- stage explicit intended paths;
- commit, tag, or push only when requested.

If a public policy file was created directly on the remote, fetch and
fast-forward before committing local release work so history does not diverge.

Report the resulting commit, branch, test results, dashboard status, and any
action still awaiting the user.
