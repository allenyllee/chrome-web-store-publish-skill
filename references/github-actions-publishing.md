# GitHub Actions Publishing

Use this reference for tag-driven Chrome Web Store uploads and submissions.

## Release contract

Define the automation contract before writing the workflow:

- identify the release branch and accepted tag pattern;
- identify the production package command and ZIP path;
- decide whether the workflow only uploads a draft or also submits it;
- preserve the existing visibility, regions, and publication mode unless the
  user explicitly requests a change;
- use a protected GitHub environment for production publishing when practical.

A tag-triggered workflow that submits for review is an external publishing
action. Obtain explicit confirmation immediately before pushing the tag.

## Credentials and configuration

Prefer a service account supported by the Chrome Web Store API. Store its JSON
credential as a GitHub Actions secret and keep non-secret identifiers as
repository or environment variables.

Typical configuration includes:

- Chrome Web Store item ID;
- publisher or developer account ID when required by the selected API;
- service-account JSON secret;
- production package path;
- publication mode.

Check that required secrets and variables exist, but never print their values.
Ensure workflow logs and test fixtures cannot serialize credentials.

## Release invariants

Fail before building or uploading unless all of these are true:

1. The tag follows the repository's release pattern.
2. The tag version equals the production manifest version.
3. Package metadata, lockfile metadata, and every shipped manifest agree.
4. The tagged commit is reachable from the intended release branch.
5. The working release source contains no uncommitted generated package.
6. The Store item ID matches the intended listing.

Pin the Node and npm versions needed by the lockfile. Do not assume the runner's
default npm major version can reproduce a lockfile created by a newer npm.

## Workflow stages

Keep release gates as separate named steps so a failure proves which external
actions were skipped:

1. check out the tagged source;
2. verify tag, branch, version, and item identity;
3. install the pinned toolchain and dependencies from the lockfile;
4. install or locate Chromium or Brave;
5. validate generated assets;
6. run unit tests;
7. run integration tests;
8. run real-browser regression tests;
9. run lint;
10. build the production package;
11. inspect and validate the final ZIP;
12. upload that ZIP as a workflow artifact;
13. upload the same ZIP to the Chrome Web Store;
14. submit it when the confirmed workflow scope includes submission;
15. print a sanitized result summary.

Do not combine every regression suite into one opaque command. Separate steps
make timeouts, logs, and skipped upload evidence auditable.

## Browser-test reliability

Give every browser test stage a bounded timeout. Browser launchers should:

- use an isolated temporary profile;
- terminate the complete browser process group, not only the parent process;
- request graceful termination first and force termination after a short
  deadline;
- explicitly exit the test runner after awaited cleanup;
- capture useful browser stderr without leaving pipes or child processes open.

Headless environments may not maintain native window focus consistently.
Prefer stable IDs and explicit target windows in tests when the behavior under
test does not specifically concern focus. Do not silence a failing assertion
merely to make the release gate pass.

## Package traceability

Validate the final archive, then preserve and upload that exact byte-for-byte
file. Record an artifact name containing the release version. Package
validation should confirm at least:

- `manifest.json` is at the archive root;
- identity and version are expected;
- the MV3 service worker and referenced icons exist;
- tests, source maps, development pages, secrets, and remote executable code
  are absent.

## Monitoring and success criteria

Watch the workflow to a terminal state. If it fails, inspect the failed step and
its logs before retrying.

For a successful submission, retain a sanitized result containing:

```json
{
  "itemId": "extension-item-id",
  "uploadedVersion": "1.2.3",
  "uploadState": "SUCCEEDED",
  "submissionState": "PENDING_REVIEW",
  "publishType": "DEFAULT_PUBLISH"
}
```

Treat `PENDING_REVIEW` as successfully submitted, not already published.
Report the workflow URL and preserved package artifact alongside the Store
state.

Saved listing drafts, including icons, screenshots, and text, are normally part
of the item state submitted with the new package. Before triggering automation,
confirm that the saved dashboard draft is the intended listing revision.

## Failure recovery matrix

| Last reached state | Safe response |
| --- | --- |
| Failed before package build | Fix source or CI; the unpublished tag may be moved only after confirming all upload-related steps were skipped. |
| Package built, upload step skipped | Preserve logs and artifact; fix CI. Moving the tag is allowed only when no Store request occurred. |
| Upload attempted, outcome unknown | Do not move or reuse the tag. Inspect Store state and API logs first. |
| Upload succeeded, submission failed | Do not re-version automatically. Retry only the submission operation when the API supports it and the uploaded version is confirmed. |
| Submission is pending review | Stop retrying. Report pending review and wait for Store review. |
| Store rejects the uploaded version or changes are required | Apply the requested changes and publish a higher extension version. |

When evidence is incomplete, treat the upload as having occurred and do not
rewrite release history.
