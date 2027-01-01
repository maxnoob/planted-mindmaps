# Planted Mindmaps - edit PlantUML mindmaps visually

A visual editor for PlantUML mindmaps that runs entirely in the browser. You can download index.html, open it with your browser and use the editor with no setup and no internet connection.

- **Import** PlantUML mindmap code, a FreeMind / Freeplane `.mm` file, an Xmind `.xmind` file, or an openEHR archetype as `.adl` or as the `.mm` file from the Clinical Knowledge Manager (paste it, choose a file, or drop a file on the window).
- **Edit** the map visually: add, rename, delete, collapse and drag nodes.
- **Export** the map as PlantUML code (copy it, or save it as a `.puml` file) or as a PNG or SVG image.

Optionally, a shared style file fixes how nodes look, and the editor only decides which style each node gets (see *Style sets*).

Your map is saved automatically in your browser (localStorage). It never leaves your computer, not even when you create an image (see Privacy).

The *Info* button in the editor shows a short version of this page.

## Why it exists

This project was created for the lack of visual editors for PlantUML mindmaps. It lets you work visually and generate the code from your mindmaps. PlantUML is a widely used tool for drawing diagrams with code mostly for software development. Since its simple code, it can be easily stored and versioned. This makes it a great tool to be used in software implementation guides for specifications like FHIR and openEHR. The visualization of attributes of those specifications is often done with mindmaps.

For the purpose of working specifically with openEHR the editor has some distinct features, like the handling of files in the adl (archetype definition language) format.

Nevertheless this editor is designed to work generally with PlantUML mindmaps.

## Working with the map

| Action | Mouse | Keyboard |
|---|---|---|
| Select a node | click | arrow keys |
| Add a child | **+** button next to the selected node, or *+ Child* | `Tab` |
| Add a sibling | *+ Sibling* | `Enter` |
| Edit text | double-click, or type directly | `F2` |
| New line inside a node | | `Shift+Enter` while editing |
| Delete a node (with its children) | *Delete* | `Del` / `Backspace` |
| Collapse a node, or show its next level | *Collapse* / *Expand*, or the blue counter badge | `Space` |
| Show or hide one level | **−** / **+** next to *Map: level …* | `Shift+↑` / `Shift+↓` |
| Show all levels | *Expand all* | |
| Move a node | drag it onto another node | `Alt+↑` / `Alt+↓` among siblings |
| Undo / redo | *Undo* / *Redo* | `Ctrl+Z` / `Ctrl+Y` (`Cmd` on Mac) |
| Move the map | drag the background, or scroll / swipe with two fingers | |
| Zoom | pinch on the trackpad or touch screen, `Ctrl`/`Cmd`+scroll, or the magnifier buttons at the bottom right | `Ctrl`/`Cmd` + `+` / `−` |
| Back to 100 % | click the percentage between the magnifiers | |
| Fit the whole map | the frame button at the bottom right | `Ctrl`/`Cmd` + `0` |

**Exploring a big map:** the level buttons work on the whole map, or on one branch if you select it (the text between the buttons shows which). *Expand* and the blue badges always open one level at a time. Collapsing only changes what the editor shows: exported code always contains all nodes.

**New nodes:** a new node is selected at once. Start typing its name right away, or enter its name, comment and style in the side panel, in any order. A new node with nothing entered disappears when you go on with something else.

**Replacing a changed map:** if the current map has changes you have not exported, *Import* and *New* ask before they replace it.

**Dragging:** drop on the middle of a node to make the dragged node its child, or on its upper or lower edge to place it before or after it. On the central topic, the side you drop on (left or right) decides the side of the branch. PlantUML lays mindmaps out automatically, so nodes cannot be placed freely: dragging changes the structure, not a position.

**Side panel:** click a heading (*Style set*, *Selected node*, *Comment*, *Generate Code*) to collapse or expand it; the editor remembers this. *Selected node* contains text, colour (`[#Orange]`, `[#FFBBCC]`), style classes (`<<name>>`), boxless nodes (`_`), the side of first-level branches, and move up/down.

## Comments

Every node can have a comment: select the node and write in *Comment* on the right. An orange dot marks nodes with a comment; point at a node to read it, or click the dot to edit it.

In the PlantUML code, a comment is written as `'` lines above its node. PlantUML ignores these lines, so comments never appear in the image:

```
' Peak arterial pressure during the heart cycle.
* Systolic
```

