# Torrents

Provenio streams torrents: it downloads the pieces the player needs first, in playback order, so a video starts within seconds instead of after the whole file arrives.

> [!WARNING]
> Provenio provides no content; your addons do. Everyone in a torrent's swarm can see your IP address, and downloading copyrighted material may be illegal where you live.

## Turning it on

**Settings → P2P Streaming → P2P Streaming.** The first time, you confirm that you understand the risks.

## Torrent details

Open **Torrent details** while a torrent plays or downloads. It updates live and shows only the torrent that is active.

### Speed

![torrent-speed](images/torrent-speed.png)

1. **Help.** Opens this page. Back returns to Torrent details.
2. **Health message.** A plain-language verdict on how the torrent is doing. See [Health messages](#health-messages).
3. **Download.** Current download speed.
4. **Upload.** Current upload speed. Shown only when seeding is on.
5. **Speed graph.** The last two minutes, newest on the right: download in purple, upload in pink.

### Pieces

A torrent is split into equal pieces. Each piece is downloaded from any peer and checked on its own.

![torrent-pieces](images/torrent-pieces.png)

1. **Pieces on this device**, out of the file's total.
2. **Ready ahead.** How much video is downloaded past where you're watching, which is how long playback can continue if the download stopped now. With nothing playing, it's how much of the file is ready.
3. **Playhead.** Your position in the file.
4. **Needed now.** Pieces the player is waiting for (red). If they stay red, playback buffers.
5. **Availability strip.** The darker the strip under a piece, the more connected peers have it. An empty gap means no one connected has it.
6. **Legend:**
   - **Cached on this device:** downloaded and kept.
   - **Seeded from this device:** sent to others.
   - **Downloading:** arriving now.
   - **Needed now:** the player is waiting for it.
   - **Missing:** not downloaded yet.

### Transfer and swarm

![torrent-transfer-swarm](images/torrent-transfer-swarm.png)

1. **Progress.** How much of the playing file has arrived.
2. **Downloaded.** Download speed, with the amount this session and in total.
3. **Uploaded.** Upload speed, with the amount this session and in total. Shown only when seeding is on.
4. **Time left.** Time to finish at the current speed. It shows ∞ while nothing arrives.
5. **Share ratio.** Uploaded ÷ downloaded. Shown only when seeding is on.
6. **Wasted.** Data thrown away and fetched again:
   - **Redundant:** pieces that arrived twice.
   - **Failed hash checks:** broken data sent by a peer.
7. **Connected.** Seeds and peers you're connected to now.
8. **In the swarm.** Seeds and leechers the trackers report for the whole torrent.
9. **Known to the engine.** Peers found so far, connected or not.
10. **Availability.** Complete copies of the file among connected peers. Below 1.0, part of the file can't be downloaded from anyone connected.

A **seed** has the whole file. A **peer** (leecher) has part of it. More seeds means a faster, steadier stream.

### Torrent

![torrent-info](images/torrent-info.png)

1. **File.** The file being played, and its size.
2. **Size.** All files in the torrent together.
3. **Files in torrent.** A torrent can hold several files, such as the video, subtitles and samples. Only the one you play is downloaded.
4. **Pieces.** Piece count × piece size.
5. **State:**
   - **Fetching metadata:** getting the file list from peers.
   - **Checking files:** verifying data already on the device.
   - **Downloading.**
   - **Finished.**
   - **Seeding.**
6. **Active for.** How long the torrent has been running.
7. **Next announce.** When the engine next asks the trackers for peers.
8. **Current tracker.** The tracker last contacted.
9. **Info hash.** The torrent's unique ID. Links with the same info hash are the same torrent.

### Peers

![torrent-peers](images/torrent-peers.png)

1. **Progress ring.** How much of the torrent the peer has. Pink means 100%, a seed.
2. **Client.** The peer's torrent app.
3. **Address.** The peer's IP address.
4. **Flags:**
   - **Seed:** has the whole file.
   - **ms:** round-trip time; lower is better.
   - **Encrypted:** your traffic with this peer is encrypted.
   - **µTP:** a protocol that gives way to your other internet use.
   - **Connecting:** not connected yet.
   - **Choking us:** the peer is not sending to you right now.
   - **Snubbed:** the peer stopped sending for a while.
   - **Web seed:** a web server hosting the file.
   - **Incoming:** the peer connected to you.
5. **How it was found:**
   - **Tracker:** from a tracker.
   - **DHT:** the trackerless network of torrent apps.
   - **PEX:** another peer shared it.
   - **LSD:** your local network.
   - **Saved:** remembered from earlier.
6. **Speeds.** ↓ received from the peer, ↑ sent to it.

### Trackers

Trackers are servers that tell you which peers share the torrent.

![torrent-trackers](images/torrent-trackers.png)

1. **Working.** It answered: seeds, leechers and completed downloads it knows of, and when it's asked next.
2. **Updating.** Being asked right now.
3. **Not working.** It failed, with the reason it gave.
4. **Not contacted.** Not asked yet.

Peers are still found through DHT and PEX when every tracker is down.

### Health messages

![torrent-health](images/torrent-health.png)

| Message | Meaning | What to do |
|---|---|---|
| **Connection stable** | Downloading faster than the video plays. | Nothing. |
| **Getting torrent info** | Fetching the file list from peers. | Wait. If it doesn't finish, the torrent is likely dead. |
| **Few seeders** | Few people share the torrent. | Expect a slow start, or pick a source with more seeds. |
| **Too slow** | The player is waiting for data. | Pick a smaller or better-seeded source, or set the profile to **Fast**. |
| **Possible throttling** | Many peers, little data. | Your network or provider may be limiting torrent traffic. |
| **Connection unstable** | The speed keeps dropping. | Check your connection or try another source. |
| **File incomplete in the swarm** | No one connected has part of the file. | Playback may stop early. Try another source. |
| **Corrupt data** | Peers sent broken pieces. | Nothing. They're downloaded again automatically. |
| **Trackers not responding** | Peers come only from DHT. | Usually fine, but peers are found more slowly. |
| **No peers** | No one sharing the torrent could be reached. | The torrent is likely dead. Try another source. |

## Settings

**Settings → P2P Streaming.** The **?** in the app bar opens this page.

![torrent-settings](images/torrent-settings.png)

1. **Help.** Opens this page.
2. **P2P Streaming.** Turns torrent playback on or off.
3. **Enable seeding.** Sends pieces you have to others. Off by default. See the caution below.
4. **Hide torrent stats.** Hides the buffer, seeds, peers and speed shown while a torrent loads and plays.
5. **Prefetch torrent info.** Fetches the file list of the top torrent results while you browse sources, so they start faster. Uses a little data.
6. **External torrent server.** Streams through a Stremio-compatible streaming server instead of Provenio's own engine, for example the Stremio app's server on a computer. Enter its IP address or URL; port 11470 is used unless you add one. Leave it empty for the built-in engine.
7. **Torrent profile:**
   - **Soft:** fewer connections; saves battery and bandwidth.
   - **Balanced:** recommended.
   - **Fast:** more connections; for slow or high-bitrate torrents.
8. **Torrent cache size.** Torrent data kept between plays: none, 2, 5 or 10 GB. A torrent that's playing can exceed it until it stops.
9. **Torrent details refresh.** How often Torrent details updates, from 100 ms to 5 s. Faster costs a little battery.

> [!CAUTION]
> Seeding uploads the file to others. In many countries that is treated more seriously than watching. Turn it on only if it's allowed where you live.

## How torrents work

BitTorrent is a way to share files without a central server. Everyone who downloads a file also shares the parts they already have, so the more people download it, the faster it gets for everyone.

### From creation to seeding

![concept-lifecycle](images/concept-lifecycle.png)

1. **Someone creates the torrent.** Their client cuts the files into pieces, computes a fingerprint for each piece, and writes all of it into a small .torrent description.
2. **The link is published.** The .torrent file or its magnet link is posted on a website, a forum or an addon. The link holds no video, only the description.
3. **Clients find each other.** Every client that opens the link asks trackers and the DHT who else has the same torrent.
4. **Pieces are traded.** Each client downloads its missing pieces from many others at once and uploads the pieces it already has.
5. **Finished downloaders become seeds.** Once every piece is downloaded and checked, a client can keep sharing. A torrent stays alive only while someone seeds it.

### A file becomes a torrent

![concept-pieces](images/concept-pieces.png)

1. **The files.** One video, or a whole folder.
2. **Pieces.** The data is cut into equal pieces, usually 256 KB to 16 MB, numbered in order. Any piece can come from anyone who has it.
3. **Fingerprints.** Each piece gets a hash: a short code computed from its exact bytes. Change one byte and the hash no longer matches.
4. **The .torrent file.** The description: file names and sizes, the piece size, every piece's hash, and usually some trackers.
5. **Info hash.** The hash of that description, and so the torrent's unique ID. The same info hash always means exactly the same files.

### A magnet link

A magnet link is a short way to share a torrent. Instead of the whole .torrent file, it carries only the info hash; clients then fetch the full description from the peers they find.

![concept-magnet](images/concept-magnet.png)

1. **magnet:?** Marks the text as a magnet link.
2. **xt=urn:btih:…** The info hash, the only required part.
3. **dn=…** A display name, used until the real description arrives.
4. **tr=…** A tracker to ask first. A link can list several.

### Finding peers

![concept-finding](images/concept-finding.png)

1. **Trackers.** Servers that keep a list of who shares each info hash. Clients announce themselves and get back a list of addresses. A tracker only introduces people; it never holds the files.
2. **DHT.** A distributed hash table: a network formed by the clients themselves, with no server, where each one remembers some of who shares what. It keeps torrents working when every tracker is gone.
3. **PEX.** Peer exchange: connected peers tell each other about more peers.

Clients on the same local network can also find each other directly (**LSD**, local service discovery).

### The swarm

Everyone sharing the same torrent forms its **swarm**. Each program taking part is a **client**.

![concept-swarm](images/concept-swarm.png)

1. **Seed.** Has every piece and only uploads.
2. **Peer** (leecher). Has some pieces. It downloads the rest and uploads what it has.
3. **Downloading from many.** Pieces arrive from many people at the same time, so no single sender limits the speed.
4. **Peers trade.** Peers swap pieces among themselves, so a popular torrent doesn't depend on its seeds.

### Who sends to whom

Upload bandwidth is limited, so every client chooses whom to send to.

![concept-titfortat](images/concept-titfortat.png)

- **Tit-for-tat.** A client sends most to the peers that send it the most back. Sharing is rewarded with speed.
- **Choking.** A peer that gives nothing back is choked: the client stops sending to it for a while.
- **Optimistic unchoke.** Every so often a client sends to a random peer anyway. That's how newcomers, who have nothing to offer yet, get their first pieces, and how better partners are discovered.

### Which pieces come first

![concept-order](images/concept-order.png)

- **Rarest first.** Most clients download the pieces that the fewest peers have, from anywhere in the file. That keeps every piece alive in the swarm, but the file is only usable once it's complete.
- **Sequential.** Streaming clients download in playback order from the current position, keeping some pieces ready ahead, so a video can play while it downloads. If the next pieces are rare, playback has to wait for them.

### Every piece is checked

![concept-check](images/concept-check.png)

When a piece arrives, the client computes its hash and compares it with the one in the torrent's description. A match is kept. A mismatch, from a dropped connection or a peer sending bad data, is thrown away and downloaded again from someone else. That's why a torrent can't be corrupted or tampered with along the way, even though it comes from strangers.

### Glossary

| Term | Meaning |
|---|---|
| **BitTorrent** | The protocol for sharing files piece by piece among the people downloading them. |
| **Torrent** | The description of a set of files: names, sizes, pieces and their hashes. |
| **Magnet link** | A link carrying a torrent's info hash; the rest is fetched from peers. |
| **Info hash** | The unique ID of a torrent. |
| **Piece** | One equal-sized part of the files, downloaded and checked on its own. |
| **Hash** | A short fingerprint computed from data, used to check it arrived intact. |
| **Client** | A program that takes part in torrents. |
| **Swarm** | Everyone sharing the same torrent. |
| **Seed** | Someone with every piece. |
| **Peer / leecher** | Someone with only some pieces. |
| **Tracker** | A server that lists who shares a torrent. |
| **Announce** | A client telling a tracker it's there and asking for peers. |
| **DHT** | A serverless network of clients that does a tracker's job. |
| **PEX** | Peers telling each other about more peers. |
| **Seeding** | Uploading pieces to others, especially after the download finishes. |
| **Ratio** | Uploaded divided by downloaded. |
| **Availability** | How many complete copies of the files exist among the peers. |
| **Choking** | Pausing uploads to a peer. |
| **Rarest first** | Downloading the least common pieces first, to keep the swarm healthy. |
| **Dead torrent** | A torrent no one seeds anymore; parts of it can't be downloaded. |
