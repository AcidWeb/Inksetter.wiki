## Metadata

By default KOReader don't know how to parse `ComicInfo.xml` embeded in Inksetter output.  
Third-party plugin is required: [comicmeta.koplugin](https://github.com/KORComic/comicmeta.koplugin)

## OPDS-PSE
The built-in OPDS-PSE reader is mediocre. I recommend using: [Meguru](https://github.com/Craftwork2720/meguru)  
Using it requires a configuration similar to that of the default KOReader reader. See below.

## Reader Settings

To properly read CBZ files created by Inksetter in KOReader, two conditions must be met:

* The entire screen must be available for the content.

* KOReader must not process or resize the loaded images in any way.

This requires a specific configuration of the reader:

* The status bar must be hidden. You can do this by clicking on it several times until it hides.

* The bottom of the configuration menu must be set as follows:

**Page Crop** - none

<img width="636" height="259" src="https://github.com/user-attachments/assets/d323f024-1d33-4d86-8eda-91aefead17cb" />

**Margin** - 0  

<img width="393" height="453" src="https://github.com/user-attachments/assets/4fa5b3ce-5e99-4d3b-8fe1-c56a26019262" />

**Fit** - width

<img width="636" height="261" src="https://github.com/user-attachments/assets/466a3b65-dec3-4d20-bf6d-4b8114e749e9" />

**View Mode** - page

<img width="636" height="316" src="https://github.com/user-attachments/assets/ebc19f7a-82f6-4d80-ac7a-5b5e0f218d4f" />

**Dithering** - On color devices with a Kaleido 3 screen it **must** be ON. On other devices, it should be OFF.

<img width="636" height="473" src="https://github.com/user-attachments/assets/7c3bf02b-03c6-4ea8-9229-a0910b5af367" />

### Refresh rate

Often (especially with color content), the screen needs to refresh on every page turn to eliminate ghosting. Newer KOReader releases do that by default. In older versions, it can be configured in the top menu: `Gear icon -> Screen -> E-ink settings -> Full refresh rate -> Every page.`

Alternatively, if changing this setting globally is not desirable, a specific gesture that triggers a page turn with a full refresh can be set.

### Persistent configuration

However, these settings are saved per book, and constantly having to remember them can be inconvenient. I therefore recommend creating a directory to store the entire context created by Inksetter so that you can set default settings for the entire directory.

For example, a `manga` directory can be created at the root of the Kindle storage, and the file `koreader/settings/directory_defaults.lua` can be used to set the default options for the entire directory:
```lua
return {--do NOT change this line

 --HELP:
 -- You can override default settings for documents per directory in this file.
 -- The directories must be under the home folder.
 -- You can find settings to change in the metadata.lua in the .sdr folder.
 -- The path must start with "/" (absolute path).
 -- The path must not end with a "/" it must end with the folder name.

 -- syntax:

 --   ["path/to/folder"] = {
 --         ["setting_to_override"] = value,
 --    },

 -- examples:

 --[[
    ["/mnt/us/documents/hebrew"] = {
        ["inverse_reading_order"] = true
        ["invert_ui_layout"] = true
    },
    ["/mnt/onboard/smalltext"] = {
        ["copt_font_size"] = 34,
        ["copt_line_spacing"] = 130,
    },
    ["/sdcard/Books/smalltext"] = {
        ["copt_font_size"] = 34,
        ["copt_line_spacing"] = 130,
    },
--]]

 -- comment out line ("--" at line start) to disable


 -- ADD YOUR DEFAULTS HERE:
    ["/mnt/us/manga"] = {
        ["inverse_reading_order"] = true, -- Enable RTL reading mode by default
        ["kopt_page_scroll"] = 0,
        ["kopt_trim_page"] = 3,
        ["kopt_page_margin"] = 0,
        ["kopt_zoom_mode_type"] = 1,
        ["kopt_hw_dithering"] = 0 -- Change to 1 on color device
    },
}--do NOT change this line
```