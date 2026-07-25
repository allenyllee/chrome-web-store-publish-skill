# Chrome Web Store dashboard fields

Read this reference when preparing content or editing the Developer Dashboard.
Treat labels, limits, dimensions, and policy wording as changeable; confirm them
against the live dashboard and official Chrome documentation.

## Store listing

Prepare:

- product name;
- short summary;
- detailed description;
- category;
- homepage and support URLs;
- store icon;
- at least one screenshot of the real extension;
- optional promotional tiles;
- localized copy and localized screenshots where useful.

Commonly accepted assets include a 128×128 store icon, 1280×800 screenshots,
and a 440×280 small promotional tile. Verify the current requirements before
generating or uploading.

Keep editable source artwork separate from final upload files. Prefer one
canonical final format unless another format was actually needed.

The description should cover:

- the extension's single purpose;
- major workflows demonstrated by the screenshots;
- important destructive behavior such as tabs actually closing;
- storage, backup, or synchronization limitations;
- fork attribution and the lack of original-author endorsement when relevant.

## Privacy practices

Derive every declaration from the current code and manifest.

Prepare:

- a concise single-purpose statement;
- one justification for every requested permission;
- a remote-code declaration;
- the data categories handled, even when data stays local;
- Limited Use and data-use certifications;
- a public privacy-policy URL.

For a local tab-group manager, web history may need disclosure because tab URLs
and titles identify visited pages even when nothing is transmitted. Do not
equate “stored locally” with “not handled.”

Permission justifications should connect the API directly to a visible feature.
Examples:

- `tabs`: read and manage tab URLs, titles, order, pinned state, and lifecycle;
- `storage`: persist groups, preferences, and local backup metadata;
- `sessions`: preserve or restore group-to-window association;
- `downloads`: write exports, backups, or user-requested diagnostic logs;
- `notifications`: report completed operations and actionable errors;
- `contextMenus`: expose tab, group, and backup actions;
- `unlimitedStorage`: support large local collections or backup histories;
- `alarms`: schedule backups and MV3 reliability maintenance.

Do not reuse these examples blindly. Remove permissions the implementation does
not need and document any additional permission.

## Distribution

Verify:

- free/paid and in-app purchase declarations;
- public, unlisted, or private visibility;
- countries and regions;
- trader or non-trader information when required;
- automatic publication after approval versus deferred publication.

Publication mode is a user choice. Do not silently change it in a final
confirmation dialog.

## Reviewer instructions

Use the shortest deterministic sequence that proves the core purpose. Include,
as applicable:

1. open ordinary web pages;
2. create a named group;
3. add and pin a tab;
4. create a second group and switch between groups;
5. search or move tabs in the full manager;
6. trigger a manual backup and verify a JSON download;
7. restart the browser and confirm restoration.

State whether login, payment, credentials, test data, hardware, or an external
service is required. Mention that all data remains local only when verified.

## Submission blockers

Check at least:

- developer contact email exists and is verified;
- privacy policy is public and reachable without authentication;
- every dashboard tab has been saved after its latest edit;
- required assets and localized slots contain accepted files;
- privacy questions and certifications are complete;
- reviewer instructions fit the character limit;
- distribution fields are complete;
- package version is valid and greater than the prior uploaded version.

When a blocker modal has a heading but no listed problems, inspect the actual
submit button state and page status after closing it. Server-side validation can
lag; reload, resave the relevant section, and check again.

## Submission record

After successful submission, retain:

- publisher/project identifier if useful;
- extension item ID;
- submitted version;
- submission timestamp and timezone;
- review status;
- publication mode;
- dashboard URL;
- any expiry or publication deadline shown by the dashboard.

Do not place account secrets, cookies, browser-profile data, or authentication
tokens in the repository.
