# Addons

Provenio has no content of its own. Addons bring it: titles and posters, the streams you play, and subtitles. Provenio works with Stremio addons, so almost any addon made for Stremio works here too.

> [!WARNING]
> Provenio doesn't provide or host any addons. They're made and run by third parties, and you choose which ones to use. Some provide copyrighted content without permission. Make sure what you use is legal where you live.

## How to install addons

![addons-install](images/addons-install.png)

1. **Find an addon.** Search the web for "Stremio addons", and open the addon's website.
2. **Copy its link.** Every addon has a link that ends in `manifest.json`. Copy it. If the website has an **Install** button, you can tap that instead: Provenio opens and adds the addon by itself.
3. **Open Settings → Addons** and tap **Add an addon**.
4. **Paste the link** into **Addon URL** and tap **Install Addon**.

Provenio checks the link and adds the addon to the end of your list.

You need at least one addon for **details** (titles, posters, episodes), or Home stays empty, and one for **streams**, or nothing plays.

### What an addon provides

![addons-row](images/addons-row.png)

1. **Logo.** The addon's own, or a puzzle piece if it has none.
2. **Name.**
3. **Switch.** Turns the addon on or off. Tapping the row does the same. An addon that's off stays installed but isn't used.
4. **More actions.** The addon's menu. See [How to manage addons](#how-to-manage-addons).
5. **Version and description**, as the addon describes itself. If the addon can't be reached, the error shows here.
6. **What it gives you:**
   - **Catalogs:** lists of titles for Home and Discover.
   - **Details:** a title's description, cast, seasons and episodes.
   - **Streams:** sources to play.
   - **Subtitles:** subtitle tracks.
   - **Addon catalogs:** lists of other addons.
7. **The number on Catalogs** is how many lists the addon adds.
8. **What it covers:** Movies, Series, Channels or TV. The number is how many of its lists are of that kind.

The tags are grey while the addon is off.

## How to manage addons

Tap **⋮** on an addon, or right-click it.

![addons-menu](images/addons-menu.png)

1. **Move up.**
2. **Move down.** You can also long-press an addon and drag it. The order matters: when more than one addon has details for a title, the one higher up is used, and Home, Discover and Sources follow the same order.
3. **Configure.** Opens the addon's settings in your browser. Only shown for addons that have settings.
4. **Copy URL.** Copies the addon's link, to install it somewhere else.
5. **Reload manifest.** Reads the addon again. Use it after the addon updates, or when it shows an error.
6. **Delete addon.** Removes it, after asking.

### Configuring an addon

![addons-configure](images/addons-configure.png)

1. Tap **Configure**, then **Yes**.
2. The addon's settings open in your browser. Choose them and tap **Install**.
3. Provenio adds the addon with your settings.

The configured addon is added as a new one, at the end of your list. Delete the old one.

> [!CAUTION]
> Your settings are saved inside the addon's link, and can include an account key. Anyone with the link can use them. Don't share it publicly.

## The Sources sheet

Press **Play** and the Sources sheet opens with everything your addons found. Each source's text comes from the addon that found it, so it's drawn as grey lines here.

![sources-sheet](images/sources-sheet.png)

1. **What will play.** The title, or the episode.
2. **Refresh streams.** Asks every addon again.
3. **Close.**
4. **Search streams.** Shows only the sources whose text matches what you type.
5. **Filter and sort.** See [Filter and sort](#filter-and-sort).
6. **An addon's section.** Tap it to fold its sources away, or open them again. Sections follow the order of your addons.
7. **How many sources** the addon found.
8. **The source playing now.**
9. **A source.** Tap it to play.
10. **Still searching.** The addon hasn't answered yet. Its sources appear as they arrive.
11. **Where it came from.** When one addon collects sources from others, each source says which one.
12. **Badges.** Small images the addon adds. Turn them off in **Settings → Streams**.
13. **Opens elsewhere.** This source opens in another app or website, not in the player.
14. **A folded section.** Sections of sources that only open elsewhere start folded. Hide them all in **Settings → Streams**.

A greyed-out source can't be played here.

### Filter and sort

![sources-filter](images/sources-filter.png)

1. **Search.** Plain text, or a regular expression: `2160p|4k` finds either.
2. **Filter and sort.** Purple while something is chosen.
3. **Size.** Largest or smallest first.
4. **Seeds.** Most or fewest first.
5. **All qualities.** Shows every quality.
6. **A quality.** Shows only the checked ones.

Size, seeds and quality are read from each source's text, so an option only appears when a source states it. Sorting reorders the sources inside each section. Your choice is kept for the next title.

### A source's menu

Long-press a source, or right-click it.

![sources-menu](images/sources-menu.png)

1. **The source's name.**
2. **Copy stream link.** Copies the video's link.
3. **Open in external player.** Plays it in another app, like VLC.
4. **Download file.** Saves it to watch offline.

### Changing the source while watching

![player-sources](images/player-sources.png)

1. **Sources.** Opens the same list over the video. Pick another source and it carries on from where you are.
2. **Episodes.** Pick another episode, then its source.

## How an addon works

An addon is a server on the internet. When the app needs something, it asks the addon and the addon answers. Each addon does one job or a few.

![addons-overview](images/addons-overview.png)

- **Metadata addons** collect information about titles: names, posters, descriptions, cast, seasons and episodes.
- **Stream addons** find where a title can be played: torrents (magnet links), debrid links or direct video links.
- **Subtitle addons** find subtitle files.
- **Aggregators** do the asking for you.

### Aggregators

![addons-aggregator](images/addons-aggregator.png)

An aggregator asks many addons at once and answers with one combined, sorted list. You set it up once, in one place, instead of installing and configuring many addons.

Aggregators run on servers called **instances**. You don't need your own: many are hosted for free. If one is slow, try another.

### Inside an addon

Every addon has a **manifest**: the file its link points to. It says who the addon is and what it gives you. The tags on the Addons page come from it.

![addons-manifest](images/addons-manifest.png)

1. **id, name, version.** Who the addon is.
2. **resources.** What it gives you: `catalog`, `meta` (details), `stream`, `subtitles`.
3. **types.** What it covers: `movie`, `series`, `channel`, `tv`.
4. **idPrefixes.** Which titles it knows. `tt` means IMDb IDs.
5. **catalogs.** The lists it adds, and what they can search or filter by.
6. **behaviorHints.** Extras. `configurable` means it has settings, which shows **Configure** in its menu.

To ask for something, the app adds to the addon's link:

![addons-request](images/addons-request.png)

1. **The addon's link,** without `/manifest.json`.
2. **What's asked for.**
3. **The kind of title.**
4. **Which title.** For an episode, its season and episode too.
5. **The answer** is plain text in JSON.

### What a stream addon answers

A stream addon doesn't send the video. It sends a list of places to play it from: the sources in the Sources sheet.

![addons-streams](images/addons-streams.png)

- **Torrent.** A magnet link: the video is downloaded in pieces from other people while you watch. See [[Torrents]].
- **Debrid.** A paid service downloads the torrent on its own servers and sends you the video.
- **Direct.** A link to a video file on a server.
- **External.** A link that opens in another app or website.

> [!WARNING]
> Torrent streams share data with other people while you watch. In many countries, streaming copyrighted content this way is illegal and can be traced back to your connection.
