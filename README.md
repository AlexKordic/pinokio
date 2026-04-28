# Pinokio — support & marketing site

Static site for **Pinokio**, the trackpad-first iPhone browser. Hosted on GitHub Pages.

| File | Public URL | Used by |
| --- | --- | --- |
| `index.html` | https://pinokio.gepeto.tech/ | App Store **Marketing URL** · in-app *Settings → About → Pinokio on the web* |
| `support.html` | https://pinokio.gepeto.tech/support.html | App Store **Support URL** · in-app *Settings → About → Support & FAQ* |
| `privacy.html` | https://pinokio.gepeto.tech/privacy.html | App Store **Privacy Policy URL** · in-app *Settings → About → Privacy policy* |

Bug reports, feature requests, and questions go through **[GitHub Issues](https://github.com/AlexKordic/pinokio-support/issues)** — that's the primary support channel. For private inquiries, the developer support email registered with Apple in App Store Connect is the fallback (reachable via the App Store listing).

## Issue templates

`.github/ISSUE_TEMPLATE/bug.yml` and `feature.yml` define the issue forms. They prompt for iPhone model, iOS version, Pinokio version, and a screen recording — matching the bullet list at the bottom of `support.html`. `config.yml` disables blank issues and surfaces the privacy email as a fallback contact.
