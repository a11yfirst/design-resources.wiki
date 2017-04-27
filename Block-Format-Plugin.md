## Overview

This plugin encapsulates various less-common block formats, as opposed to headings and lists.

## To Do
* Reach consensus on the functional pieces of this plugin: what are the menu items and what exactly will each one do?
* Requirements for `Event`
* Requirements for `Citation`

## UI Components

### Menu Button
* Label: `Block Format`

### Menu

#### Menu items
* `Block quotation`
* `Code snippet`
* `Event`
* `Citation`
* `--------`
* `Remove format`
* `Help`

#### Behavior
* If the current context is already formatted as one of the menu options, that menu item should be checked and the `Remove format` item should be enabled. Otherwise, the `Remove format` item should be disabled.

#### Functionality

##### Block quotation
* Use CKEditor functionality from [Blockquote](http://ckeditor.com/addon/blockquote) plugin

##### Code snippet
* Use CKEditor functionality from [Code snippet](http://ckeditor.com/addon/codesnippet) plugin

##### Event
* Custom block format feature: use a "template"
* Requires custom dialog to collect information

##### Citation
* Custom block format feature: use a "template"
* Requires custom dialog to collect information
* Which styles for citations?

### Resources

* [[Content Templates | http://ckeditor.com/addon/templates]]
