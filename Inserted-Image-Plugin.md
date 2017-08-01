This plug-in used the ```afterInsertHTML``` event to detect where an image element has been inserted into the document.  This plug-in then checks for the  following conditions:

1. Missing ALT attribute (Warning)
1. ALT attribute is an empty string (Warning)
1. ALT attribute length is over 100 characters (Warning)
1. ALT attribute contains a file name (at least Warning, maybe force them to edit??)
1. if no warnings, then verify ALT attribute properly describes the inserted image


## Warning Dialog Box
* 2 radio buttons
  * Label 1: Image is decorative and does not need a text description
  * Label 2: Image is informative and needs a text description
* Input Box
* Cancel Button (no modifications to the IMG element)
* OK Button (makes changes to the IMG element ALT text)

### Condition: Missing ALT attribute 
* Message:  The ALT text is missing from this image, determine if the image is decorative or informative.  I it is an informative image add a text description to the image
* No radio buttons selected

### Condition: ALT text is an empty string
* Message:  Verify that this image is used purely for decorative purposes. If the image does convey information to the user, select the informative image option and add a text description
* Radio button 1 selected

### Condition: ALT text is longer than 100 characters
* Message:  Typically an image should be described in less than 100 characters, but there are some cases where 100 characters may not be enough to describe the image.  Verify that this image needs a description longer than 100 character, if not edit the description to be less than 100 characters.
* Radio button 1 selected



## Verification dialog Box
* Message: Verify that the ALT text accurately describes the image
* 2 radio buttons
  * Label 1: Image is decorative and does not need a text description
  * Label 2 (checked): Image is informative and needs a text description 
* Input Box
* Cancel Button (no modifications to the IMG element)
* OK Button (makes changes to the IMG element ALT text)




