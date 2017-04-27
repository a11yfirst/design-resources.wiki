# Heading Plugin

## Overview
The Heading plugin is rendered as a menu button and its menu provides the following items:

* `Level n`: allows the user to insert or toggle a heading element. When the cursor is positioned on an empty line it inserts a new heading element block. When the cursor is positioned within (or at the beginning or end of) an existing text block, allows the user to toggle the text block to a heading element, or to remove the heading format from an existing heading.

* `Remove format`: enabled only when the cursor is positioned on an existing heading; allows the user to remove the heading format from the text block that corresponds to the cursor position.

* `Help`: provides help documentation on working with headings.

## Accessibility Requirement
Heading levels should convey consistent structure in the document. In other words, heading levels should be incremental and should not be skipped. 

## User Interface Components

### 1. Menu Button

#### Appearance
* Label: `Heading`
* To the right of the label: a down arrow to indicate that the button displays a menu when activated

#### Behavior
When the menu button is activated it displays a menu

### 2. Menu

#### Menu items
* `Level 1`
* `Level 2`
* `Level 3`
* `Level 4`
* `Level 5`
* `Level 6`
* `-------`
* `Remove format`
* `Help`

#### Behavior
* When the menu button is activated, the menu it displays contains all possible heading levels (2 through 6) but only the available heading levels are enabled.
* Also, if the current context (based on cursor position or unambiguous selection) is an existing heading, the menu item corresponding to its level should be checked.

#### Example 1
There are currently no headings in the document. Menu displays only `Level 2` enabled, i.e. it's the only available choice.

#### Example 2
The closest previous heading has level 2. Menu displays `Level 2` and `Level 3` enabled.

#### Example 3
The closest previous heading has level 3. Menu displays `Level 2`, `Level 3` and `Level 4` enabled.

## Task Descriptions

### Task 1 — Insert heading

#### User Actions
* Position cursor on a blank line within the document.
* Select `Heading` menu button: menu is displayed (see Menu — Behavior)
* Select desired heading level from menu
* Type heading text and optionally press `return` to end heading block and start a new paragraph.

#### Result
A new block of text formatted as a heading with the select level is created.

### Task 2 — Convert an existing text block to a heading

#### User Actions
* Position cursor at the beginning or end of, or within, a block of text.
* Select `Heading` menu button: menu is displayed (see Menu — Behavior)
* Select desired heading level from menu

#### Result
The block of text defined by the cursor location is converted to a heading element of the selected level.

### Task 3 — Remove heading format from existing heading

#### User Actions
* Position cursor at the beginning or end of, or within, a heading block.
* Select `Heading` menu button: menu is displayed (see Menu — Behavior)
* Select `Remove format` from menu

#### Result
The block of text defined by the cursor location is converted from a heading element to a plain paragraph.

### Task 4 — Get help on adding headings to a document

#### User Actions
* Select `Heading` menu button: menu is displayed
* Select `Help` from menu

#### Result
A dialog box is displayed that contains help documentation for the Heading feature.
