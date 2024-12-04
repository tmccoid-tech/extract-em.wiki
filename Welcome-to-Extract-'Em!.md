### ![Extract 'Em! icon](/tmccoid-tech/extract-em/raw/main/icons/extractem-32px.png) About Extract 'Em!

Extract Em! is an add-on/extension for the [Mozilla Thunderbird](https://www.thunderbird.net/) email client application.

This extension extracts attachments from a folder or an entire account, or allows you to select specific attachments to include. Extracted attachments are saved to one or more .zip files.

### User Guide

1. Right-click on an account, a folder, or a message to provide the attachment source, and select the Extract 'Em! item from the context menu. (Note: selecting a message sets the containing folder as the source.)
2. If an account is selected, a screen will be displayed allowing for the selection of a subset of folders for extraction (the "Let Me Choose" option). If a folder or message is selected, the Quick Menu is displayed with the following options:
    1. **Extract 'Em!**: discovers all attachments in the selected folder and packages them in the .zip file immediately (subfolders omitted)
    2. **Extract 'Em! (+ subfolders)**: includes subfolders in the immediate extraction
    3. **Let Me Choose**: allows selection of specific folders/subfolders for discovery, and specific attachments for inclusion
    4. Additional options:
        1. Include embedded images (image attachments which are contained within the message body rather than traditionally attached)
        2. Use file type filter: allows for limiting extraction to selected file types specified by file extension
3. Extract Immediate: attachment discovery and packaging progress are displayed; package files are saved to the file system*.
4. Let Me Choose: a screen presenting all folders and subfolders in the selected source is displayed.
    1. Select the specific folders to be included in attachment discovery, using the checkbox for individual folder selection and the folder label for toggling selection of associated subfolders. A checkbox is provided in the Embeds column for toggling inclusion of inline-attached images.
    2. Click the Discover Attachments button to find all attachments in the selected folders.
    3. After discovery, if desired, select specific folders to further reduce the set of attachments to be included in packaging.
    4. To extract:
        1. Click the Extract 'Em! button to package all attachments in the selected folders.
        2. Alternatively, specific attachments can be included/excluded by selecting the Attachment List tab and using the provided checkboxes for individual attachment selection.
    5. See the * note regarding saving of package files.

\* Extracted attachments are packaged in .zip archive files.  Where these files are saved is dependent on the "Always prompt for save location" option:
* If this option is checked, then the user will always be prompted for the directory in which to save each package file
* Otherwise, each package file is saved in the folder specified under the Thunderbird setting labeled "Save files to" in the General | Files & Attachments section

### Options
* **Use interactive UI**
    > Fully interactive UI; allows for selection of specific attachments to extract
* **Display QuickMenu**
    > Displays a shortcut menu when Extract 'Em! is opened 
* **Extract immediate**
    > Saves all attachments from messages in the selected folder with limited user intervention; excludes sub-folders
    * **Include sub-folders**
        > Includes attachments in sub-folders during immediate extraction
    * **Use "silent" mode**
        > Omits UI presentation, with the exception of the save prompt

***

* **Always prompt for save location**
    > If checked, the user is always prompted to select a save directory; otherwise, files are directly saved to the folder specified in the Thunderbird settings
* **Use filename pattern**
    > Replaces the original attachment filename with one constructed from message attributes
* **Include embedded images**
    > Identifies and includes images embedded in the message body (inline images)
* **Use file type filter**
    > Limits results to selected file types, specified by extension (.jpg, .mp3, .mov, etc.)
* **Omit duplicates**
    > Omits duplicate (identical filename and size) attachments; does not pertain to embeds
* **Preserve folder structure**
    > Stores the attachments in the .zip archive in the same folders they reside under in Thunderbird 
* **Use enhanced logging**
    > Outputs additional troubleshooting information to the debugger console
* **Default grouping:** [ None | By author | By Folder | By file extension ]
    > Groups items in the Attachment List according to the specified attribute 
* **Image preview:** [ None | Small | Medium | Large ]
    > Specifies the size of the Preview Image for items in the Attachment List 

### Acknowledgments

I would like to express my gratitude to the following for their contributions and assistance regarding this project:

* The developer Deimios, whose [Attachment Saver](https://addons.thunderbird.net/en-US/thunderbird/addon/attachment-saver) extension provided me with a starting point
* The [zip.js library](https://github.com/gildas-lormeau/zip.js) which provides the current .zip file packaging component (courtesy of gildas-lormeau)
* The [JSZip library](https://stuk.github.io/jszip/) which provided the .zip file packaging component through version 1.1.2 of Extract 'Em! (courtesy of [Stuart K.](https://stuartk.com/))
* The various contributors offering their translation services
* The various contributors to the [Thunderbird Add-on Developers](https://thunderbird.topicbox.com/groups/addons) forum who are prompt and most helpful in responding to inquiries.

### Screenshots
![Select Source](https://tmccoid.tech/images/extractem/screenshots/EE-01%20Context%20Menu.png)

***

![Quick Menu](https://tmccoid.tech/images/extractem/screenshots/EE-02_03%20Quick%20Menu.png)

***

![Immediate Extraction](https://tmccoid.tech/images/extractem/screenshots/EE-03_04%20Extract%20Immediate.png)

***

![Let Me Choose](https://tmccoid.tech/images/extractem/screenshots/EE-04_04%20Let%20Me%20Choose.png)

***

![Attachment List](https://tmccoid.tech/images/extractem/screenshots/EE-05_03%20Attachment%20List.png)

***

![Attachment List](https://tmccoid.tech/images/extractem/screenshots/EE-07%20File%20Type%20Filter.png)

***

![Attachment List](https://tmccoid.tech/images/extractem/screenshots/EE-08%20Filename%20Pattern.png)
