# Channel Zero

Your YouTube subscriptions, playing nonstop like a TV channel. Nothing else. Open the page and the newest uploads from the channels you follow start playing, newest first. There are no recommendations and no Shorts.

## What it does

- **Plays on its own.** Opening the page starts the newest unwatched upload. It starts muted because browsers block sound until you tap. Tap once for sound.
- **Picks up where you left off.** It resumes the video you were last in, at the spot you stopped.
- **Updates itself.** Every 30 minutes it checks your channels. New uploads move to the front of the line with a "New" tag.
- **Next and Back.** Use the buttons, or the right and left arrow keys. Next marks a video as seen so it won't come back.
- **Guide.** The side list shows Now playing, Continue watching, Up next and Already seen. Tap any video to play it.
- **Search.** Searches new videos and everything you've watched before.
- **Channel groups.** Make groups like "AI" or "Music gear" and switch between them with the buttons at the top of the guide.
- **Shuffle or newest first**, a length limit that skips long videos and livestreams, and a "glimpse" mode that plays only the first 1 to 5 minutes of each video.
- **Hide a channel** without unsubscribing.
- **Unsubscribe** from a channel while it plays, or tick several at once under Settings → Clean up subscriptions. You can narrow the list to one group first. Each unsubscribe costs 50 units of the daily API limit.
- **Syncs between devices.** Your watch history and your spot in each video are saved in a private app folder in your own Google Drive, so your computer and phone stay in step.

It uses YouTube's official embedded player, so YouTube's rules apply and any ads still play.

## One-time setup (about 10 minutes)

Each person who uses this makes their own free Google keys. That way nobody shares a usage limit.

1. Go to [Google Cloud Console](https://console.cloud.google.com/) and create a new project, for example "Channel Zero".
2. Under **APIs & Services → Library**, turn on **YouTube Data API v3** and **Google Drive API**.
3. Open **Google Auth Platform** (it may be labeled **OAuth consent screen**). Set it up as **External**, give it a name, and add your own Google account as a **test user**.
4. Under **Clients** (or **Credentials → Create credentials → OAuth client ID**), create a **Web application** client. Under **Authorized JavaScript origins**, add your page's address, for example `https://yourname.github.io`.
5. Copy the client ID and paste it into the page under **Settings → Setup**. You can also put it in the `CONFIG` line at the top of `index.html` so every device already has it.
6. *Optional:* create an **API key** too, and restrict it to the YouTube Data API and your page's address. With a key, the list keeps updating even after your Google login runs out. Without one, the page just asks you to log in again.
7. Open the page and tap **Log in with Google**. Google will warn that the app isn't verified, because you made it yourself. Continue, and allow access to your YouTube account (needed to read and unsubscribe) and to the app's own Google Drive folder (needed for sync).

## Hosting

Turn on **GitHub Pages** for this repository: Settings → Pages → deploy from the `main` branch. The page will be at `https://<your-username>.github.io/<repo-name>/`.

## Notes

- A Google login lasts about an hour. When it runs out, the page keeps playing what it already loaded. A **Log in with Google** button appears when it needs you to refresh the list or sync.
- The free YouTube API limit is 10,000 units a day. Each check costs about 1 unit per channel. With 150 channels, checking every 30 minutes around the clock comes to about 7,500 units a day. That's under the limit, but with 200 or more channels, check less often.
