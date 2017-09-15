## Overview

This plugin provides access to various less-common block formats, as opposed to headings and lists.

## UI Components

### Block Format Menu Button
* Label: `Format`
* Other options for label:
  * Block Format
  * Format Block
  * Paragraph Format
  * Format

### Menu

#### Menu items
* `Block quotation`
* `Preformatted text` (PRE element)
* `Normal Text`(P element)
* `--------`
* `Help` (A11yFirst Help plugin with parameter for block format)

#### Behavior
* With the exception of the Help item, which opens a dialog box, these behave as toggle buttons, applying and removing the specific block format for the element with the cursor.
* Toggling a block format off changes the element to:
  * If the element if not contained in another block element, apply the P element
  * If the element is in another block element, just remove the block format tag
* 'Normal Text' removes all block format, changes the element to a P element
* If an element with cursor is in a list or table, this operation does not affect the containing list or table markup.

#### Functionality

##### Block quotation
* Use CKEditor functionality from [Blockquote](http://ckeditor.com/addon/blockquote) plugin

##### Code snippet
* Use CKEditor functionality from [Code snippet](http://ckeditor.com/addon/codesnippet) plugin
* This feature does not allow "Remove format" functionality

##### Event
* Custom feature: insert an HTML "snippet" with placeholder text
* User will edit the document directly by replacing placeholder text with desired content

##### Citation
* Custom feature: insert an HTML "snippet" with placeholder text
* User will edit the document directly by replacing placeholder text with desired content
* Which styles for citations?

#### Notes on Event and Citation custom features
* The custom features for this plugin, namely the Event and Citation menu items, will make use of a mechanism that borrows from the Custom Templates plugin.
* The "snippet" of HTML that is inserted will be defined
* HTML snippet will be defined in the `snippets` directory, in a file named `defaults.js`.

### Resources

* [[Content Templates | http://ckeditor.com/addon/templates]]

## To Do
* Reach consensus on the functional pieces of this plugin: What are the menu items and what exactly will each one do?
* Requirements for `Event`
* Requirements for `Citation`
