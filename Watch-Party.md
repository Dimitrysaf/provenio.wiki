# Watch party

Watch together with friends, wherever they are. One person hosts a room, the others join it with a link, and everyone's player plays, pauses and skips together. There's a chat, and guests can suggest what to watch next.

There's no Provenio server in between. The host's device **is** the room: guests connect straight to it over the internet.

> [!WARNING]
> Everyone in a room sees your profile name and your messages. The host sees every guest's internet address, and guests see the host's. Whatever the host plays, every guest's device opens too: a torrent is downloaded and shared from each of them. Only share a room with people you trust.

![watchparty-steps](images/watchparty-steps.png)

## How a room works

![watchparty-overview](images/watchparty-overview.png)

- **Your device hosts the room.** It keeps everyone in step and passes the chat around.
- **Your router lets guests in.** When you create a room, Provenio asks your router to open one port, TCP `47640`, to the internet, for as long as the room is open. The router does this with **UPnP** or **NAT-PMP**.
- **Guests connect to your public address.** The invite link carries it, along with a key only your room accepts.

Your room needs a router that opens the port, and an internet address that's your own. See [Opening your router](#opening-your-router).

## How to create a party

Open **Profile → Watch party**.

![watchparty-start](images/watchparty-start.png)

1. **Create a room.** Your device is the server for the room. 
2. **Scan an invite.** Joins a room from the QR code on the host's screen. Only on devices with a camera.
3. **Paste an invite link.** Joins a room from a link the host sent you.

Tap **Create a room** and confirm. Provenio asks your router to open the room, which takes a few seconds. When it's open, the room's chat appears.

> [!NOTE]
> If the router doesn't open the port see [Troubleshooting](#troubleshooting).

### Inviting people

In the chat, tap the **settings** icon at the top right to open the room's details.

![watchparty-room](images/watchparty-room.png)

1. **Status.** Connected, and your room's address on the internet.
2. **Show the invite.** A QR code to scan, and **Copy the link** to send it in any messaging app.
3. **Members.** Everyone in the room, you included. With a member limit, it shows how many places are taken.
4. **A guest.** Tap them to **Remove** or **Ban** them. A removed guest can come back with the link. A banned one can't, until you tap them under **Banned** to let them in again.
5. **Close the room.** Sends everyone out. Guests see this page too, of course without the **Show the invite** button, and with **Leave the room** here instead.

### Joining a room

Open the invite link on a device with Provenio, scan the QR code, or paste the link under **Settings → Watch party → Paste an invite link**.

With **Ask before someone joins** on, you wait until the host lets you in. If they don't answer within 2 minutes, try again.

You and the host need the same version of Provenio.

If your connection drops, Provenio says **Reconnecting to the room…** and tries again for a minute. Once it gets back in, the host doesn't have to let you in again.

### Status bar

While you're in a room, a line across the top of the app says what's going on. Tap it to open the room's chat.

![watchparty-line](images/watchparty-line.png)

1. **What's going on.** Shows whats is the host doing.
2. **Join.** When the host is watching and you've left the player, this takes you back in, at the host's time.

> [!TIP]
> When the host opens the Sources sheet, the line reminds them that **everyone plays the source you pick**. Pick one with many seeds and peers, so everyone's player keeps up.

### Troubleshooting

#### "Couldn't open the room"

![watchparty-error](images/watchparty-error.png)

1. **Why the room couldn't open.**
2. **I want help.** Opens this page.
3. **Close.**

**"Your router didn't open a port for the room"**

The router didn't answer Provenio's UPnP or NAT-PMP request.