Comments from imported PlantUML code are read the same way. A long comment on the central topic is written below the map. Untick *Include comments* to export without them; lines that mention a licence or copyright are always kept.

## openEHR archetypes (.adl)

**Import** reads archetypes in ADL 1.4, the format of the openEHR Clinical Knowledge Manager (CKM), and lays them out like the CKM's own mindmaps. This works for your own drafts too. An ADL file holds all translations, so you choose the language when you import.

The nodes look as described in the next section. Compared with the `.mm` file from the CKM, terminology codes such as LOINC appear without their names, because the archetype holds only the codes.

This is input only: the editor does not write ADL, because a mindmap does not hold everything an archetype needs (paths, exact constraints, the other translations). ADL 2 and templates are not supported.

## FreeMind, Freeplane and openEHR CKM files (.mm)

**Import** reads `.mm` files. Notes, links, icons and attributes become comments. **Export** writes `.mm` when you choose *FreeMind / Freeplane file* as the format.

Files from the openEHR Clinical Knowledge Manager are detected (by the CKM line in the file, an archetype ID, or nodes such as `[Quantity] Systolic`). *Read as openEHR archetype* then

- writes data type, cardinality and unit into the node, e.g. **Systolic**, `Quantity · 0..1 · mmHg`, and assigns the matching style; pathway steps of an ACTION show their state instead, e.g. `Careflow step · active`,
- shows in the node which archetypes fit into a slot, and which names an element can have if the archetype limits them,
- turns at-codes into child nodes, with the score in front for ordinals, e.g. `2: at0007 Abnormal and requires assistance`,
- keeps descriptions, terminology codes, value ranges and slots as comments,
- keeps the archetype's header and attribution, including its licence, as the comment of the central topic.

The archetype can be in any language of the CKM.

Exporting to `.mm` reverses this. The result opens in FreeMind or Freeplane; it does not change the archetype in the CKM. The editor keeps licence texts it finds in a file and never adds any.

## Xmind files (.xmind)

**Import** reads `.xmind` files, both from current versions of Xmind and from XMind 8 and older. If a file has several sheets, you choose one. This is input only: the editor does not write `.xmind`.

Notes, web and e-mail links, labels, markers and callouts become comments. PlantUML mindmaps have no counterpart for images, relationship lines, floating topics, summaries, boundaries, and links to files or other topics, so these are left out. The editor tells you how many there were.

Files protected with a password cannot be read: remove the password in Xmind first. The file is unpacked in your browser and never leaves your computer.

## Style sets

The box *Style set* at the top of the side panel decides where the look of the nodes comes from:

| Style set | Where the styles come from | What you can do |
|---|---|---|
| **Standard styles** | `style/archetype-mindmap-style.iuml` (the `style` folder lies next to `index.html`) | assign the classes from the file; colours cannot be changed |
| **Own style file** | style code you paste or a file you choose | the same, with your own file |
| **Free styling (no style file)** | the map itself | a colour of its own or a style class for each node, and boxless nodes |

If `style/archetype-mindmap-style.iuml` is found, the editor starts with the standard styles; otherwise it starts with free styling. Your choice and your own style file are remembered in your browser.

With a style file, **Export** writes `!include style/archetype-mindmap-style.iuml` (or the file name you gave your own file) instead of style code. Put the `style` folder (or your own file) next to the diagrams that use it, for example in `input/images-source/` of a FHIR Implementation Guide, so the diagrams look the same there as in the editor. Tick *Embed the styles instead of !include* to get code that works on its own. Images always include the styles.

A node has one style; choosing another replaces it. If an imported node has several, the first one defined in the style file is kept. With free styling, a node has either a colour of its own or a style: choosing one replaces the other. Imported combinations stay as they are until you choose a colour or a style.

When you switch from a style file to free styling, the styles in use are copied into the map as a `<style>` block, so it looks the same in the editor and in PlantUML. The block is removed when you go back to a style file. Undo also takes back a change of the style set.

Nodes that use a colour, a boxless frame or a class that the style file does not define get a dashed orange frame. *Remove styles that are not in the file* clears them in one step (Undo brings them back).

### Writing a style file

```
' set: Lab results | Styles for our laboratory maps.
' label: quantity = Quantity | Numeric value with a unit
' label: alert = Alert | Needs attention, shown with a red frame
<style>
mindmapDiagram {
  node { BackgroundColor #FFFFFF; LineColor #888888 }
  rootNode { BackgroundColor #2F4B7C; FontColor #FFFFFF }
  .quantity { BackgroundColor #DCEBFA }
  .alert { LineColor #C0392B; LineThickness 2 }
}
</style>
```

