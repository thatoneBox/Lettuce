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

The app is designed to use Appwrite for authentication, realtime messaging, profiles, presence, and file storage. Its browser configuration and application logic live inside `index.html`.

Before using Appwrite-backed features in your own deployment:

- Create an Appwrite project.
- Add the deployed site as a web platform.
- Configure authentication and the required database collections and attributes.
- Create a storage bucket for profile and message images.
- Add Appwrite collection, database, and bucket IDs to `index.html`.
- Configure collection permissions and storage permissions so users only receive the access they need.

> Only Appwrite's browser-safe project configuration belongs in `index.html`. Keep API keys, database credentials, and server secrets on the server or in Appwrite's secured environment settings.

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
