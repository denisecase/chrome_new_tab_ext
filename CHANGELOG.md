# Changelog

<!-- markdownlint-disable MD024 -->

All notable changes to this project will be documented in this file.

The format is based on **[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)**
and this project adheres to **[Semantic Versioning](https://semver.org/spec/v2.0.0.html)**.

---

## [Unreleased]

---

## [0.5.0] - 2026-12-25

### Added

- Add CITATION.cff for software attribution.
- Document the update process.

### Changed

- Update the extension manifest to Manifest V3.
- Simplify extension configuration.
- Use HTTPS for the project homepage.

### Security

- Remove the unused tabs permission.
- Restrict host permissions to required origins.
- Remove unnecessary extension capabilities.
- Address Chrome Web Store excessive permissions violation
  (Purple Potassium).

---

## Notes on versioning and releases

- We use **SemVer**:
  - **MAJOR** - breaking changes
  - **MINOR** - backward-compatible additions
  - **PATCH** - fixes, documentation, tooling
- Release versions are identified by git tags.
- Tag `vX.Y.Z` to release.
- Keep release metadata and extension versions synchronized.
- During `0.x` development, breaking changes
  may occur in a **MINOR** release.
- Chrome Web Store updates require an increased manifest version number.

## Update Procedure (Required)

Follow these steps each semester, or whenever links change.

### Task 1. Update the Page

1.1. tab.html: add or update links
1.2. CHANGELOG.md: add changes under Unreleased

For a new version, also update the version in manifest.json,
package.json, and CITATION.cff (with date-released).

### Task 2. Check the Page

Open a new tab and verify the new links.

If manifest.json changed, open chrome://extensions/
and reload the extension first.

If CITATION.cff changed, validate it:

```shell
uvx cffconvert --validate
```

### Task 3. Git Add-Commit-Push

```shell
git add -A
git commit -m "Update links"
git push -u origin master
```

### Task 4. Update Other Machines

In the repository folder on each machine:

```shell
git pull
```

If manifest.json changed, open chrome://extensions/
and reload the extension.

For a new machine, clone the repository, open chrome://extensions/,
enable Developer mode, select Load unpacked,
and select the directory containing manifest.json.

## Only As Needed (use GitHub noreply address)

Visit: <https://github.com/settings/emails>

Under Keep my email addresses private,
GitHub provides an address that looks like:
<12345678+youraccount@users.noreply.github.com>

Copy your actual address.
Configure your repository.
In a PowerShell terminal,
run the following, substituting your actual noreply address:

```shell
git config --local user.email "13016516+denisecase@users.noreply.github.com"
git config --local user.name "Denise Case"
```

Using --local changes only this repository,
leaving other repositories and
global Git configuration untouched.

Verify the configured identity:

```powershell
git config user.email
git config user.name
```

If GitHub rejected a push because the most recent local commit
contains a private email address, and that commit is the only
unpushed commit, correct the commit identity:

```powershell
git commit --amend --reset-author --no-edit
git log -1 --format=fuller
git push
```

The amend operation replaces the most recent commit,
preserving its message and file contents.

Do not disable GitHub email privacy protections.
Do not force push.
Do not use interactive rebase.

## Links

[Unreleased]: https://github.com/denisecase/chrome_new_tab_ext/compare/v0.1.0...HEAD
[0.5.0]: https://github.com/denisecase/chrome_new_tab_ext/releases/tag/v0.1.0

<!-- markdownlint-enable MD024 -->
