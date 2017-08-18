## Overview

This plugin encapsulates various less-common block formats, as opposed to headings and lists.

## UI Components

### Block Style Menu Button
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
* `Help` (a11yFirst help plugin with parameter for block format)

#### Behavior
* If the current context is already formatted as one of the menu options, that menu item should be checked and the `Remove format` item should be enabled. Otherwise, the `Remove format` item should be disabled.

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
