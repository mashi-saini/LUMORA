# Troubleshooting

## RC2 does not start or reports a missing DLL

1. Check the [ZIP checksum](RELEASE_RC2.md) before opening the app.
2. Right-click the original ZIP, choose **Extract All** and select a new folder.
3. Open the extracted folder and check that `LUMORA.exe` and `_internal` are together. Keep all the files inside `_internal`.
4. Run `LUMORA.exe` from that folder. To start it from the desktop, create a shortcut to the executable.

If the issue persists, [report the error](https://github.com/mashi-saini/LUMORA/issues/new?template=bug_report.md) with your Windows version and the exact message. Remove personal information from screenshots and file paths.

## Music not detected

Restart the media player and LUMORA.
Ensure music is actively playing.

## Lyrics unavailable

Check your internet connection.
Try another track.

## Lyrics timing issues

Synchronization may vary depending on the track and media source.

## Audio visualization not working

Check your default Windows audio output device.
Restart LUMORA after changing audio devices.

## Desktop lyrics missing

Press F8 to restore desktop lyrics.
