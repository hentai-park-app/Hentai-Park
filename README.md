<p align="center"><img src="../../images/banner.svg" alt="HentaiPark · 18+" width="100%"></p>

<p align="center"><strong>An adult content client. Discover, read, watch and collect in one place.</strong></p>

<p align="center">Browse doujinshi, hentai anime, JAV, photo galleries, videos, novels and games, then pick up where you left off.</p>

> **18+** Adults only, where permitted by local law. Content comes from third-party sites; HentaiPark does not host it.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [HentaiPark-x64.7z](../../releases) | Run installer → launch HentaiPark |
| **Linux x64** | [HentaiPark-Linux-x64.run](../../releases) | `chmod +x` → run installer |

HentaiPark started as an app just for Android phones. **The Android phone app is still the only version I recommend for everyday use.** It’s the only one whose layout and interactions I’ve tested and fine-tuned on real devices. The Android tablet experience and every other client are still prototypes.

Data doesn’t sync automatically across clients.

<a id="screenshots"></a>

## Product demo

https://github.com/user-attachments/assets/d648927a-e4d6-48e8-b8c0-b77349ffd607

## Get started

1. In Discover, choose a category and browse sites, or search by work, tag, link or video code.
2. Open a work to read or watch. Add it to Favorites, or download it for offline use.
3. Resume from Home → Continue → All, and check new chapters in Favorites → Updates.

Configure sign-in under More → Sites and proxies under More → Network when needed.

<a id="features"></a>

## Features

| Feature | What you get |
| --- | --- |
| Discover and search | Filter by 2D, 3D and media type; search across sites, or jump to a work using a link or code. |
| Read and watch | Gossip articles and video; scrolling, paged and two-page comics; video episodes, speed and resume; novel bookmarks, notes and read-aloud. |
| Favorites and updates | Organize favorites, keep your progress, check new chapters and follow creators, channels or keywords. |
| Online games | Play browser games without installing packages, with fullscreen and optional virtual controls. |
| Offline and export | Download comics, videos, audio, novels, posts, article attachments and game resources; import and export CBZ, and export completed gallery chapters as PDF. |
| Rankings and image search | Browse doujinshi, anime and JAV rankings, or use an image to find candidate works. |
| Work information | Browse, search and filter work information, open original-site ranking details, and choose detail and search sites. |
| Site comments and live chat | Read comments, replies and images from supported sites, and show live chat in supported streams. |
| Translation and filters | Translate titles, chapter names, descriptions, tags, comments, text, text subtitles and live chat; current-language dictionaries take priority. Hide content by tag. |
| Privacy and backup | App lock, incognito browsing, blurred covers and screenshot blocking on supported platforms; back up favorites, progress, subscriptions and settings. |

## Supported sites and services

**Third-party plugins** are published and maintained independently by their authors. Repository recommendations in this README are for reference only. Before installing a plugin or an update, decide for yourself whether it is safe to use.

<a id="faq"></a>

## Limitations and FAQ

Tavern sends messages, chat history, character definitions, your persona and matching lorebook entries to your chosen AI service. Charges may apply. Incognito chats are not saved automatically, but generating a reply still sends this context.

Online suggestions are off by default. Enabling them may send text to sites before you submit a search. Incognito mode disables online suggestions and pauses automatic checks for subscriptions, library changes and updates.

Reading, playback, comments, subscriptions and downloads vary by site. Check what the app offers for each site. Site updates may require an app upgrade.

Image search sends images to the selected service; local image search history is unencrypted. Passwords and cookies are visible during manual sign-in, so take care when sharing your screen.

**A site will not open or content is unavailable?**

Check your connection, then sign in, confirm your age or complete site verification as prompted. Some regions may require a VPN or proxy; content and access are controlled by the original site.

**Can I send comments or live chat?**

Comments, replies and live chat are read-only. When a game resource site requires a reply to unlock a link, the reply is shown first and sent only after you confirm.

**How do I keep favorites and progress?**

Export or restore .parkbak under More → Backup. Restore merges data and excludes downloaded files. Site sign-in and confirmation state, including cookies, can be included optionally for use on another device. Expired or device-bound sessions may require verification again. Backups containing site accounts or cookies require encryption.

Manual backups use password encryption by default. You can choose an unencrypted file only if it excludes credentials. It may still contain characters and chats. Automatic backups use the local encryption key. Upgrading leaves older plaintext files unchanged, so keep them private.

Web backups include model connection settings and parameters by default. Exporting model API keys requires explicit selection and encryption. Native library backups exclude model keys.

Online game saves are excluded from .parkbak. The separate in-game import/export covers only localStorage. It excludes IndexedDB and creates unencrypted files.

**How do I report an issue?**

Use Issues and include the app version, site and steps to reproduce. Redact accounts, cookies, tokens, backups and full signed URLs.

## How this got started

It started when a friend complained about how much trouble it was to find things. I thought I’d build them a little toy, and I didn’t expect so many people to take an interest.

The Android app was mostly done in about two weeks. I planned to bring it to other platforms next, but Claude banned my account, Gemini kept asking me to verify my identity, and GPT could get dumber at any moment. That slowed updates down quite a bit. For now, I recommend starting with the Android app.

If you run into a problem, please open an issue.

---

AGPL-3.0 · License
