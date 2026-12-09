# Atlassian Marketplace Release Action

Composite GitHub Actions that build Atlassian Data Center apps and attach the jar to a GitHub release.

- **Releasing an app?** Start with [Releasing a Data Center app](#releasing-a-data-center-app).
- **Changing the actions or a workflow?** See [Action reference](#action-reference).

## Releasing a Data Center app

End-to-end steps for the Data Center apps that use this action (Tableau for Confluence - Pro, Iframes for Confluence, Just Add+ Markdown, Notification Assistant for Jira). Each app's README lists its release branches, the product version each branch targets, its app key and its Marketplace product ID.

### 1. Get the fix onto every maintained release branch
Merge to `main` first, then cherry-pick to each release branch that is still maintained. Check which lines customers still use under **Manage app → Active installations** on the Marketplace.

### 2. Bump the version
Bump `<version>` in `pom.xml` on each branch you will release (for example `3.0.6` → `3.0.7`). `build-jar` sets the version from the tag anyway, but bumping it by hand keeps the branch in sync with the release.

### 3. Create the GitHub releases
One release per branch. Always pass `--target`, otherwise the new tag is created on the default branch:

```bash
gh release create 3.0.7 --target release/3.x --title 3.0.7 --generate-notes --notes-start-tag 3.0.6
```

The tag prefix picks the job in the app's `.github/workflows/release.yml`, which builds with the right JDK and attaches the jar to the release. `--notes-start-tag` is the previous release on the same line. The release notes list every PR merged into that branch since then, so they can differ between branches even when the fix is the same.

### 4. Download the jars
`gh release create` doesn't wait for the build. Check the jar is attached first (this prints the jar's file name once it's there):
```bash
gh release view 3.0.7 --json assets -q '.assets[].name'
```
If nothing is printed, the build is still running or has failed. Check it with `gh run list --workflow release.yml`. Then download:
```bash
gh release download 3.0.7 --pattern '*.jar' --dir ~/Downloads
```

### 5. Upload to the Marketplace (manual)
**Manage app → Versions → Create version**, once per jar:

- **Hosting:** Data Center only. Delete the *Server* row if it appears: Atlassian Server products reached end of support on 15 Feb 2024.
- **Compatibility:** copy it from the previous version *on the same line*. The form pre-fills it from the latest version, which is often a different line.
- **Build number:** must be higher than the previous version on the same line, because the Marketplace orders versions by build number, not version number. The easiest option is a number higher than any existing version.
- **Technical review work item key:** keep the pre-filled `DCHELP-…` key.
- **Release summary (80 chars) and notes (1000 chars):** the form copies them from the latest version, so always replace them.
- Leave *BETA* unticked and the license, support and agreement fields as they are, then **Make public**.

Atlassian reviews the version before it goes live.

### 6. Update the Cloud Migration Assistant ranges (after approval)
Only for apps with a cloud migration path. Wait until the new versions are approved and public. The commands below are for zsh, the default macOS shell.

Store an Atlassian API token from <https://id.atlassian.com/manage-profile/security/api-tokens> (input is hidden). If the API returns `401 "scope does not match"`, the token doesn't have the scopes this API needs: create a new one.

```bash
read -s "TOKEN?Atlassian API token: "; echo
```
```bash
AUTH=$(printf '%s:%s' "you@example.com" "$TOKEN" | base64 | tr -d '\n')
```

Set the product ID (listed in the app's README), then read the current ranges:
```bash
PRODUCT_ID=paste-the-product-id-here
```
```bash
curl -s "https://api.atlassian.com/marketplace/rest/3/cloud-migration-compatibility/products/$PRODUCT_ID" -H "Authorization: Basic $AUTH" | python3 -m json.tool
```

`replace` overwrites the whole list, so send **every** existing range and move each line's `end` to the new version. The ranges below are only an example; build yours from the GET output:
```bash
curl -s -X PATCH "https://api.atlassian.com/marketplace/rest/3/cloud-migration-compatibility/products/$PRODUCT_ID" \
  -H "Authorization: Basic $AUTH" \
  -H "Content-Type: application/json-patch+json" \
  --data '[{"op":"replace","path":"/cloudMigrationAssistantCompatibilityRanges","value":[
    {"start":"2.0.4","end":"2.0.8"},
    {"start":"3.0.4","end":"3.0.7"}
  ]}]' | python3 -m json.tool
```

Run the GET again to confirm, then clear the token:
```bash
unset TOKEN AUTH
```

## Action reference

### verify-release-tag
Verify that the release is tagged on a certain branch.
<p>This action will fail if the tag is not contained in the specified branch. It to make sure the release process is only triggered on a certain branch.
<p>The tag is retrieved from `github.event.release.tag_name`

#### Inputs
|Name|Required|Description|
|---|---|---|
| `branch` | Yes | The release branch to checkout |
| `githubToken` | Yes | The GitHub PTA to checkout the repo |

#### Outputs
|Name|Description|
|---|---|
| `release-version` | The release version from git tag |

### setup-node
Setup node environment if the `package.json` is available at the root of checked out repository.
<p>This action installs `npm` and `node` using engine information of `package.json`. If `package.json` is available but neither `node` nor `npm` is specified then it will fail.

#### Inputs
None

#### Outputs
|Name|Description|
|---|---|
| `is-node-project` | `true` if the current repository is node project, `false` otherwise |
| `node-version` | The installed `node` version |
| `npm-version` | The installed `npm` version |

### build-jar
Build server app into jar files using `atlas-mvn package` command and upload the result as assets to GitHub release.

#### Inputs
|Name|Required|Description|
|---|---|---|
| `release-version` | Yes | The new version to bump |
| `branch` | Yes | The release branch to build |
| `githubToken` | Yes | The GitHub PTA to upload the jar files as assets to GitHub release |

#### Outputs
|Name|Description|
|---|---|
| `addon-key` | The app addon-key extracted from `atlassian-plugin.xml` |
| `should-bump-version` | `true` if the `release-version`:<br /> <ul><li>is different from the one specified in `pom.xml`AND</li><li>is tagged at head of release branch</li></ul>`false` otherwise. |
| `file-path` | The relative path to the jar file |
| `file-name` | The jar file name in format `artifactId`.jar |

### marketplace
Release the app to Atlassian marketplace and bump the required version for server to cloud migration.
<p>This action makes a new release for an existing app. It will fail if the app does not exist.

#### Inputs
|Name|Required|Description|
|---|---|---|
| `addonKey` | Yes | The app addon-key |
| `filePath` | Yes | Path to the jar file |
| `fileName` | Yes | The name of the jar file |
| `version` | Yes | The new version to release |
| `marketplaceUser` | Yes | The Atlassian marketplace user |
| `marketplaceToken` | Yes | The Atlassian marketplace token |

#### Outputs
None

### release
Combines `verify-release-tag`, `setup-node` and `build-jar` to:
* verify the release tag
* set up the environment
* build the jar and upload it to the GitHub release
* commit the `pom.xml` version bump if needed

It does **not** call the `marketplace` action, so uploading to the Marketplace is a manual step. See [Releasing a Data Center app](#releasing-a-data-center-app).

#### Inputs
|Name|Required|Description|
|---|---|---|
| `addonKey` | Yes | The app addon-key |
| `branch` | Yes | The release branch to checkout |
| `githubUserName` | Yes | Github username to commit |
| `githubUserEmail` | Yes | Github user email to commit |
| `githubToken` | Yes | The GitHub PTA to checkout the repo |
| `marketplaceUser` | Yes | The Atlassian marketplace user |
| `marketplaceToken` | Yes | The Atlassian marketplace token |

#### Outputs
None