- **Turn on UPnP** in your router's settings. See [Turning on UPnP](#turning-on-upnp).
- **Try Wi-Fi.** Some routers only answer UPnP for devices on Wi-Fi, not for devices plugged in with a cable. If a room opens from your phone but not from your computer, this is likely why.
- **Forward the port yourself.** See [Forwarding the port yourself](#forwarding-the-port-yourself).

**"Your internet provider shares your address with others"**

The router opened the port, but its address on the internet isn't yours alone, so guests still can't reach it. This happens when:

- **Your provider uses CGNAT** (carrier-grade NAT), sharing one address between many customers. Common with mobile data, and with some fibre and cable providers. Ask your provider for a **public IPv4 address**. Some give one for free when asked, others for a fee.
- **Another router sits in front of yours**, such as the provider's modem with your own router behind it. Turn on UPnP on the one in front too, or set it to **bridge mode** so your router is the only one.

**"Connect to a network to open a room"**

Your device isn't on any network.

#### "Your firewall is blocking guests"

On Linux, Provenio checks whether firewalld lets guests through. If not, it shows this message. Tap **Allow** to open the room's port, or run the command it shows in a terminal.

#### Guests can't join

| What the guest sees | What to do |
| --- | --- |
| **Couldn't reach the room.** | The room may be closed, or the host's router or firewall is blocking guests. Check that the host's room is still open and its **Status** says Connected. |
| **That isn't a watch party invite link.** | The link is incomplete. Copy it again with **Copy the link**. |
| **The room didn't accept this link.** | The link is from an older room. Ask the host for the current one. |
| **The room is full.** | The room has reached its **Member limit**. |
| **The host banned you from this room.** | The host can unban you under **Banned**. |
| **The host didn't let you in.** | The host tapped **Deny**, or didn't answer in time. |
| **The host runs a different version of Provenio.** | Both of you update to the latest version. |

#### Guests fall behind

- **Pick a well seeded source.** Everyone streams the source you pick. A torrent with few seeds is slow for everyone.
- **Use a looser sync.** Set **Keep everyone within** to 3 or 8 seconds, so small stutters don't pull guests back.
- **Don't wait forever.** Set **Wait for at most**, or tap **Don't wait** on the line in the player.

## Opening your router

Guests from outside can only reach your room through a port your router opens. There are two ways to open one: let Provenio ask for it with **UPnP**, or **forward** it yourself.

> [!TIP]
> To open your router's settings, type its address into your browser. It's usually `192.168.1.1` or `192.168.0.1`, and it's often printed on a sticker on the router, with the password.

### Turning on UPnP

UPnP lets apps on your network ask the router to open a port, and close it again when they're done. Provenio opens TCP `47640` when you create a room, and closes it when the room closes.

![watchparty-upnp](images/watchparty-upnp.png)

1. **UPnP.** Turn it on. It's often under **Advanced**, **NAT** or **Network**. It may be called **UPnP IGD**.
2. **NAT-PMP.** Apple's version of the same idea, found on some routers. Provenio uses whichever the router has. Turning on both doesn't hurt.
3. **Port mappings.** While a room is open, Provenio's port shows here as **Provenio watch party**. If you see it, the router did its part.

Save, and create the room again.

> [!NOTE]
> UPnP lets any app on your network open ports, not just Provenio. If you'd rather not leave it on, forward the port yourself instead.

### Forwarding the port yourself

If your router has no UPnP, or it only answers devices on Wi-Fi, forward the port by hand. It stays open until you remove the rule.

![watchparty-portforward](images/watchparty-portforward.png)

1. **Name.** Any name, so you remember what the rule is for.
2. **Protocol.** TCP. If the router only offers **Both** or **TCP/UDP**, that works too.
3. **External port.** `47640`.
4. **Internal IP.** The address of the device that hosts the room, inside your home network. Find it in the device's network settings: on Android under **Wi-Fi → your network**, on Windows with `ipconfig`, on Linux and macOS with `ip addr` or in the network settings.
5. **Internal port.** `47640` again.
6. **Save.** Then create the room again.

> [!IMPORTANT]
> Your router may give your device a different internal address after a restart, and the rule would then point at the wrong device. In the router's **DHCP** settings, **reserve** the address for your device (also called a **static lease**), so it always gets the same one.

## Settings

The host sets the room's rules. Guests see them, but can't change them. Open them from the **settings** icon at the top of the chat.

Your choices are remembered: your next room starts with the same settings.

### Room settings

![watchparty-settings-room](images/watchparty-settings-room.png)

1. **Member limit.** How many people the room holds, you included: from 2 to 20, or **Unlimited**. When it's full, nobody else gets in.
2. **Ask before someone joins.** On by default. Someone with the link waits until you tap **Let in** in the chat. Only you see their request. See [Chat](#chat).
3. **Chat.** Turns the chat on or off for everyone. When it's off, guests see **The host turned chat off**, and the chat button leaves the player.
4. **Slow mode.** How long each guest waits between messages: **Off**, 5, 10, 30 or 60 seconds. The host is never slowed down.
5. **Suggestions.** Lets guests suggest what to watch. See [Suggestions](#suggestions).
6. **Polls.** Lets guests vote on each other's suggestions. Only shown while suggestions are on. Off by default.

### Playing together

![watchparty-settings-playing](images/watchparty-settings-playing.png)

1. **When someone pauses.** See [When someone pauses](#when-someone-pauses).
2. **When someone skips.** See [When someone skips](#when-someone-skips).
3. **While someone is loading.** See [While someone is loading](#while-someone-is-loading).
4. **Wait for at most.** How long the room waits for someone loading: **As long as it takes**, or 15, 30, 60 or 120 seconds. Only shown with **Pause for everyone** while loading.
5. **Keep everyone within.** How far a guest may drift from the host before their player is put back in step: **1 second** (the default), **3 seconds** or **8 seconds**. A looser setting suits slow connections. Hidden with **Continue normally** while loading.
6. **Match the host's subtitles and audio.** Off by default. When on, guests switch to the subtitle and audio languages the host picks, if their source has them.
7. **Share my stream links.** Off by default. See [What guests watch](#what-guests-watch).

Each picture below shows the host and a guest over the same stretch of time.

#### When someone pauses

![watchparty-pause](images/watchparty-pause.png)

- **Pause for everyone.** A guest who pauses pauses the whole room, and their play plays it again.
- **Continue where they left off.** The room carries on without them. When they play again, they pick up where they paused, behind everyone else. The line in their player offers **Catch up**.
- **Snap to present.** The room carries on without them. When they play again, they jump to where the host is.
- **Only the host pauses.** Guests' pause button is grayed out.
- **Ask the host.** The default. A guest's pause or play asks the host in the chat, and the host's **Yes** does it for everyone.

#### When someone skips

![watchparty-skip](images/watchparty-skip.png)

- **Move everyone.** A guest who skips moves everyone with them. Only here can you also turn on **Guests can change the speed**, so a guest's speed applies to everyone.
- **Watch on their own.** The guest moves alone and watches on their own, ahead or behind, until they tap **Catch up**. Changing their speed does the same.
- **Only the host skips.** Guests can't skip or change the speed. Their progress bar and skip buttons are grayed out.
- **Ask the host.** The default. A guest's skip, or speed change, asks the host in the chat, and the host's **Yes** does it for everyone.

#### While someone is loading

![watchparty-loading](images/watchparty-loading.png)

- **Pause for everyone.** The default. The room waits until everyone has loaded, so everyone stays at the same moment. It waits at most as long as **Wait for at most** says. The host can stop waiting sooner with **Don't wait**.
- **Keep up with the room.** The room carries on. The guest's player keeps loading further ahead, at the host's time. Not good for slow connections: their player can keep loading without ever catching up.
- **Continue normally.** The room carries on. The guest carries on from where they stopped, behind everyone else.

## In the player

The player follows the room. Guests' players open what the host plays by themselves, and follow the host's play, pause, skips and speed.

![watchparty-player](images/watchparty-player.png)

1. **The room's line.** Shown above the video only when you're out of step with the room. The video moves down to make room for it.
   - **Waiting for Maria to load…:** the room is paused for someone. The host can tap **Don't wait**.
   - **Everyone is waiting for you to load…**
   - **On your own · 0:12 behind the room:** you paused or skipped on your own. Tap **Catch up** to go back to the host's time.
   - **Waiting for the room to catch up…:** you're ahead, and wait for the room to reach you.
   - **Reconnecting to the room…**
2. **Progress bar.** Grayed out when guests can't skip. You can still hover over it to see times and chapters.
3. **Speed.** Grayed out when guests have no say in the speed.
4. **Skip back and forward.** Grayed out when guests can't skip.
5. **Play and pause.** Grayed out when only the host pauses. With **Ask the host**, it asks instead.
6. **Chat.** Opens the room's chat over the video. Only there while chat is on.

Guests don't get **Sources**, **Episodes** or **Next episode**: the host decides what plays. A guest who tries to pick a source is asked to leave the room first.

### Chatting over the video

![watchparty-player-chat](images/watchparty-player-chat.png)

1. **Messages.** The newest at the bottom. Older ones fade out at the top. Scroll up for more.
2. **A request.** The host answers it right here with **Yes**, or **Let in** and **Deny**.
3. **Close.** Back to the video.
4. **Message the room.** Sending a message closes the chat, and your message shows over the video.

> [!TIP]
> While the chat is closed, new messages show at the bottom right for a few seconds. Requests for the host stay for 20 seconds.

## Chat

The chat is the room's page. Open it from **Settings → Watch party**, or by tapping the line at the top.

![watchparty-chat](images/watchparty-chat.png)

1. **Room settings.** The room's details, members and rules. See [Settings](#settings).
2. **Room notes.** Who joined, left or was removed.
3. **Someone else's message,** under their name.
4. **Your own messages,** on the right.
5. **Someone waiting to join.** Only the host sees it. **Let in** or **Deny**.
6. **A request.** A guest asks to pause, play, skip to a time, or change the speed. The host's **Yes** does it for everyone. To say no, just don't tap it.
7. **A suggestion.** See [Suggestions](#suggestions).
8. **Room actions.** What guests did to the room, when the room lets them play, pause, skip or change the speed.
9. **Message the room.** One line, up to 225 characters. In slow mode, it counts down until you can send again.

Guests see **Hosted by Dimitris** at the top instead of **Watch party**.

### For the host

- **Remove someone.** Tap their name above a message, then **Remove** or **Ban**.
- **Delete a message.** Long-press it, then **Delete**. It's removed for everyone.

## Suggestions

Guests don't choose what plays, but they can suggest it.

![watchparty-suggest](images/watchparty-suggest.png)

1. **Suggest.** On a title's page, a guest's **Play** button becomes **Suggest**. In the player, the **Next episode** card suggests the next episode instead.
2. **The suggestion in the host's chat.** Tap it to open the title's page. With **Polls** on, guests can **Vote** for it, and the chat shows how many did.
3. **Yes.** The host's **Yes** opens it the same way as pressing **Play**. The host picks the source, and it plays for everyone.

When suggestions are off, the button says **Suggestions are off**.

> [!NOTE]
> Tapping a suggestion opens its page only in the chat page, not over the video, where a stray tap is easy.

## What guests watch

Guests' players open what the host plays. What they actually open depends on the kind of source.

![watchparty-sources](images/watchparty-sources.png)

- **Torrent.** Guests stream the same torrent. Each one downloads it and shares it, like you do. See [[Torrents]].
- **Debrid link.** Guests stream the torrent behind it themselves, so your debrid account isn't shared.
- **Other link.** For a source without a torrent behind it, each guest finds a source of their own for the same title in their addons, the same release first when there is one.
- **Any link, with Share my stream links on.** Guests open the exact link you play.

> [!CAUTION]
> **Share my stream links** shares your debrid links too. A debrid link belongs to your account: every guest would stream through it, which debrid services forbid in their terms of service, and which can get your account limited or banned. A link can also carry your account's access key, which guests could keep and use. Only turn it on for people you fully trust, at your own risk.
