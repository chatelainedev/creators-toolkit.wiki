# RP Archiver Guide


## Getting Started
RP Archiver transforms your roleplay text into beautiful, organized HTML files. Use the sidebar categories to fill out information about your story, then paste your roleplay text to generate a complete story file.

### Story Information
Fill out the Story Title and Subtitle for display in the banner. Description, Pairing, Date, and Status appear in the info section and are optional. The Universe Name creates the folder structure - if you want to import into **Lore Codex**, use the same name as your Lore Codex project folder.

Multiple stories can share the same Universe, which means they'll use the same CSS styling.

#### Characters
Add characters and assign colors to style their names in multi-person roleplays. If your story isn't a roleplay or doesn't use character names, check "No character names" to disable this feature.

**Important formatting**: Your text must follow this pattern:
Character Name 1: "Some dialogue" and narration.
Character Name 2: Response and more text.

#### Story Structure
Split long stories into parts with collapsible headers and a table of contents. Enable "Use manual parts" and add **&&&PART&&&** tags in your text to mark divisions.

For single-part stories with a custom name, add the part but don't check the manual parts box. For no parts at all, check "Single story".

#### Media & Design
Customize the visual appearance of your story with banners, images, and themes.

#### Banner
Design your story's header area. Import banner images to save them in "roleplays/universename/images". Choose banner size, toggle title/subtitle display, and customize colors and font sizes for optimal appearance."

#### Images & Background
Add story-related images for a gallery beneath the info section. Set a background image with adjustable opacity and blur. All images save to "roleplays/universename/images".

Choose a CSS theme to determine your HTML appearance - all stories in the same Universe share one CSS file.

#### Soundtrack
Create playlists by linking to music (YouTube, etc.). Songs appear in a collapsible modal in the generated HTML in the order you add them. Use section headers to organize related tracks.

#### Navigation Links
Customize the top navigation bar of your HTML. For Lore Codex integration, use "../info.html" (or whatever you've named your project HTML file) as the homepage link when your story is in "sites/projectName/roleplays" folder. Regular URLs also work.

### Formatting Text
Learn how to properly format your content for best results.

#### Roleplay Text
Paste your raw roleplay text here. Supports markdown: **bold**, *italic*, and dividers (---). 

**Required format for character names and parts**:
Character 1: "Dialogue," and narration.
Character 2: Response text.
&&&PART&&&
Character 2: Continue story here...

Use the same character names in both the Characters section and your text.

#### Comments
Add author or reader comments for reference. Use section headings to organize comment groups.\n\n**Format comments like this**:
comment: A comment goes here
comment: Multiple comments can be in one block

### Saving & Loading
Generate your story file and manage existing projects.

#### Export Your Story
Click **Create** to create your story file. Preview the HTML, then copy or save it. Save creates folders: "userID/roleplays/universeName/" with an images folder for your assets.

The generated HTML includes all your content, styling, and interactive features.

#### Loading Stories
Edit existing stories using the dropdowns in the top navigation. Select your Universe and Story, then click import to populate RP Archiver's fields with existing information.

If image files aren't found, you can safely delete placeholders and re-import them manually from your computer or the "roleplays/universeName/images" folder.

### Tips & Best Practices
Maximize your RP Archiver experience with these suggestions.

#### Organization Tips
Keep your Universe names consistent across projects. Use descriptive story titles and update dates/status regularly for ongoing stories. Group related stories under the same Universe to maintain consistent styling.

#### Formatting Best Practices 
Be consistent with character name spelling and capitalization. Use meaningful part names for long stories. Test your formatting by generating and previewing before final save.

Remember that **&&&PART&&&** must be on its own line to work properly.

#### Lore Codex Integration
To link with Lore Codex projects, use identical Universe and Project names. Save your story files, then use the Lore Codex Storylines import feature to automatically detect and import your RP Archiver files.

This creates seamless integration between your worldbuilding and storytelling tools.