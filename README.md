<div align="center">

# 🥬 Lettuce

**A tiny, leafy little chat app.**

[![HTML](https://img.shields.io/badge/HTML-100%25-e34c26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-ready-222222?style=for-the-badge&logo=github&logoColor=white)](https://pages.github.com/)

</div>

Lettuce is a dark, Discord-inspired realtime chat room built as a single HTML file. It brings together channels, accounts, profiles, presence, image sharing, and live messages without a complicated build step.

## ✨ Features

- 💬 **Realtime messaging** across multiple channels
- 🧑‍🌾 **Accounts and profiles** with display names, bios, avatars, and roles
- 🟢 **Live presence** to see who is here now
- ✍️ **Typing indicators** and new-message jump controls
- 🖼️ **Image attachments** with a full-screen image viewer
- 🔒 **Role-based access** and optional locked channels
- 📱 **Responsive layouts** for desktop and mobile
- 🌙 **A polished dark theme** with reduced-motion support
- 📦 **One-file deployment** — no framework or build pipeline required

## 🚀 Run it locally

Because Lettuce is plain HTML, you can open `index.html` directly in a browser.

```bash
git clone https://github.com/thatoneBox/Lettuce.git
cd Lettuce
```

Then open `index.html`, or serve the directory with any local static server:

```bash
python3 -m http.server 8080
```

Visit <http://localhost:8080>.

## 🌐 Deploy

Lettuce can be hosted anywhere that serves static files.

### GitHub Pages

1. Open **Settings → Pages** in the GitHub repository.
2. Choose **Deploy from a branch**.
3. Select the `main` branch and `/ (root)` folder.
4. Save and wait for Pages to publish the site.

## 🛠️ Configuration

The app uses Supabase for authentication, realtime messaging, profiles, presence, and file storage. Its client configuration and application logic live inside `index.html`.

Before using Supabase-backed features in your own deployment:

- Create a Supabase project.
- Configure authentication and the required database tables.
- Create the storage bucket for profile and message images.
- Update the Supabase URL and public API key in `index.html`.
- Keep only publishable keys in browser-side configuration.

> Supabase **service-role keys, database passwords, and other secrets must never be placed in `index.html`**.

## 📁 Project structure

```text
Lettuce/
├── index.html   # App markup, styles, and client-side logic
└── README.md    # Project documentation
```

## 🤝 Contributing

Small improvements are welcome.

1. Fork the repository.
2. Create a focused feature branch.
3. Test the app in both desktop and mobile layouts.
4. Open a pull request describing the change.

## 📄 License

No license has been specified yet. Until a license is added, use of this project is subject to standard copyright protections.

<div align="center">

**Stay fresh. Keep chatting.** 🥬

</div>