Each `.name { … }` block is one style class. To add a style, add one such line. The editor shows `BackgroundColor`, `FontColor`, `LineColor` and `LineThickness`; PlantUML applies all style properties. The optional comment lines are for the editor: `' set:` names the whole style set, `' label:` gives a class a readable name and a short description, shown when you point at the style.

The included `style/archetype-mindmap-style.iuml` is a style set **for openEHR archetypes**: Section, Quantity, Text, Coded Text, at-code, Cluster and Event. For maps on other subjects, use your own style file or free styling.

## Supported PlantUML

All notations PlantUML accepts for `@startmindmap` can be imported, also mixed:

```
* OrgMode        + Arithmetic       * Indented list     # Headings
** child         ++ right child      * child             ## child
*** grandchild   -- left child        * grandchild       ### grandchild
```

plus multiline nodes (`**:line one` … `line two;`), `\n` line breaks, colours (`**[#Orange] text`), boxless nodes (`**_ text`), style classes (`** text <<green>>`), and `left side` / `right side`.

Lines that are not nodes, such as `title`, `caption`, `<style>…</style>`, `skinparam`, `!include`, `!theme`, or `legend … endlegend`, are kept unchanged and written back on export. The side panel lists them and can remove them.

Export writes one of three notations (indented list, OrgMode or arithmetic); all produce the same diagram.

## Exporting

*Export* opens a window with two sections. The side panel has the same two sections.

- **Generate Code:** *Write to text box* shows the code, ready to copy. *Save as .puml file* saves it to disk, or as `.mm` if you chose that format.
- **Generate Image:** *Render PNG* and *Render SVG* show the image as PlantUML draws it. You can then save it, and copy a PNG to the clipboard.

A PNG has a white background and twice the normal resolution. Very large maps get a lower resolution, so use SVG for them. Comments on nodes are not part of the image. PlantUML stores the code of the diagram invisibly in the SVG, including other lines kept from an import, but not the comments on nodes. An image cannot be opened in the editor again, so save the code as well.

## Privacy

- The map and your settings are stored only in your browser's local storage.
- *Render PNG* and *Render SVG* download the official PlantUML JavaScript engine (`@plantuml/core`, about 3 MB) from cdn.jsdelivr.net the first time you use them, and create the image locally in your browser. Your diagram is not sent to any server. The active style set is included; other files referenced with `!include` cannot be loaded there.

## Limitations

- `.adl` files: openEHR's own terms, such as careflow states, are named from a short built-in list that covers the archetypes in the CKM. A term that is not in it shows its number, and a unit shows its UCUM code.
- `.mm` files: connector lines between nodes, fonts, internal node IDs and the formatting of notes are not kept.
- `.xmind` files: colours, fonts, themes and the formatting of notes are not kept. Special content such as equations or task details is ignored without a message.
- Style classes defined in an `!include`d file are shown with an automatic tint in the editor; the real colours appear in PlantUML.
- Creole formatting is shown for `**bold**`, `//italic//`, `__underline__`, `--strike--` and `<b> <i> <u> <s>`; other markup is shown as plain text but kept.

## Feedback

I would love to hear how you use this editor, what you like and what is missing.

- **Give the project a star** if the editor is useful to you. It also helps others to find it.
- **Tell me what you think** or suggest an idea under *Discussions*.
- **Report a problem** under *Issues*. Please say what you did, what you expected and what happened instead.

Discussions and issues are public, so please do not include patient data or anything confidential.

## License

Copyright (C) 2026 Fabian Max Bürki ([@maxnoob](https://github.com/maxnoob))

The editor is free software under the [GNU General Public License](LICENSE), version 3 or (at your option) any later version. You may use, change and share it, also commercially. If you distribute it or a changed version, it must stay under the GPL and the source code must be available. There is no warranty.

Two things are not covered by the GPL:

- **Your maps.** Mindmaps and PlantUML code you create with the editor are yours.
- **`style/archetype-mindmap-style.iuml`** is released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/), without any conditions, because its content can be embedded in your maps.

### Third-party software

The editor contains no third-party code. Only *Render PNG* and *Render SVG* load some: [`@plantuml/core`](https://www.npmjs.com/package/@plantuml/core) 1.2026.10, (C) Arnaud Roques, MIT license, from cdn.jsdelivr.net.

This project is not affiliated with PlantUML, Xmind or the openEHR Foundation.
