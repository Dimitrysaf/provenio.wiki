# Torrents

Provenio can play a torrent while it downloads. It fetches the pieces of the file the player needs first, in order, so a video starts in seconds instead of after the whole file arrives. This page explains everything Provenio shows about a torrent, and every torrent setting.

> [!WARNING]
> Provenio doesn't provide any content; your addons do. Downloading copyrighted material may be illegal where you live, and everyone in a torrent's swarm can see your IP address. Use torrents only for content you're allowed to watch.

## Turning it on

Torrents play only once **P2P Streaming** is on in **Settings → P2P Streaming**. The first time, Provenio asks you to confirm.

## Torrent details

While a torrent plays or downloads, open **Torrent details** to see what it's doing. The **?** at the top opens this page.

### Speed

![The top of Torrent details: the help button, the health message, the download and upload speed, and the speed graph](images/torrent-speed.png)

1. **Help.** Opens this page.
2. **Health message.** Provenio watches the torrent and tells you what it's going on. See [Health messages](#health-messages).
3. **Download.** How fast the file is arriving right now.
4. **Upload.** How fast you're sending pieces to other watchers. If seeding is disabled, you can't upload pieces.
5. **Speed graph.** Speed history for upload and download of the past 2 minutes.

### Pieces

A torrent is cut into equal pieces, and each one is downloaded and checked on its own.

![The pieces map: the count, the time ready ahead, the playhead, the pieces needed now, the availability strip and the legend](images/torrent-pieces.png)

1. **Pieces downloaded**, shows only how many pieces have you downloaded and cached on your device.
2. **Ready ahead.** Shows how much time has been buffered forward.
3. **Playhead.** Where the player is in the file.
4. **Needed now.** Pieces the player is waiting for, in red. If they stay red, playback buffers.
5. **Availability strip.** The darker the strip under a piece, the more peers have it. A gap means no one connected has that piece. Also shows the length of a piece.
6. **Legend.** info legent that tells you what each piece is doing.

### Transfer and swarm

![The Transfer and Swarm sections](images/torrent-transfer-swarm.png)

1. **Progress.** How much of the file you're playing has arrived.
2. **Downloaded.** The download speed, and how much came in this session and in total.
3. **Uploaded.** The upload speed, and how much you sent this session and in total. It only shows while seeding is on.
4. **Time left.** How long the rest takes at the current speed. It shows ∞ while nothing arrives.
5. **Share ratio.** How much you uploaded divided by how much you downloaded. It only shows while seeding is on.
6. **Wasted.** Data that was thrown away: pieces that arrived twice, and pieces that failed their check because a peer sent broken data. Both are downloaded again.
7. **Connected.** The seeds and peers you're connected to right now.
8. **In the swarm.** How many seeds and leechers the trackers report for the whole torrent.
9. **Known to the engine.** Peers found so far, connected or not.
10. **Availability.** How many complete copies of the file the connected peers have between them. Below 1, part of the file isn't available from anyone.

> [!TIP]
> A **seed** has the whole file; a **peer** (or leecher) has only part of it. More seeds usually means a faster start.

### Torrent

![The Torrent section](images/torrent-info.png)

1. **File.** The file you're playing from the torrent, and its size.
2. **Size.** The whole torrent, all its files together.
3. **Files in torrent.** A torrent can hold several files, such as a video, subtitles and samples. Only the one you play is downloaded.
4. **Pieces.** How many pieces there are, and how big each one is.
5. **State.** What the engine is doing: fetching metadata, checking files, downloading, finished or seeding.
6. **Active for.** How long the torrent has been running.
7. **Next announce.** When the engine next asks the trackers for more peers.
8. **Current tracker.** The tracker the engine last talked to.
9. **Info hash.** The torrent's unique fingerprint. Two links with the same info hash are the same torrent.

### Peers

![Peer rows: the progress ring, client, address, flags, how it was found and its speeds](images/torrent-peers.png)

