# Asset repository instructions

Store assets in a descriptive feature subfolder, grouped by purpose where useful. Use clear, lowercase file names with underscores, preserving the appropriate file extension. Do not rename existing assets solely to follow this convention.

Maintain an `asset-links.md` file in each feature folder. List each asset with a descriptive label and its direct GitHub raw URL. When adding, replacing, renaming, or removing an asset, update the list to reflect the current files and links.

Use a commit-specific URL in this form:

`https://raw.githubusercontent.com/Olololoy/app-assets-2/<full-commit-hash>/<repository-relative-file-path>`

The commit must contain the exact version of the asset. To add or update an asset, commit and push the asset first, then use that commit's full hash in the link list, commit the list, and push it. This avoids referring to a commit before its hash exists. A link to an unchanged asset can keep its existing commit hash. Encode URL-sensitive characters in paths, and check that each new or changed URL returns the intended file before sharing it. Repository access settings can affect availability.

Keep this file and `CLAUDE.md` identical whenever either is updated.
