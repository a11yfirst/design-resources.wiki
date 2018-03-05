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
|Display Text | URL | Action | Comments |
|------------ | --- | ----------------------- | ------ | -------- |
|*empty* | *empty* | Prompt for display text |  |
|*empty* | `test.org` | Prompt for display text |  |
|`Test` | *empty* | Prompt for URL |  |
|`test.org` | `test.org` | Confirm display will be the URL and insert link in page, else focus Display text |  |
|`Test` | `test.org` | Insert link in page |  |

## Test Conditions for Link Type is E-mail
|Display Text | E-Mail Address | Action | Comments |
|------------ | -------------- |  ------ | -------- |
|*empty* | *empty* | Prompt for display text |  |
|*empty* | `test@test.org` | Prompt for display test |  |
|`Test` | *empty* | Prompt for e-mail address |  |
|`test@test.org` | `test@test.org`  | Confirm display text will be e-mail address and insert link into page, else focus display text box |  |
|`Test` | `test.org` | Unchecked | Insert link in page |  |

## Test Conditions for Link Type is Anchor
|Display Text | Anchors | Action | Comments |
|------------ | -------------- |  ------ | -------- |
|*empty* | None defined in page | Prompt no anchors on page |  |
|`Test` | None defined in page | Prompt no anchors on page |  |
|*empty* | Anchors defined, none selected | Prompt for display text |  |
|`Test` | Anchors defined, none selected | Prompt for anchor |  |
|*empty* | Anchors defined, one selected | Prompt for display text |  |
|`Test` | Anchors defined, one selected | Insert link into page |  |

|*empty* |anchor selected | Prompt for display test |  |
|`Test` | *empty* | Prompt for e-mail address |  |
|`test@test.org` | `test@test.org`  | Confirm display text will be e-mail address and insert link into page, else focus display text box |  |
|`Test` | `test.org` | Unchecked | Insert link in page |  |


## Logic for Link Dialog from Meeting on Fri, 2 March 2018

If Display Text content matches the URL content, prompt user with warning:

For accessibility reasons the URL is considered a poor choice as the Display Text for the link.
Are you sure you want to continue?

Buttons: OK and Cancel

* OK: dismiss alert dialog and Link dialog and insert the link
* Cancel: dismiss alert dialog and set focus to Display Text (with content selected) in the Link dialog
