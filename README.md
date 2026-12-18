<div align="center">

<img src="assets/logo.png" width="120" alt="Kcord logo"/>

# Kcord

**Text, voice and video chat for friend groups.**
Web app · Windows desktop app · Serverless backend

<p>
  <a href="https://kcord.vercel.app"><img src="https://img.shields.io/badge/Try%20it%20live-kcord.vercel.app-5865F2?style=for-the-badge&logo=vercel&logoColor=white" alt="Try it live"/></a>
</p>

<p>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase"/>
  <img src="https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white" alt="WebRTC"/>
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust"/>
  <img src="https://img.shields.io/badge/Tauri%202-24C8DB?style=flat-square&logo=tauri&logoColor=white" alt="Tauri"/>
  <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel"/>
  <img src="https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white" alt="Stripe"/>
</p>

</div>

---

> [!NOTE]
> This repository is a **project showcase**. Kcord's source code is private.
> The app UI is in Turkish.

## 📸 Screenshots

<div align="center">
<img src="assets/login.png" width="85%" alt="Kcord sign-in screen"/>
</div>

## ✨ Features

### 💬 Chat
- Servers with text and voice channels, categories and custom roles
- Invite links with expiry and usage limits, custom server emojis
- Reactions, replies, edits, threads, @mentions
- Images, files, voice messages, polls, GIFs, message search

### 🎧 Voice & video (WebRTC)
- Noise suppression and push-to-talk
- **Camera and screen sharing at the same time** (picture-in-picture camera)
- Choose whether app audio is included in your stream
- Soundboard, watch together and listen together

### 🎨 Profiles
- Pronouns, 13 banner styles, card frame colors, 120-character bio
- **Kcord Plus:** 400-character bio, animated avatars, custom/gradient banners, avatar frames, name effects, particle themes

### 🖥️ Desktop app (Rust · Tauri 2)
- Rewritten from Electron to Rust: a **few MB installer** instead of ~100 MB, much lower memory use
- Minimizes to the system tray, unread badge and taskbar flash
- Google sign-in through the system browser with a `kcord://` deep link
- Detects the game you're playing ("Playing Valorant")
- Offline screen that reconnects automatically

### 📱 Responsive
- Drawer layout on phones and tablets, three-column layout on desktop

## 🏗️ Architecture

```
┌──────────────────────┐      ┌─────────────────────────┐
│  Web app (SPA)       │      │  Desktop app            │
│  HTML · CSS · JS     │◄────►│  Rust · Tauri 2         │
│  Service worker/PWA  │      │  WebView2 + bridge      │
└─────────┬────────────┘      └─────────────────────────┘
          │
          ├──► Firebase Auth + Firestore (realtime data, security rules)
          ├──► WebRTC mesh (voice, video, screen share)
          └──► Vercel Functions
                 ├─ Kcord Plus checkout & webhooks (Stripe)
                 ├─ Coin economy
                 └─ Music search & GIFs
```

## 🔒 Security highlights
- Firestore security rules are the main line of defense: users can only write allowed fields, Plus-only fields are enforced server-side
- Hash-based **Content Security Policy**, HSTS, `frame-ancestors 'none'`, `nosniff`, `Permissions-Policy`
- Every API endpoint requires a verified Firebase ID token; Stripe webhook signatures are verified
- Desktop app: exact origin checks, IPC only from the main window, sign-in window restricted to Google domains

## 🗺️ Roadmap
- SFU for larger voice calls (mesh struggles beyond 5–6 people)
- Server-side rate limiting and App Check
- More screenshots and an English UI

---

<div align="center">

Made by [Klydo](https://github.com/Nova6301)

</div>
