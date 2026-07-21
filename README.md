# AppMixer Cast Receiver

The Google Cast custom receiver page for [AppMixer](https://github.com/mac-user-in-distress/App-Mixer),
served via GitHub Pages so the Cast device always has a stable URL to load.

- **Live page:** https://mac-user-in-distress.github.io/appmixer-cast-receiver/receiver.html
- **Cast app ID:** `76DF37DF`

## Why this repo exists

The receiver page is a static file the Cast device fetches once at launch. It previously came
from a tiny HTTP server on the Mac, which meant the URL registered in the Cast Developer Console
was baked to the Mac's LAN IP — and broke every time DHCP handed out a different one.

The page never talks back to the Mac over HTTP. Signalling rides the Cast custom namespace
`urn:x-cast:com.olli.appmixer`, and audio rides a WebRTC data channel. So hosting it off-machine
costs nothing and makes the console URL permanent.

## Don't edit `receiver.html` here

It is generated. The authoritative copy is the Swift string literal
`CastReceiverServer.receiverHTML` in the AppMixer repo, which the Mac still serves locally as a
development fallback. Regenerate with:

```bash
cd ../AppMixer
./scripts/export-receiver.sh ../appmixer-cast-receiver/receiver.html
```

then commit and push here. Pages redeploys in about a minute.
