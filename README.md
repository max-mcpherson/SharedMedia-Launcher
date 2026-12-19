# SharedMedia for Windows

**[Download the Windows launcher (ZIP)](https://github.com/max-mcpherson/SharedMedia-Launcher/releases/latest/download/SharedMedia-Launcher.zip)**

1. Install and open [Docker Desktop](https://www.docker.com/products/docker-desktop/).
2. Extract the ZIP and double-click **Start.cmd**.
3. Choose one media folder or separate **Movies** and **Shows** folders. Docker can read everything inside them.
4. In the [dashboard](http://127.0.0.1:8787/), sign in to Tailscale. Choose your folders and GB limit, then select **Preview files** and **Start sharing**.
5. In [Tailscale](https://login.tailscale.com/admin/machines), share only the SharedMedia device with your coordinator. Limit access to TCP 8096. Send them your Tailscale IP and **Friend** password privately.

**Change folders later** — Allow the Windows picker when prompted. Use **Change Windows folders** on the dashboard or run **Change-folder.cmd**. Your files stay in place. Preview and start sharing again.

**Upgrading** — Extract the new ZIP into your existing launcher folder. Keep **choice.txt** and run **Start.cmd**.

Keep Docker running to share. Run **Start.cmd** again to update. No Docker Hub account needed.