1. **Progress ring.** How much of the torrent this peer has. It turns pink when the peer has everything, which makes it a seed.
2. **Client.** The torrent app the peer uses.
3. **Address.** The peer's IP address.
4. **Flags.** What the connection is like:
   - **Seed:** it has the whole file.
   - **ms:** the round-trip time; lower is better.
   - **Encrypted:** the traffic between you is encrypted.
   - **µTP:** a torrent protocol that gives way to your other traffic.
   - **Connecting:** not connected yet.
   - **Choking us:** the peer isn't sending to you right now.
   - **Snubbed:** the peer stopped sending for a while.
   - **Web seed:** a web server that has the file.
   - **Incoming:** the peer connected to you.
5. **How it was found:**
   - **Tracker:** from a tracker.
   - **DHT:** from the network of torrent apps, without a tracker.
   - **PEX:** another peer told you about it.
   - **LSD:** found on your local network.
   - **Saved:** remembered from an earlier session.
6. **Speeds.** ↓ what you receive from this peer, ↑ what you send it.

### Trackers

Trackers are servers that introduce you to other peers.

![Tracker rows in each of their states](images/torrent-trackers.png)

1. **Working.** The tracker answered. It shows the seeds, leechers and completed downloads it knows of, and when it's asked again.
2. **Updating.** The engine is asking it right now.
3. **Not working.** It didn't answer, with the reason the tracker gave.
4. **Not contacted.** It hasn't been asked yet.

If every tracker is down, peers are still found through the DHT.

### Health messages

![Health messages in their colours](images/torrent-health.png)

| Message | What it means | What you can do |
|---|---|---|
| **Connection stable** | Downloading fast enough to keep up with playback. | Nothing; enjoy. |
| **Getting torrent info** | Asking peers for the list of files in the torrent. | Wait a moment. If it lasts, the torrent may be dead. |
| **Few seeders** | Few people share this torrent. | Expect a slow start, or pick a source with more seeds. |
| **Too slow** | The player is waiting for data. | Pick a smaller or better-seeded source, or try the **Fast** profile. |
| **Possible throttling** | Many peers are connected but little data arrives. | Your network or provider may be limiting torrents. |
| **Connection unstable** | The speed keeps dropping. | Check your connection, or try another source. |
| **File incomplete in the swarm** | No one connected has part of the file. | Playback may stop before the end; try another source. |
| **Corrupt data** | Some peers send broken data. | Nothing; it's downloaded again automatically. |
| **Trackers not responding** | Peers are found only through the DHT. | Usually fine, just slower to find peers. |
| **No peers** | No one sharing the torrent could be reached. | The torrent may be dead; try another source. |

## Settings

**Settings → P2P Streaming.** The **?** in the app bar opens this page.

![The P2P Streaming settings page](images/torrent-settings.png)

1. **Help.** Opens this page.
2. **P2P Streaming.** Turns torrent playback on or off.
3. **Enable seeding.** Sends pieces you have to other people. It's off by default.
4. **Hide torrent stats.** Hides the buffer, seeds, peers and speed shown while a torrent loads and plays.
5. **Prefetch torrent info.** Fetches the file list of the top torrent results while you browse sources, so they start faster. It uses a little data.
6. **External torrent server.** Plays torrents through a Stremio-compatible streaming server instead of Provenio's own engine, for example the Stremio app's server on your computer. Enter its IP address or URL; port 11470 is used unless you add one. Leave it empty to use the built-in engine.
7. **Torrent profile:**
   - **Soft:** fewer connections, easier on battery and the network.
   - **Balanced:** recommended.
   - **Fast:** more connections, for slow or high-bitrate torrents.
8. **Torrent cache size.** How much torrent data is kept on the device between plays: none, 2, 5 or 10 GB. A torrent that's playing can use more until it stops.
9. **Torrent details refresh.** How often Torrent details updates, from 100 ms to 5 seconds. Faster uses a little more battery.

> [!CAUTION]
> Seeding uploads copies of the file to others, which in many countries is treated more seriously than watching. Turn it on only if you're sure it's allowed where you live.
