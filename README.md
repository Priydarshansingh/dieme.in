# Dieme

Dieme is an Android app for YouTube live streamers. Your chat marks the best moments while you stream, and after the stream Dieme cuts those moments into clips on your phone and helps you make the thumbnail.

Website: [dieme.in](https://www.dieme.in)

![Dieme website](screenshots/web-home.png)

## Download

| App | File |
| --- | --- |
| Dieme (the main app) | [dieme-app-latest.apk](https://raw.githubusercontent.com/Priydarshansingh/dieme.in/main/download/dieme-app-latest.apk) |
| DG Images (optional image engine) | [dg-images-latest.apk](https://raw.githubusercontent.com/Priydarshansingh/dieme.in/main/download/dg-images-latest.apk) |
| Both apps in one zip | [dieme-suite-complete.zip](https://raw.githubusercontent.com/Priydarshansingh/dieme.in/main/download/dieme-suite-complete.zip) |

The current version is in [version.json](version.json). Older versions are on the [Releases](https://github.com/Priydarshansingh/dieme.in/releases) page.

Dieme needs Android 8.0 or newer.

## Install

1. Open the APK on your phone. Android asks to allow installs from your browser or file manager; allow it for that app only.
2. Open Dieme and sign in. New here? Tap Create Account on Dieme Web to sign up with Google, or watch a short ad for a free 24-hour pass.

## The app

<p>
  <img src="screenshots/app-home.png" width="200" alt="Home: views chart for your channel">
  <img src="screenshots/app-home-studios.png" width="200" alt="Home: monthly figures and Thumbnail Studio">
  <img src="screenshots/app-streams.png" width="200" alt="Streams list with search and filters">
  <img src="screenshots/app-clips.png" width="200" alt="Clips list">
  <img src="screenshots/app-thumbnail-studio.png" width="200" alt="Thumbnail Studio">
</p>

These screens are from the next update, which has the new black design. Version 1.2.26 looks different but works the same way.

- **Home** shows your channel's views for the last 7, 30 or 90 days, and how many streams, clips and comments you had this month.
- **Streams** lists every broadcast on your channel. Open one to see its timeline with every marked moment.
- **Clips** holds the clips you've cut. Ready clips have a Share button.
- **Thumbnail Studio** makes and edits thumbnails with AI. You can also ask it questions, like which of two titles is stronger.

## First stream

1. **Connect your channel.** Settings → YouTube channel → Connect YouTube. Your streams, chat and views start syncing.
2. **Add the clip command to your chat.** Settings → Nightbot command → Copy. Paste it once into your stream chat while Nightbot is a moderator. After that, anyone in chat can type `!clip` to mark a moment.
3. **Go live.** Open the stream in Dieme and tap Capture chat to record chat while you stream.

## After the stream

- **Moments.** Open the stream from the Streams tab. Every `!clip` shows as a tick on the timeline. Tap a tick to jump there, or tap Add moment to mark one yourself.
- **Clips.** Open a moment and tap Download & Render Clip. The clip is cut on your phone, so nothing is uploaded anywhere. It then shows in the Clips tab.
- **Thumbnails.** Home → Thumbnail Studio. Paste the stream's YouTube link to edit its thumbnail, or describe the one you want.

## Getting more clips out of every stream

You can't watch a four-hour VOD back every night. The idea behind Dieme is that your viewers already know when something good happened, and they say so in chat. `!clip` turns that into a timestamp you can find later.

Some things that work:

- Tell chat about `!clip` at the start of the stream and pin it. Viewers use it far more once they know it exists. Your mods are usually the most reliable clippers.
- After the stream, look for places where several ticks sit close together. When three people clip the same 20 seconds, that's your Short.
- Cut while the stream is fresh. A Short posted the same night pulls people into the VOD while it's still new, and the clip is already on your phone, ready to share.
- Keep Shorts between 20 and 60 seconds. Start right before the moment, not a minute earlier.
- If you work with an editor, add them under Settings → Team. They see the same moments and can do the cutting.
- Make the VOD thumbnail from the best clipped moment. Paste the link into Thumbnail Studio and describe the change you want.

Who it's for:

- **Gaming streamers.** Clutch plays, funny deaths and rage moments get clipped by chat as they happen.
- **Podcasts and talk streams.** A strong opinion or a good story is easy to miss on rewatch. A `!clip` from a viewer puts a mark right on it.
- **Just Chatting and IRL.** Long streams with a few great minutes. The timeline shows you where those minutes are.
- **Creators with an editor or clipping team.** Everyone works from the same list of moments instead of scrubbing the VOD.

## Plans

New accounts can watch a short ad for a free 24-hour pass. Paid passes start at ₹29 for the first month. See [dieme.in/#pricing](https://www.dieme.in/#pricing) for all plans.

![Plans on dieme.in](screenshots/web-pricing.png)

## Extensions

Extensions add features to the app, such as higher-quality stream downloads and lossless trimming. Install them in the app under Settings → Extensions. The files are also in the [extensions](extensions/) folder, and [docs/extensions.md](docs/extensions.md) explains each one.

## Updates

Dieme checks for new versions itself. To check by hand, open Settings → App → Check for updates.

## Help

Website: [dieme.in](https://www.dieme.in) · Privacy policy: [dieme.in/privacy](https://www.dieme.in/privacy)

This repository only holds the app downloads, extensions and this guide. The app's source code is not public.
