<p align="center">
  <img src=".github/assets/banner.svg" alt="FusionWrite AI — AI content writing for WordPress" width="100%">
</p>

<h1 align="center">FusionWrite AI</h1>

<p align="center">
  <b>Turn a topic into a finished WordPress draft — title, structured text, featured image and in-post images — from one workspace.</b>
</p>

<p align="center">
  <a href="https://wordpress.org/plugins/fusionwrite-ai/"><img src="https://img.shields.io/wordpress/plugin/v/fusionwrite-ai?label=WordPress.org&logo=wordpress&color=2271B1" alt="Version on WordPress.org"></a>
  <img src="https://img.shields.io/badge/WordPress-6.0%2B-21759B?logo=wordpress&logoColor=white" alt="Requires WordPress 6.0 or newer">
  <img src="https://img.shields.io/badge/tested%20up%20to-7.2-21759B" alt="Tested up to WordPress 7.2">
  <img src="https://img.shields.io/badge/PHP-7.4%2B-777BB4?logo=php&logoColor=white" alt="Requires PHP 7.4 or newer">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--2.0--or--later-green" alt="GPL-2.0-or-later"></a>
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#supported-ai-services">AI services</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#support">Support</a>
</p>

---

## Features

- **Topic to draft** — give FusionWrite a topic and get a complete post draft: title, headings, structured body text and a featured image.
- **Section-matched images** — images inside the post are generated for the section they sit in, not one generic picture.
- **Bulk writing** — paste a list of topics and watch each draft being written with live progress.
- **A full-page workspace** with its own menu: Overview, Write, Bulk, History, Providers, Images, Preferences and Guide.
- **History** of every post the plugin has written, plus a guided tour for first-time users.
- **Bring your own key** — API keys are masked in the workspace and stored in your site's own database.

## Supported AI services

| Purpose | Services |
| --- | --- |
| Text | OpenRouter, Google Gemini, Groq, OpenAI, and a **Custom API** for any OpenAI-compatible endpoint (for example Mistral, Cerebras or a local Ollama server) |
| Images | Pollinations (free, no key), OpenRouter, OpenAI (GPT Image models), Stability AI |

## Requirements

- WordPress 6.0 or newer (tested up to 7.2)
- PHP 7.4 or newer
- An API key for at least one text provider (Pollinations images need no key)

## Installation

**From WordPress.org (recommended)**

1. In your dashboard go to **Plugins → Add New** and search for **FusionWrite AI**.
2. Click **Install Now**, then **Activate**.
3. Open **FusionWrite AI** in the admin menu.

Or download it from the [plugin page](https://wordpress.org/plugins/fusionwrite-ai/) and upload the ZIP under **Plugins → Add New → Upload Plugin**.

## Quick start

1. Open **Providers**, choose a text provider and paste your API key.
2. Open **Images** and pick an image service (Pollinations works without a key).
3. Go to **Write**, enter a topic and generate. The result is saved as a **draft** for you to review.
4. For many posts at once, use **Bulk** and paste one topic per line.

> Always review AI-written content before you publish it. FusionWrite creates drafts on purpose — nothing goes live without you.

## About this repository

This repository holds the project's documentation, issue templates and contribution guidelines. The plugin itself is distributed through [WordPress.org](https://wordpress.org/plugins/fusionwrite-ai/), where every release is reviewed by the WordPress plugin team.

## Support

- Report bugs with the [issue template](https://github.com/Mostafijemon24/fusionwrite-ai/issues/new/choose).
- Ask questions on the [WordPress.org support forum](https://wordpress.org/support/plugin/fusionwrite-ai/).
- Read the [contributing guide](CONTRIBUTING.md) and [code of conduct](CODE_OF_CONDUCT.md).

## License

FusionWrite AI is free software, released under the [GNU General Public License v2.0 or later](LICENSE).

---

<div align="center">

### Author

**Md Mostafijur Rahman (Mostafij Emon)**<br>
Lead Website Designer &amp; full-stack developer · Dhaka, Bangladesh

[![Portfolio](https://img.shields.io/badge/Portfolio-mostafijemon.com-0D152C?style=flat-square)](https://mostafijemon.com)
[![GitHub](https://img.shields.io/badge/GitHub-Mostafijemon24-181717?style=flat-square&logo=github)](https://github.com/Mostafijemon24)
[![Email](https://img.shields.io/badge/Email-hello%40mostafijemon.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hello@mostafijemon.com)

If this project is useful to you, please give it a ⭐. It helps other people find it.

</div>
