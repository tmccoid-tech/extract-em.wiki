## ![Extract 'Em! icon](/tmccoid-tech/extract-em/raw/main/icons/extractem-32px.png) What is _Extract 'Em!_ ?!?
Extract 'Em! is an add-on/extension for the [Mozilla Thunderbird](https://www.thunderbird.net/) email client application.

This extension extracts attachments from individual messages, a set of messages, a folder or an entire account. By default, extracted attachments are packaged in one or more .zip files.

### Basic Operation/First-time Use
Extract ‘Em! can be opened by right-clicking on an account, a folder, or a message in Thunderbird and then selecting the corresponding menu item.

* **Account selection**: the Let Me Choose view is presented (see below)<br/><br/>
* **Folder selection**: by default, the Quickmenu is displayed; the Quickmenu provides the following options:
    * <u>Extract Now</u>: immediately attempts to extract all attachments from the selected folder, omitting subfolders (if present)
    * <u>Extract Now (+ subfolders)</u>: immediately attempts to extract all attachments from the selected folder and its subfolders; this option is only available when subfolders are present
    * <u>Let Me Choose</u>: allows for the selective inclusion of specific folders; attachments must be discovered before they are extracted<br/><br/>
* **Message selection**: right-clicking on an item in the Message List presents three Extract 'Em! menu options:
    * <u>This Message</u>: limits extraction to the specifically selected message (not available when multiple messages are selected)
    * <u>Selected Messages</u>: limits extraction to the selection set; (NOTE: if a message outside of the selection set is right-clicked, the other selected messages will be ignored)
    * <u>Listed Messages</u>: extracts from all items in the Message List; this is useful in situations where message filters are applied

The Quickmenu and Let Me Choose views provide options to include embeds (inline-attached images) and apply an attachment file-type filter; these items are covered in detail in the Advanced Use section.

***
### Advanced Use
For more detailed instructions and descriptions of the various extension options/setting, please explore the **Advanced Use** tab of the [Extract 'Em! documentation](https://tmccoid.tech/extractem).

***
### The Quickmenu
![Quickmenu Image](https://github.com/user-attachments/assets/67b9dd13-03f1-49f9-b7c5-3b6f7fa0d2c5)