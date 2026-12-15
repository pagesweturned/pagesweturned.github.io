# Display photos

Settings are in `site-config.json` at the root of the repo:

- `photos`: files in this folder, in the order a click moves through them
- `defaultPhoto`: the photo shown when the page loads
- `photoSwitch`: `true` lets visitors click the photo to see the next one; `false` always shows `defaultPhoto`

To add a photo, put it in this folder and add its file name to `photos`.
Portrait shots cropped to 4:5 (about 720 x 900) look best; other shapes are cropped to the center.
