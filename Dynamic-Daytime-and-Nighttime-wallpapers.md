# Dynamic Wallpapers

You may have noticed that the default wallpaper (and some other built-in wallpapers) change when you switch between light and dark themes. This is a common feature across operating systems, but did you know you can create your own dynamic wallpapers too?

## Creating Dynamic Wallpapers

[Source](https://www.reddit.com/r/kde/comments/1ohsvov/comment/nlqwax8)

First, create the required folder structure:

```bash
mkdir -p ~/.local/share/wallpapers/*my_wallpaper*/contents/{images,images_dark}
```

Replace `*my_wallpaper*` with the name you want to use for your wallpaper folder.

Copy your daytime image into the `images` directory and your nighttime image into `images_dark`. Rename each file to match its exact resolution, as shown below:

```text
contents/
├── images/
│   └── 1920x1080.png
└── images_dark/
    └── 1920x1080.png
```

To check an image's resolution, right-click it (or press `Alt` + `Return`) and open the **Details** tab.

You can add multiple image pairs, provided that each image has a corresponding version for the other theme.

Next, create or open the `metadata.json` file in the root of your wallpaper folder using your preferred text editor.

```json
{
    "KPackageStructure": "Plasma/Wallpaper",
    "KPlugin": {
        "Id": "*wallpaper_id*",
        "Name": "*Pretty Name*"
    }
}
```

Note that `*wallpaper_id*` must match the wallpaper folder name. 
This is a minimal valid `metadata.json` file. You can add more metadata fields if needed:

```json
{
    "KPackageStructure": "Plasma/Wallpaper",
    "KPlugin": {
        "Id": "mountain-day-night",
        "Name": "Mountain Day & Night",
        "Description": "A landscape that adapts to light and dark themes",
        "Authors": [
            {
                "Name": "You",
                "Email": "you@example.com"
            }
        ],
        "License": "CC-BY-SA-4.0",
        "Version": "1.0",
        "Website": "https://example.com"
    },
    "X-KDE-PlasmaImageWallpaper-AccentColor": {
        "Light": "#D8A46A",
        "Dark": "#719BCB"
    }
}
```

Fill in the relevant metadata, then open the wallpaper selector. Your new dynamic wallpaper should appear in the list.

If it does not appear, try restarting Plasma by opening a terminal and running:

```bash
exec setsid -f plasmashell --replace
```

If the wallpaper still does not appear, check that `metadata.json` is valid and that all files are in the correct locations.
