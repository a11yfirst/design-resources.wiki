## Using [CKBuilder](http://ckeditor.com/builder)

### 1. Use the *Standard* configuration as the starting point

### 2. Select the following from *Available plugins*
* [Code Snippet](http://ckeditor.com/addon/codesnippet)
* [Content Templates](http://ckeditor.com/addon/templates)
* [Find / Replace](http://ckeditor.com/addon/find)
* [Language](http://ckeditor.com/addon/language)
* [Show Blocks](http://ckeditor.com/addon/showblocks)

### 3. These plugins may be needed later (TBD)
* [Accessibility Checker](http://ckeditor.com/addon/a11ychecker)
* [Dropdown menu manager](http://ckeditor.com/addon/dropdownmenumanager)
* [List Style](http://ckeditor.com/addon/liststyle)
* [Panel Button](http://ckeditor.com/addon/panelbutton)

### 4. A11yFirst plugins and their dependencies
* a11yfirst
   * none
* blockformat
   * a11yfirst
   * blockquote
   * codesnippet
   * menubutton
* heading
   * a11yfirst
   * menubutton
* inlinestyle
   * a11yfirst
   * richcombo
   * removeformat