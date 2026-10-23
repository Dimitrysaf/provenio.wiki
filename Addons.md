# Addons

Provenio has no content of its own. Everything you see and play comes from addons: small web services, made and run by third parties, that answer the app's questions about titles, streams and subtitles. Provenio speaks the Stremio addon protocol, so almost any addon made for Stremio works here too.

> [!WARNING]
> Provenio doesn't provide or host any addons. Some addons provide copyrighted content without permission. Make sure what you use is legal where you live.

There are two main kinds, and you need at least one of each:

- **Metadata:** titles, posters, descriptions, cast, seasons and episodes. Without it, Home stays empty.
- **Streams:** the videos you watch, found from sources like [[Torrents]] or [debrid](#kinds-of-streams) services. Without it, nothing plays.

Most addons are made and run by other people, and there are countless of them. You choose which ones to use. New? Start with [Getting started](#getting-started).

## The Addons page

**Settings → Addons.**

![addons-page](images/addons-page.png)

1. **Addons guide.** Opens this page.
2. **Installed Addons (2/3).** How many addons are on, out of how many are installed.
3. **Add an addon.** Paste an addon's manifest URL (it ends in `/manifest.json`) and tap **Install Addon**. The app reads the manifest first and adds the addon only if it's valid. A URL that's already installed is refused.
4. **Logo.** The addon's own logo, or a puzzle piece if it has none.
5. **Name.**
6. **Switch.** Turns the addon on or off. Tapping anywhere on the row does the same. A turned-off addon stays installed, with its settings, but isn't asked anything.
7. **More actions.** The addon's menu. Right-click the row opens it too. See [The menu](#the-menu).
8. **Version and description**, as the addon describes itself. If the addon can't be reached, the error shows here too.
9. **What it provides.** First its resources, then the types of title it knows:
   - **Catalogs 6:** it adds 6 lists of titles to Home and Discover.
   - **Details:** it gives full details of a title: description, cast, seasons, episodes.
   - **Streams:** it finds videos to play.
   - **Subtitles:** it finds subtitle tracks.
   - **Addon catalogs:** it lists other addons.
   - **Movies 3, Series 3, Channels, TV:** the types it knows. The number is how many of its catalogs are of that type.
10. **Grey tags.** The addon is off.

### Order

Long-press a row and drag it to move it. With a keyboard or remote, use **Move up** and **Move down** in the menu.

Order matters:

- **Details.** All metadata addons are asked at once, and the first one in the list that answers is used. Put the one whose details and artwork you prefer on top.
- **Home and Discover.** Catalogs appear in the order of their addons.
- **Sources.** Addons are listed in this order.

### The menu

![addons-menu](images/addons-menu.png)

1. **Move up.**
2. **Move down.**
3. **Configure.** Opens the addon's setup page in your browser. Only shown for addons that have one. See [Configuring an addon](#configuring-an-addon).
4. **Copy URL.** Copies the addon's address. Use it to install the same addon on another device or in another app.
5. **Reload manifest.** Reads the manifest again. Use it after the addon updated, or when it shows an error.
6. **Delete addon.** Removes it, after asking.

> [!NOTE]
> Profiles that use the main profile's addons can't add or remove addons. Switch to the main profile to change them.

### Configuring an addon

Most stream addons and aggregators have settings: which sites to search, which qualities and languages to keep, your debrid service. There's no account; your settings are written into the addon's address.

![addons-configure](images/addons-configure.png)

1. Open the menu and tap **Configure**, then **Yes**.
2. The addon's setup page opens in your browser. Choose your settings and tap **Install**.
3. Provenio opens and adds the addon with its new address.

The new address is a new addon to the app: it's added at the end of the list, and the old one stays. Delete the old one, and drag the new one where you want it.

If the setup page opens the Stremio app instead, or nothing happens, copy the link the page gives you (it ends in `/manifest.json`) and add it with **Add an addon**.

> [!CAUTION]
> A configured address can contain your debrid key. **Copy URL** gives anyone who has it your setup and your account. Don't share it publicly.

## Getting started

These three get you going. Tap **Install** in the app's documentation and the addon is added by itself; on the web, copy the manifest URL and add it with **Add an addon**.

- **Cinemeta.** Movie and series information, made by the Stremio team. [Install](stremio://v3-cinemeta.strem.io/manifest.json) · `https://v3-cinemeta.strem.io/manifest.json`
- **Torrentio.** Finds streams from torrents. Works right away, and can be [configured](#configuring-an-addon) with a debrid service. [Install](stremio://torrentio.strem.fun/manifest.json) · `https://torrentio.strem.fun/manifest.json`
- **OpenSubtitles.** Subtitles in many languages for movies and series, so you can turn them on in the player. [Install](stremio://opensubtitles-v3.strem.io/manifest.json) · `https://opensubtitles-v3.strem.io/manifest.json`

> [!WARNING]
> Torrent streams share data with other people while you watch. In many countries, streaming copyrighted content this way is illegal and can be traced back to your connection. See [[Torrents]].

### Better: use an aggregator

Once you're comfortable, we highly recommend addons that are more stable and easier to configure. The best start is an **aggregator**: it pulls results from many addons at the same time and gives you one tidy, sorted list in Sources.

![addons-aggregator-streams](images/addons-aggregator-streams.png)

*One aggregator, results from many sources.*

- [**AIOStreams**](https://github.com/Viren070/AIOStreams). Combines many stream addons into one list. Choose your sources, quality, languages and sorting.
- [**AIOMetadata**](https://github.com/cedya77/aiometadata). Combines many information sources, like TMDB, TVDB and anime databases, into one metadata addon.

A good setup: **AIOMetadata** or **Cinemeta** on top for details, **AIOStreams** for streams, **OpenSubtitles** for subtitles. Turn off the single stream addons your aggregator already includes, or you'll see every result twice.

### Where to set them up

Aggregators run on a server called an **instance**. You don't need your own: open a hosted one, set it up in your browser and install it. See [Configuring an addon](#configuring-an-addon).

- [**Midnight's addons**](https://addonsfortheweebs.midnightignite.me/addons). Reliable hosted instances of AIOStreams, AIOMetadata and more.
- [**AIOStreams public instances**](https://docs.aiostreams.viren070.me/getting-started/public-instances). The official list of free AIOStreams servers.

![addons-aggregator-setup](images/addons-aggregator-setup.png)

*An AIOStreams setup page.*

### Find more addons

- [**Stremio community addons**](https://stremio-addons.net). A large, searchable list of community addons.
- [**r/StremioAddons**](https://www.reddit.com/r/StremioAddons/). Recommendations, setups and help from the community.

## Sources

Press **Play** on a title or an episode and the **Sources** sheet opens. It asks every stream addon that knows the title, all at once, and lists what each one finds.

If **Settings → Player → Auto Stream Selection** is set to play the first source or a regex match, the sheet is skipped and a source is chosen for you. To choose yourself anyway, long-press an episode or a Continue Watching card and pick **Play manually**.

### The Sources sheet

![sources-sheet](images/sources-sheet.png)

1. **What will play.** The title's artwork, or the episode's still, with its season and episode.
2. **Refresh streams.** Asks every addon again. Use it when a source stopped working or an addon failed to answer.
3. **Close.**
4. **Search streams.** Keeps only the streams whose text matches. See [Search, filter and sort](#search-filter-and-sort).
5. **Filter and sort.** Shown only when there's something to filter or sort by. It turns purple while a filter or order is active.
6. **An addon.** Each addon is a row of its own, in the order of the Addons page. Tap it to fold its streams away or open them again.
7. **Count.** How many streams the addon found.
8. **The source playing now.** Highlighted, so you know which one you're on.
9. **A source.** Tap it to play. Each line is what the addon wrote about it, usually:
   - **Name:** the addon and the quality, like `Torrentio 4k`.
   - **Title:** the file name, which tells you the release: resolution, source (BluRay, WEB-DL), codec (x265), audio (DDP5.1).
   - **👤 523:** seeds, people sharing the whole file. More seeds means a faster start. Only torrent sources have them.
   - **💾 21.4 GB:** the file size. Bigger usually means better picture, and more data.
   - **⚙️ ThePirateBay:** the site the torrent was found on.
10. **Still answering.** The addon hasn't finished searching. Its streams appear as they arrive.
11. **Where a stream came from.** An aggregator gathers streams from many addons, so each one names its own above it.
12. **Badges.** Small images an addon or a badge pack adds, like the debrid service or HDR, and the file size. Turn them off in **Settings → Streams**.
13. **Links out.** An addon whose streams all open elsewhere, like a Netflix or Prime Video link, starts folded. Tapping one of those opens the service's app or website. Hide them all with **Settings → Streams → Hide external streaming services links**.

A greyed-out source can't be played here. Torrent sources need **P2P Streaming** on (see [[Torrents]]) or a debrid service.

Some groups aren't addons: videos the title's own details link to, like a YouTube trailer, get a group named after their site.

### Search, filter and sort

![sources-filter](images/sources-filter.png)

1. **Search.** Plain text matches anywhere in a source's name, title or description, ignoring case. It's also a regular expression, so `2160p|4k` keeps either, and `^(?!.*CAM)` drops cam recordings. A pattern that isn't valid is searched as plain text.
2. **Filter and sort.** On a phone it opens as a sheet; on a larger screen, as a menu.
3. **Size.** Largest or smallest file first. Shown only when at least one source says its size.
4. **Seeds.** Most or fewest seeds first. Shown only when at least one source says how many seeds it has, so only for torrents.
5. **All qualities.** Clears the quality filter, so every quality shows. It's checked while no single quality is.
6. **A quality.** Keeps only sources of the checked qualities. The quality is read from the source's text: 4K (2160p, UHD), 1080p, 720p, SD (576p, 480p, 360p). Sources that don't say are **Unknown**.

Sorting works inside each addon: the addons stay in their order, and each one's streams are reordered. Sources that don't say their size or seeds go last.

Your order and qualities are remembered for the next title, until you change them. A quality the next title doesn't have is ignored, so a filter never hides everything.

### A source's actions

Long-press a source, or right-click it.

![sources-actions](images/sources-actions.png)

1. **Copy stream link.** Copies the video's direct address. For a debrid source, the link is fetched first. Torrents have no direct link.
2. **Open in external player.** Plays it in another app, like VLC or mpv. If you set an external player as default, this reads **Open in internal player** instead.
3. **Download file.** Saves the video to watch offline. See **Settings → Storage**.

### Changing the source while watching

![player-sources](images/player-sources.png)

1. **Sources.** Opens the same list over the video, with the source playing now highlighted. Pick another and it continues from where you are. Long-press a source for its actions.
2. **Episodes.** For a series: pick an episode, then its source.

Change the source when the video buffers a lot, the picture or audio is wrong, or the subtitles don't match.

### Settings that change the list

- **Settings → Streams:** show or hide badges and addon logos, put badges above or below the text, import badge packs, and hide links to streaming services.
- **Settings → Player → Stream auto-play:** play the first source, a source matching your regex, or always let you choose; and how long to wait for addons before choosing.

## How addons work

### The big picture

![addons-overview](images/addons-overview.png)

The app sits in the middle and asks each addon only for what it offers. One addon can offer several things. Each kind of answer is called a **resource**:

- **catalog:** lists of titles, such as "Popular movies". These fill Home, Discover and Search.
- **meta:** the full details of one title: description, cast, artwork, seasons and episodes.
- **stream:** where to play a title from.
- **subtitles:** subtitle tracks for a title.

An **aggregator** is an addon that asks many other addons itself and returns one combined, sorted answer. AIOStreams does this for streams, AIOMetadata for metadata.

### The manifest

Every addon starts with a manifest: a JSON file that says who the addon is and what it can answer. The tags on the Addons page are read from it.

![addons-manifest](images/addons-manifest.png)

1. **id, name, version.** Who the addon is. The id never changes; the version goes up with updates.
2. **resources.** Which of catalog, meta, stream and subtitles it answers.
3. **types.** Which kinds of title it knows: `movie`, `series`, `channel`, `tv`.
4. **idPrefixes.** Which title IDs it understands. See [Title IDs](#title-ids).
5. **catalogs.** The lists it offers. `extra` says what each list accepts, such as a search term, a genre or a page offset.
6. **behaviorHints.** Extra flags. `configurable` means it has a setup page, which is what shows **Configure** in its menu.

### A request

The app asks an addon a question by building a URL from the manifest's address. No accounts, no sessions: every question is one plain HTTPS request.

![addons-request](images/addons-request.png)

1. **Base.** The addon's address: its manifest URL without `/manifest.json`.
2. **Resource.** What is asked for.
3. **Type.** The kind of title.
4. **ID.** Which title. Episodes add `:season:episode`.
5. **.json.** Every answer is plain JSON.

Catalog requests can also carry extras before `.json`, such as `/search=dune` or `/skip=100` for the next page.

### From browsing to watching

![addons-journey](images/addons-journey.png)

1. **Browsing Home.** Each row is one catalog from one addon.
2. **Searching.** The same catalogs, asked with a search term. Only catalogs that accept `search` are asked.
3. **Opening a title.** A meta request, sent to every metadata addon that knows the title's type and ID.
4. **Pressing Play.** A stream request, sent to every stream addon at once. Their answers fill the Sources sheet.
5. **Watching.** A subtitles request, sent to every subtitle addon. The tracks appear in the player's Subtitles sheet.

### Title IDs

Addons don't share data with each other. They only agree on how to name a title, so a title from one addon can be looked up in another.

![addons-ids](images/addons-ids.png)

Most addons use IMDb IDs, which start with `tt`. Anime addons often use Kitsu (`kitsu:`), MyAnimeList (`mal:`) or AniList (`anilist:`) IDs. The manifest's `idPrefixes` tells the app which IDs an addon understands, so it's never asked about a title it can't know.

### Kinds of streams

A stream addon doesn't send video. It sends a list of places to play from: the rows of the Sources sheet.

![addons-streams](images/addons-streams.png)

- **Torrent.** An `infoHash` and a file number. Played with P2P Streaming. See [[Torrents]].
- **Debrid.** A debrid service (Real-Debrid, AllDebrid, TorBox and others) downloads the torrent on its servers and sends you the file over HTTPS. Faster, no peers see your IP address, but it's a paid account.
- **Direct.** A plain link to a video file or an HLS stream.
- **External.** A link opened outside the player, or a YouTube video such as a trailer.

The name, description, seeds and size you see on a source are text the addon wrote. The app reads the quality, size and seeds from that text to filter and sort.

### Configuration

![addons-config](images/addons-config.png)

1. You choose your settings on the addon's setup page.
2. The page writes them into the addon's URL, usually as one long encoded segment before `/manifest.json`.
3. **Install** opens a `stremio://` link with that URL, and the app adds it.

## Having trouble?

- **Home is empty.** Add a metadata addon and make sure it's turned on.
- **Nothing plays, or "No streams found".** Add a stream addon that supports what you're watching. Anime often needs an addon that understands Kitsu IDs.
- **Every source shows twice.** Your aggregator already includes a stream addon you also installed on its own. Turn one off.
- **Wrong details or artwork.** Another metadata addon answered first. Drag the one you prefer to the top.
- **An addon shows an error.** Open its menu and tap **Reload manifest**. If it still fails, its server may be down; hosted aggregators usually list other instances.
- **Slow or not working.** The instance may be busy. Try another one.
- **A source buffers or won't start.** Try one with more seeds, a smaller file, or a debrid source. In the player, use **Sources** to switch.

## Glossary

- **Addon.** A small online service that fills Provenio with content: titles, streams or subtitles.
- **Manifest.** The address of an addon, usually ending in `manifest.json`. It tells the app the addon's name and what it provides. Installing an addon means adding its manifest link.
- **Metadata.** Information about movies and shows: titles, posters, descriptions, cast, seasons and episodes. Metadata addons fill Home, Search and detail pages.
- **Streams.** The actual video. When you press Play, stream addons search their sources and return a list of videos to choose from.
- **Source.** One place to play a title from: a row in the Sources sheet.
- **Resource.** One kind of answer: catalog, meta, stream or subtitles.
- **Catalog.** A list of titles an addon offers.
- **Type.** The kind of title: movie, series, channel or tv.
- **ID.** A title's name that all addons agree on, such as `tt0944947`.
- **idPrefixes.** The kinds of ID an addon understands.
- **Torrent.** A way of sharing files directly between people. Torrent streams can start slower, depend on how many people share the file, and show your connection to others. See [[Torrents]].
- **Seeds.** People sharing a torrent's whole file.
- **Debrid.** A paid service that downloads files on its own servers and streams them to you. Usually faster and more private than torrents. It's optional, and you connect it in an addon's settings.
- **Aggregator.** An addon that collects results from many other addons and shows them as one organised list.
- **Instance.** A copy of an addon running on a server. Popular addons have several. If one is slow or down, you can use another.
- **Setup page.** An addon's settings page, opened in your browser. After changing settings, install the addon again to apply them.
- **Configured URL.** An addon's address with your settings written into it.
