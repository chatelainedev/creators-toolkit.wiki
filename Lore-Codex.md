# Lore Codex Guide

## Getting Started
When you first open Lore Codex, you’ll see a blank project. From here, you can either begin fresh or load an existing project to continue editing.

## Projects & Info
Here you can set up the key details of your project. The World Title becomes your site’s name in the generated HTML, and you may also choose to display it on the banner. Both the title and subtitle can be customized for font, color, and placement. You can upload a banner image, select which premade pages to include, and create custom navigation buttons.

The Overview settings define the first tab shown in your generated site. You can style the Overview container with either a background color or an image (images override colors). You can also add links to the top of the Overview page for quick access.

## Custom Link Buttons
Custom Navigation Links and Overview Links support both external URLs and internal project references. For example, "#characters" directs to the Characters page, and custom pages follow the same format (e.g., "#pagename"). You can also use Global Tags with the syntax "#filter:tagname".

**Pre-built Page Tags**:
"#characters"
"#world"
"#storylines"
"#plans"
"#playlists"


## Image Upload
Images can be added by entering a URL, manually typing the file path within your project folder, or using the import button to copy an image from your system and automatically insert the correct path. The input field is fully editable at any time, but if you manually change a path, you’ll need to place the image file in the corresponding folder yourself. Imported images are not deleted automatically if their paths are removed.

## Loading Projects
After saving a project to your "sites" folder, you can reload it from the dropdown menu at the top of the screen. Clicking the load button will restore all settings. Changes won’t be saved unless you save again to the "sites" folder. When loading, Lore Codex parses the HTML file and imports your data so you can continue editing and regenerating.

## Lore Codex Tabs

### Content
This is where you add and organize information about your project. Content is grouped into categories, which appear as separate pages in the generated HTML.

#### Characters
These function as character profiles on the Characters page. You can upload an avatar, fill out details, and include images in their Gallery.

#### Storylines
This section is designed for documenting stories. You can use it for short stories, long-form works, roleplays, or anything else, since it supports both external URLs and internal file paths. Selecting the **Project File** option lets you pull in existing documents from your "RP Archiver" folder that match the current project name, automatically importing the text and related images.

If you enter a word count, a total word count will be displayed on the Storylines page. Storylines can be categorized as Roleplays or Solos, and organized into Sections, which act as headers grouping related Storylines. In the generated site, Storylines are first sorted by section, then by the order they appear in Lore Codex.

#### Plans
Plans allow you to outline events, whether current or future. Information is organized into Arcs and Sub-Arcs, each with assigned events. In the generated site, Plans are displayed in both Card view and Timeline view.

Any images attached to events will appear in the Timeline view.

#### Playlists
This section displays your Spotify playlists on the Playlists page of the generated site.

#### Worldbuilding
All other categories are considered “items” and populate the World page of the generated site. Items appear under the category they were created in, displayed in the same order you arranged them within Lore Codex.

### Appearance
You can fully customize the look of your generated site. Color schemes determine where and how colors are applied, while font sets control typography. These options are mix-and-match and can be changed at any time—simply regenerate your site to preview the new design."

### Custom Pages
(Coming soon)"

### Export
When your project is ready, the Export tab creates the HTML for your site. It provides both an HTML preview and a visual preview (without images). You can either download the HTML directly or save it to your "sites" folder. Files are saved in "sites/projectname", which is created automatically if it doesn’t already exist. Each generation produces a fresh version of your site.

## Tags
Lore Codex supports several types of tags with special syntax options:

**Filter tags** are standard and allow for basic filtering.

**Global tags** use an exclamation point prefix (e.g., "!tagname") to hide the tag from the generated site's filter list. Global tags can still be used with custom link buttons to pre-filter specific pages, e.g. "#filter:tagname".

**Color tags** use parentheses to customize tag appearance: "tagname(#fc1808)" sets the background color, while "tagname(#bg #text #hover)" sets the background, text, and hover/selected colors. Color syntax can be combined with global tags, e.g. "!tagname(#fc1808)".

**Character tags** added in Plans modals indicate which characters are involved in certain events or arcs.

## Rename
By right-clicking the project dropdown you can **Rename** your project's sites folder, or the generated HTML file. Renaming your project will create a whole new folder with all of your files in it.

## Quick Access
Quick Access buttons streamline loading and generating.

If you’ve previously loaded a project, right-clicking the project dropdown lets you **Quick Load** your last project. Once a project is open, right-clicking the Export tab allows you to **Quick Generate and Save** without visiting the Export tab directly. After using Quick Gen, you can also **Quick Open**, which launches your project in a new tab for immediate viewing.

**Color pickers** also have a form of quick access: by double-clicking them, you can copy the current color's HEX code to the clipboard; right click shows an input field where you can directly paste or type a HEX code.