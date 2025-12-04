# Instant Alt-Tab Window

By default, there is a slight delay (80-90 ms) between activating the window switching shortcut
and the appearance of the tabbox window. This was done intentionally for cases when the user
knows exactly which window they are switching to and presses the shortcut quickly.
Displaying the tabbox window every time in such cases can be annoying.

In any case, this can be disabled. No reboot is required.


```bash
kwriteconfig6 --file ~/.config/kwinrc --group TabBox --key DelayTime 0
qdbus6 org.kde.KWin /KWin reconfigure
```

### Sources

- [Zren's post](https://www.reddit.com/r/kde/comments/fm8exz/comment/jxzbhtj/)
- [Nate's post](https://www.reddit.com/r/kde/comments/6xsoau/comment/dmidxib/)
