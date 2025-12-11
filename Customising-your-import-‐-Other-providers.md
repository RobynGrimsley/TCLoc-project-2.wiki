_Category: email | Easy Switch_

### On this page

| [Prerequisites](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Customising-your-import-%E2%80%90-Other-providers#prerequisites) | [Steps](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Customising-your-import-%E2%80%90-Other-providers#steps) || [Review and customise your import](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Customising-your-import-%E2%80%90-Other-providers#review-and-customise-your-import) ||| [Folders](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Customising-your-import-%E2%80%90-Other-providers#folders) ||| [Customise your email import](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Customising-your-import-%E2%80%90-Other-providers#customize-your-email-import) ||| [Change the import interval](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Customising-your-import-%E2%80%90-Other-providers#change-the-import-interval) ||| [Choose folders to import](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Customising-your-import-%E2%80%90-Other-providers#choose-which-folders-to-import) || [Start your import](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Customising-your-import-%E2%80%90-Other-providers/_edit#start-your-import) | [Related information](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Customising-your-import-%E2%80%90-Other-providers#related-information) |

# Summary
After completing the steps outlined in [Migrating to Proton with Easy Switch]( https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Migrating-to-Proton-Mail-with-Easy-Switch), you will be able to decide what to import from your external email account using Easy Switch, including folders, time range and labels.

# Prerequisites

Complete steps in [Migrating to Proton with Easy Switch]( https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Migrating-to-Proton-Mail-with-Easy-Switch)

# Steps

## Review and customise your import

When you start the import process, Easy Switch will display a summary of the files it expects to import. It also gives you an opportunity to customise which files you import and how they are labelled.

This summary includes:
* **Folders found** – the number of folders found in your external email account, including default system folders such as **Inbox**, **Archive**, **Sent**, and **Drafts**
* **Time range** of the imported messages
* **Label** of the imported messages in your Proton Mail account


### Folders 
When you import messages from non-Gmail email services, the custom folders from that account will be created as custom folders in your Proton Mail account.
* If you import a folder that has the same name as a folder that already exists in Proton Mail, Easy Switch will merge the two folders in your Proton Mail account.

> [!NOTE]
> * Editing a folder name only changes its name in your Proton account — not in your external email account.

* If the folder you are importing has subfolders that don’t exist in Proton Mail’s corresponding folder, Easy Switch will create the subfolders.  
* All the messages from your external account’s system folders (such as Inbox, Sent, and Drafts) will show up in the respective system folders in your Proton Mail account, so you can’t edit these names. 
* If your system folder has more than one subfolder, the first subfolder will become the root custom folder for the rest.
* Deselecting a parent folder automatically deselects all its subfolders, and Easy Switch won’t import them.
* Proton Mail supports three levels of hierarchy, including the parent folder. If the mailbox you are importing has deeper levels of hierarchy, Easy Switch will reorganize your subfolders based on the logic in the figure below:


<details>

<summary>Figure: Folder hierarchy</summary>

<img width="760" height="300" alt="Folder hierarchy" src="https://github.com/RobynGrimsley/TCLoc-project-2/blob/main/folders-mapping.png" /> 


</details>

### Customize your email import
You can change the default email import settings by clicking `Customize` under Email. This will take you to the Customize import screen for email.

<img width="680" height="300" alt="Customize your mail import" src="https://github.com/RobynGrimsley/TCLoc-project-2/blob/main/Customize-mail-import-other.png" /> 


Click `Edit label` to change the label that is applied to all imported messages, making it even easier to find your old data.

### Change the import interval

The Import interval setting allows you to change the time range of your import. You can choose between: 
•	Import all messages since account creation
•	Import since 1 month ago
•	Import since 3 months ago
•	Import since 12 months ago 

Your import will always start with the most recent email messages. 

Click `Import to email address` to change which of your Proton Mail email addresses to import your old emails to. By default, Easy Switch will import emails and associate them with your [default Proton Mail address](https://proton.me/support/update-default-sending-address-on-web). You can change this to a different Proton Mail address. 

> Example, if you [migrate](https://proton.me/support/account/migrate) your custom domain, you can [configure](https://proton.me/support/custom-domain) your custom domain on your Proton Mail account, create a custom domain address, and select this address before initiating the import.

### Choose which folders to import
In the Manage folders/labels section, click `Show folders/labels` to choose the folders you want to import into your Proton Mail account and edit their names. 

> [!NOTE]
> In some cases, Easy Switch may require you to customize your import options to address issues it has discovered. These issues include:
> * Folders in your old account have names that exceed 100 characters, including spaces. We recommend using short folder names to ensure they are properly displayed on your screen
> * You are trying to import more than 2,000 folders 

Once you have customized your import, click `Save`.

## Start your import
Once you are happy with the import settings (either the default settings or your customized settings), click Start import. 

This will launch a single import for your emails, and you will see an **Import in progress** notification. 

<img width="480" height="360" alt="Import in progress notification" src="https://github.com/RobynGrimsley/TCLoc-project-2/blob/main/Import-in-progress.png" /> 

<br> <br>
The import process can take days to complete if you have used your old email service for a long time. However, it is handled entirely by our servers, so no additional input is required from you.

--------------
#### Previous
* [Migrating to Proton with Easy Switch](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Migrating-to-Proton-Mail-with-Easy-Switch)

#### Next
* [Importing contacts with Easy Switch](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Importing-contacts-with-Easy-Switch)
* [Importing calendars with Easy Switch and ICS files](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Importing-calendars-with-Easy-Switch-and-ICS-files)
--------------

### Related information
* [Customising your import - Gmail](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Customising-your-import-%E2%80%90-Gmail)
* [Troubleshooting Easy Switch](https://proton.me/support/troubleshooting-easy-switch/)