# Display photos

Settings are in `site-config.json` at the root of the repo:

- `photos`: files in this folder, in the order a click moves through them (the first photo for the current mode always leads)
- `defaultPhoto`: the photo shown when the page loads
- `darkPhoto`: the photo shown first in dark mode
- `photoSwitch`: `true` lets visitors click the photo to see the next one; `false` keeps the first photo
- `darkMode`: `true` shows the light/dark button; `false` keeps the site light for everyone

To add a photo, put it in this folder and add its file name to `photos`.
Portrait shots cropped to 3:4 (about 810 x 1080) look best; other shapes are cropped to the center.
