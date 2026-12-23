# SharedMedia

SharedMedia combines video libraries from several computers into one private catalogue in Nuvio. Each file stays on the computer that shares it. If that computer goes offline, the file is unavailable unless another online host has a copy.

> **Before you host**  
> SharedMedia 5.0.3 includes a BitTorrent client. **Join and start AutoSave** enables torrent searches and downloads on a joining host. The host can upload pieces to other peers, and peers can see its public IP address. Tailscale protects access to the private library. It does not hide the host's BitTorrent traffic.

## Who participates in BitTorrent?

| What you do | What happens |
| --- | --- |
| Watch as a viewer | Nuvio streams a file over Tailscale. SharedMedia runs no torrent client on your viewing device. |
| Create a Network | AutoSave starts off. Leave **Enable AutoSave for my account** unchecked to share only your existing files. |
| Join a Network as a host | The join button enables AutoSave. You can switch it off afterward under **AutoSave → Turn off** in the local dashboard. Version 5.0.3 has no option to join with it already off. |

If your Tailscale account also has a host with AutoSave enabled, starting playback on your phone or TV can trigger a download on your selected storage host. That host participates in the swarm. Simply browsing the catalogue does not trigger AutoSave.

## What the Docker image runs

One Linux container runs the host software. You don't need separate AIOStreams or Stremio installations.

| Component | Job |
| --- | --- |
| Node.js | Runs the dashboard and a Stremio-compatible addon for Nuvio. The network creator also coordinates hosts and playback requests. |
| Jellyfin | Scans selected folders and indexes movies, series and episodes. |
| Tailscale | Connects viewers and hosts privately. A joining host also signs in a backup device for failover. |
| Python and libtorrent | Run on demand for AutoSave, search for a matching release and transfer it over BitTorrent. |
| FFprobe | Checks downloaded files for audio and subtitle tracks before they appear in the library. |

## What happens when AutoSave runs?

1. Nuvio reports a supported playback start with a movie or episode ID. SharedMedia checks for an existing copy or active download. It can miss copies on disconnected hosts.
2. If a copy is needed, the storage host sends the ID to Cinemeta, Kitsu or Jikan to look up the title. It sends the title and year or episode number to **Knaben**, a public torrent search service. The result can be a different release from the one you watched.
3. If a suitable match is found, libtorrent uses the [public BitTorrent DHT](https://www.bittorrent.org/beps/bep_0005.html) to find peers. The host can download and upload pieces, consuming both download and upload bandwidth. Other peers can see the IP address used for that connection.
4. When the download completes, the worker pauses the torrent, checks the file and removes the torrent from the session. It does not keep a long-running seed job. Verified files are available to authorised viewers over Tailscale until the cache evicts them.

Only download and share media you have permission to distribute.

## Watch in Nuvio

1. Accept the network owner's Tailscale invitation using your own account.
2. Connect to Tailscale and open the viewer link your network owner gave you, usually [http://sharedmedia/](http://sharedmedia/).
3. Select **Copy Nuvio addon link** and paste it into your Nuvio profile's addon settings.

Viewers don't need Docker or a dashboard password.

## Host a library

Install [Docker Engine on Linux](https://docs.docker.com/engine/install/) or [Docker Desktop on Windows or macOS](https://www.docker.com/products/docker-desktop/). The [SharedMedia image](https://hub.docker.com/r/maxmcpherson/sharedmedia) supports Linux containers on x86-64 and ARM64.

**Fresh installations only.** If you already host a library, keep your current volumes, mounts and settings. The command below does not install an automatic updater.

1. Create a folder called `SharedMedia` in your home folder. Put `Movies` and `Shows` inside it. Keep unrelated files outside this folder.
2. Run this command in PowerShell on Windows or Terminal on macOS or Linux.

   ```sh
   docker run -d --pull always --name sharedmedia-host --restart unless-stopped --init -p 127.0.0.1:8787:8787 -v "$HOME/SharedMedia:/library:ro" -v sm-config:/config -v sm-cache:/cache -v sm-links:/media maxmcpherson/sharedmedia:5.0.3
   ```

3. Open the [local dashboard](http://127.0.0.1:8787/) on the host and set a dashboard password.
4. Choose **Create a Network** to manage your own network, or **Join a Network** to contribute to an existing one. Follow the Tailscale sign-in prompts using your own account. For a new network, enable MagicDNS and keep the device name `sharedmedia` available.
5. Select your folders, preview the files and choose your sharing and cache limits. Review the AutoSave behaviour above before you finish.

Keep the creator online for the standard addon address. A shared failover address requires separate [Tailscale Services](https://tailscale.com/docs/features/tailscale-services) setup and approved backup hosts.

## Storage and reporting

- The command mounts your library read-only and publishes the dashboard only on the host's loopback address. No public port forwarding is required.
- Your sharing limit controls which existing files are included. AutoSave uses a separate, size-limited Docker cache. Older cached files can expire to make room.
- Hosts share CPU, memory and network readings with the administrator by default. You can turn this off in the dashboard. Sharing the live download title and progress is a separate setting, off by default. Media IDs are still exchanged for library and download coordination.
- Restrict access to trusted members in [Tailscale](https://tailscale.com/). Anyone with access to the library can see the files you share.
