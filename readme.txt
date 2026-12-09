=== TTRP Image Alt Text Autofill ===
Contributors: tetterismixalis
Tags: alt text, accessibility, images, seo, ai
Requires at least: 6.2
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Writes missing image alt text: from file names and titles, or with AI through the provider set up in WordPress.

== Description ==

Alt text describes an image for people who use screen readers and helps search engines understand it. TTRP Image Alt Text Autofill fills in the alt text your images are missing.

* **AI descriptions (WordPress 7.0+)** through the AI Client built into WordPress. Choose a provider and enter its key in Settings → Connectors; this plugin never handles keys. Alt texts are written in the site language, short, with the post or product title as optional context.
* **Template, no external service:** `{filename}` turns `red-leather_sofa-2-1024x768.jpg` into "Red leather sofa" and ignores camera names such as `IMG_1234`. Also `{title}`, `{caption}`, `{parent}` and `{site}`.
* **On upload:** new images get their alt text immediately.
* **On the site:** images shown without alt text get a template one in the output (nothing saved).
* **Bulk tool** with preview for existing images; alt texts written by people are only replaced if you ask, and the previous text is kept.
* **Media Library** column, Generate buttons, bulk action and a button in the media modal.
* **WP-CLI:** `wp alt-autofill generate`, `wp alt-autofill stats`.

= External services =

Only when you choose the AI option: each image being described (JPEG, PNG, GIF or WebP, normally the "large" size) is sent with the site name and, if enabled, the title of its post or product, to the AI provider you configured in WordPress under Settings → Connectors (for example Anthropic, Google or OpenAI). That provider's terms and privacy policy apply:

* Anthropic: [terms](https://www.anthropic.com/legal/commercial-terms), [privacy policy](https://www.anthropic.com/legal/privacy)
* Google (Gemini API): [terms](https://ai.google.dev/gemini-api/terms), [privacy policy](https://policies.google.com/privacy)
* OpenAI: [terms](https://openai.com/policies/business-terms/), [privacy policy](https://openai.com/policies/privacy-policy/)

This plugin does not contact any service itself; the request goes through WordPress's AI Client and the provider plugin you installed. Without the AI option, no data leaves your site.

== Installation ==

1. In WordPress go to Plugins → Add New, search for "TTRP Image Alt Text Autofill" and click Install Now, then Activate. (Or upload the plugin folder to `/wp-content/plugins/` and activate it.)
2. Go to Media → Alt Text → Settings. Choose the template or AI, and when alt text should be written (on upload, on the site).
3. For AI (WordPress 7.0+): choose a provider (Anthropic, Google or OpenAI) and enter its key in Settings → Connectors.
4. To fill images you already have, open Media → Alt Text → Bulk, preview and run.

== Screenshots ==

1. Media → Alt Text → Bulk: fill missing alt text for the whole Media Library, with a preview before saving.
2. Settings: choose the template or AI, the scope, and which roles may use AI.
3. Media Library list view with the Alt text column and its source (template or AI).
4. "Generate alt text" button in the media modal.

== Frequently Asked Questions ==

= Do I need an API key? =

Only for AI descriptions. Install a provider plugin (for example "AI Provider for OpenAI") and enter the key in Settings → Connectors. The template works without anything.

= Does AI cost money? =

This plugin is free and adds no charge. The AI provider you set up bills your own API key for each image described, at its own prices. Set a spending limit in your provider account, and choose under Settings → "Who can use AI" which user roles may trigger AI requests (administrators and editors by default).

= Will it overwrite alt texts I wrote? =

No, unless you pick "All images" in the bulk tool. Editing an alt text by hand marks it as yours.

= What about decorative images with alt=""? =

By default an empty alt is treated as missing. Untick "Treat an empty alt as missing" to keep them.

== Changelog ==

= 1.0.1 =
* Tested with WordPress 7.2.
* AI alt text on upload now waits until the browser has made the image sizes (client-side media processing in Chrome and Edge), so the AI gets the "large" size instead of the full original.

= 1.0.0 =
* First release.
