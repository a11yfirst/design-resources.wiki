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


## Verification dialog Box
* 2 radio buttons
  * Label 1: Image is decorative and does not need a text description
  * Label 2 (checked): Image is informative and needs a text description 
* Input Box
* Cancel Button (no modifications to the IMG element)
* OK Button (makes changes to the IMG element ALT text)




