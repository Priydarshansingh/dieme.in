# Dieme extensions

Extensions are `.dcast` files that add features to the Dieme app. They run on your phone.

| Extension | What it does | File |
| --- | --- | --- |
| YouTube Video Downloader | Downloads stream video and audio at up to 4K, so clips are cut from the best copy | [com.digicast.ext.youtubedl.dcast](../extensions/com.digicast.ext.youtubedl.dcast) |
| FFmpeg Video Trimmer | Cuts clips frame-accurately without re-encoding, and exports MP4 | [com.digicast.ext.ffmpeg.dcast](../extensions/com.digicast.ext.ffmpeg.dcast) |
| Clip Engine | The downloader and the trimmer in one package | [com.digicast.ext.clipengine.dcast](../extensions/com.digicast.ext.clipengine.dcast) |
| DG Images | Image tools used by Thumbnail Studio | [com.digicast.ext.dgimages.dcast](../extensions/com.digicast.ext.dgimages.dcast) |

The list the app reads is [extensions.json](../extensions.json).

## Install from the app

Open Dieme, go to Settings → Extensions and tap Install next to the one you want.

## Install from a file

1. Download the `.dcast` file from the table above or from [Releases](https://github.com/Priydarshansingh/dieme.in/releases).
2. Open it from your file manager or browser. Dieme opens and adds the extension.

To remove one, go to Settings → Extensions and tap Remove.
