## Overview

The Link plugin will utilize the built-in user interface components that CKEditor provides for links.

Specifically, the A11y First toolbar will include three buttons relating to links:

1. Link: insert or convert selected text to link
1. Unlink: convert selected link to non-link text
1. Anchor: insert or convert selected text to in-page anchor

## Missing functionality

By default, CKEditor allows the user to create a link with an empty Display Text field. When this occurs, CKEditor uses the URL specified for the link as the Display Text.

Also, CKEditor doesn't validate the Display Text field contents, and warn about using text such as `More`, `Click here`, etc.

## Modifications we are proposing / considering:

* Start by the setting focus to the `Display Text` field when dialog is first displayed if field is initially empty or invalid.
* If `Display Text` is empty and user clicks dialog's `OK` button, display a warning dialog that requests user to provide text that describes the target of the link; when user clicks this `OK`, set the focus to the `Display Text` field.
* If `Display Text` is invalid (e.g. `More`) and user clicks dialog's `OK` button, display a warning dialog that indicates that the field contents should be replaced by text that better describes the target of the link, and set the focus to the `Display Text` field with current text selected.
* Add a checkbox below the URL field: `Use URL as Display Text`

## Previous design ideas

The modification we are proposing is to check for an empty Display Text field in the Link dialog, and when detected, warn the user with a Warning dialog that contains the following:

* Title: `Link: Warning`
* Message: `The "Display Text" input field for the link is empty.`
* Radio button (1 of 2): `Add text to input field`
* Radio button (2 of 2): `Use URL as display text (not recommended)`
* Description of why URL as display text is not a good idea and example of good link text (use show/hide)
  * Label options for button: "Why?", "More Information", "Why is this important"
  * Search engine optimization
  * Possibly include an audio clip of URL and versus good display text
* `OK` button

### Warning dialog functionality
1. When the user chooses `Add text to input field` and selects `OK`, the focus is placed in the `Display Text` input field of the `Link` dialog, allowing the user to add text for the link.
1. When the user chooses `Use URL as display text` and selects `OK`, the URL is copied into the `Display Text` input field of the `Link` dialog, and the dialog is closed.

Note: CKEditor has an Advanced tab in its Link dialog that we will not use.

## Feedback from usability testing
* People ignored
* People thought there was going to be some "magical" fix when the selected the "improve" option

## Test Conditions for Link Type is URL
|Display Text | URL | Use URL as Display Text | Action | Question |
|------------ | --- | ----------------------- | ------ | -------- |
|*empty* | *empty* | Unchecked | Prompt for display text |  |
|*empty* | `test.org` | Unchecked | Prompt for display test |  |
|`Test` | *empty* | Unchecked | Prompt for URL |  |
|*empty* | *empty* | Checked | Prompt for URL |  |
|`Test` | *empty* | Checked | Prompt for URL |  |
|`test.org` | `test.org` | Unchecked | Prompt display text can't be URL |  |
|`Test` | `test.org` | Unchecked | Insert link in page | Should the Display Text be updated to the URL or should the Display Text be used even though it is not the URL to create the link? |
|`test.org` | `test.org` | Checked | Insert link in page |  |
|*empty* | `test.org` | Checked | Insert link in page |  |
|`Test` | `test.org` | Checked | Insert link in page |  |

## Test Conditions for Link Type is E-mail
|Display Text | E-Mail Address | Use E-Mail Address as Display Text | Action | Question |
|------------ | -------------- | ---------------------------------- | ------ | -------- |
|*empty* | *empty* | Unchecked | Prompt for display text |  |
|*empty* | `test@test.org` | Unchecked | Prompt for display test |  |
|`Test` | *empty* | Unchecked | Prompt for e-mail address |  |
|*empty* | *empty* | Checked | Prompt for e-mail address |  |
|`Test` | *empty* | Checked | Prompt for e-mail address |  |
|`test@test.org` | `test@test.org` | Unchecked | Prompt display text can't be e-mail address |  |
|`Test` | `test.org` | Unchecked | Insert link in page | Should the Display Text be updated to the E-mail address or should the Display Text be used even though it is not the e-mail address to create the link? |
|`test@test.org` | `test@test.org` | Checked | Insert link in page |  |
|*empty* | `test@test.org` | Checked | Insert link in page |  |
|`Test` | `test@test.org` | Checked | Insert link in page |  |

## Logic for Link Dialog from Meeting on Fri, 2 March 2018

If Display Text content matches the URL content, prompt user with warning:

BEGIN DIALOG MESSAGE
For accessibility reasons the URL is considered a poor choice as the Display Text for the link.
Are you sure you want to continue?
END DIALOG MESSAGE

Buttons: OK and Cancel

OK: dismiss alert dialog and Link dialog and insert the link
Cancel: dismiss alert dialog and set focus to Display Text (with content selected) in the Link dialog
