# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.0.1] - 2026-12-08

### Changed
- Tested with WordPress 7.2.

### Fixed
- With client-side media processing (WordPress 7.1+, and in 7.2 also the Media Library, in Chrome and Edge) the browser makes the image sizes after the upload request. AI alt text on upload now waits for the upload's final step, so the AI gets the "large" size instead of the full original, which was often over the 4 MB limit and fell back to the template. The template is still written during the upload.

## [1.0.0] - 2026-11-27

### Added
- Alt text from a template (`{filename}`, `{title}`, `{caption}`, `{parent}`, `{site}`); file names are cleaned of sizes, WordPress suffixes and camera names such as `IMG_1234`.
- AI descriptions through the WordPress 7.0 AI Client (provider and key in Settings → Connectors), in the site language, with the post / product title as context; falls back to the template.
- "Who can use AI": only the chosen roles (administrators and editors by default) send images to the AI; others get the template. A cost notice appears wherever AI is chosen, and bulk AI runs ask for confirmation with the number of images.
- Alt text written on upload, and added to images shown without one on the site.
- Bulk page with preview, scopes (missing / automatic / all) and progress; replaced alt texts are kept.
- Media Library column, Generate buttons, bulk action and a button in the media modal.
- WP-CLI commands `wp alt-autofill generate` and `wp alt-autofill stats`.
- Suggested privacy policy text.
