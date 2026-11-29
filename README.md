# playstore_security

Privacy policies for Ashutosh Ranjan's Google Play apps.

| App | Package | Policy |
|---|---|---|
| MusicVision | `com.ashutoshranjan.musicvision` | [`musicvision/privacy-policy.md`](musicvision/privacy-policy.md) ([HTML page](musicvision/privacy-policy.html)) |

Contact: arj.nuz@gmail.com

## Public URL for Google Play

With GitHub Pages enabled (Settings > Pages > Deploy from a branch > `main`, folder `/ (root)`), the MusicVision
policy is served at:

https://asranjan007.github.io/playstore_security/musicvision/privacy-policy.html

Paste that URL into Play Console > Policy and programs > App content > Privacy policy.

## MusicVision song links

`musicvision/song.html` is the landing page for shared song cards:
https://asranjan007.github.io/playstore_security/musicvision/song.html#<payload>

The payload (title, raga or scale, key, tempo, notes) is in the URL fragment, so it is never sent to the server.
The page decodes it in the browser, shows the swaras and links to the app (`intent://` on Android,
`musicvision://` on iPhone). No cookies, no analytics.
