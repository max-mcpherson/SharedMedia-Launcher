# SharedMedia

### Your media. Your storage. One shared network.

SharedMedia is a self-hosted, decentralised media sharing network built for Nuvio, powered by Docker and Tailscale.

Turn multiple computers into a collaborative streaming network where each host contributes their own storage and bandwidth, creating one unified media library accessible from anywhere.

---

## 🚀 Features

- 🌐 **Decentralised Hosting** — Multiple hosts contribute to one shared library.
- 📥 **Automatic Downloads** — Automatically save supported content you watch through Nuvio.
- 💾 **Smart Caching** — Choose how much storage you contribute.
- 🎬 **Adaptive Streaming** — Automatically adjust playback quality based on your device and connection.
- ⚡ **Intelligent Source Selection** — Prioritise the best available host when multiple copies exist.
- 🔄 **Host Redundancy** — Keep available media accessible when other hosts go offline.
- 🔒 **Private Networking** — Secure connectivity through Tailscale.
- 📊 **Live Dashboard** — Monitor playback, downloads, bandwidth and system performance.
- 🔧 **Automatic Updates** — Install stable releases when idle.
- 💻 **Cross-Platform Hosting** — Windows and macOS through Docker.

---

## 🛠️ How It Works

### 👀 Become a Viewer

1. Join the private Tailscale network.
2. Open [SharedMedia](http://sharedmedia/).
3. Copy the SharedMedia Network addon link.
4. Install it in Nuvio.
5. Start watching!

### 🖥️ Become a Host

1. Install Docker Desktop.
2. Install and connect to Tailscale.
3. Download and run the SharedMedia Docker image.
4. Complete the setup wizard.
5. Choose your media folders and storage allocation.
6. Start contributing to the network!

---

## 📦 Requirements

| Requirement | Viewer | Host |
|-------------|:------:|:----:|
| Nuvio | ✅ | ✅ |
| Tailscale | ✅ | ✅ |
| Docker Desktop | ❌ | ✅ |
| Available Storage | ❌ | ✅ |

---

## 🔗 Useful Links

- [SharedMedia Dashboard](http://sharedmedia/)
- [Docker Hub](https://hub.docker.com/r/maxmcpherson/sharedmedia)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Tailscale](https://tailscale.com/)

---

## 🔐 Privacy & Security

SharedMedia operates over a private Tailscale network.

- No public-facing media servers required.
- No public port forwarding required.
- Hosts retain control over their own storage.
- Media remains stored on contributing devices.

Only download and share content you have permission to distribute.

---

## ❤️ The Vision

SharedMedia is designed to make collaborative media hosting simple, accessible and efficient.

Whether you contribute 50GB or 50TB, every host helps build a larger, faster and more resilient media network.

**Watch anywhere. Host together. Stay in control.**
