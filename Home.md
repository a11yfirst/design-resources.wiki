This wiki contains the design specifications for the CKEditor plugins we are developing, divided into the following categories: Block / Inline Plugins and Object Plugins.

Please see the [project-resources wiki](https://github.com/a11yfirst/project-resources/wiki) for development-related specifications such as feature requirements and deployment notes.

## Block / Inline Plugins

These three plugins are a package, i.e., their features complement each other.

### Heading

The Heading plugin serves as the introduction to the a11yfirst plugins. It is rendered as a menu button located at the top left in the editor toolbar.

[[Heading plugin specification | Heading Plugin]]

### Block Format

The Block Format plugin is a menu button that provides a menu with items that insert block-formatted components such as:
* Block quotation
* Preformatted text
* Address
* Normal text (remove all other block formats)

[[Block Format plugin specification | Block Format Plugin]]

### Inline Style

The Inline Style plugin is a "rich combo" button/menu with items that allow the user to apply one or more styles to selected text in the document. Items include:
* Strong
* Emphasis
* Marker

The styles contained in the menu are configurable from the HTML editor configuration script.

[[Inline Style plugin specification | Inline Style Plugin]]

## Object Plugins

These plugins add accessibility features to existing functional groups or features that exist in CKEditor, such as Link, Image and Table.

### Link

[[Link plugin specification | Link Plugin]]
