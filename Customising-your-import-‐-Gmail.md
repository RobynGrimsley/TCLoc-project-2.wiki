_Category: email | Easy Switch_

### On this page

| [Prerequisites](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Customising-your-import-%E2%80%90-Gmail/#prerequisites) | [Steps](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Customising-your-import-%E2%80%90-Gmail#steps) || [Review and customise your import](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Customising-your-import-%E2%80%90-Gmail#review-and-customise-your-import) ||| [Labels](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Customising-your-import-%E2%80%90-Gmail#labels) ||| [Customise your email import](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Customising-your-import-%E2%80%90-Gmail/_edit#customise-your-email-import) ||| [Change the import interval]() ||| [Choose which folders to import](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Customising-your-import-%E2%80%90-Gmail/_edit#choose-folders-to-import) || [Start your import](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Customising-your-import-%E2%80%90-Gmail/_edit#start-your-import) | [Related information](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Customising-your-import-%E2%80%90-Gmail/_edit#related-information) |

# Summary
After completing the steps outlined in [Migrating to Proton with Easy Switch](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Migrating-to-Proton-Mail-with-Easy-Switch), you will be able to decide what to import from your external email account using Easy Switch, including folders, time range and labels.

# Prerequisites
Complete steps in [Migrating to Proton with Easy Switch](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Migrating-to-Proton-Mail-with-Easy-Switch)

# Steps

## Review and customise your import

Easy Switch will display a summary of the files it expects to import. It also gives you an opportunity to customise which files you import and how they are labelled.

This summary includes:
* **Folders found** – the number of folders found in your external email account, including default system folders such as **Inbox**, **Archive**, **Sent**, and **Drafts**
* **Time range** of the imported messages
* **Label** of the imported messages in your Proton Mail account

When you import from Gmail, Easy Switch will import all the emails in the **Starred**, **All Mail**, and **Important** system folders, as well as your **contacts** and **calendars** by default (the **Important** folder is imported as a custom folder).

<details>

<summary>Figure: Customize and confirm selection</summary>

<img width="680" height="400" alt="Customise and confirm your labels" src="https://github.com/RobynGrimsley/TCLoc-project-2/blob/main/Google-customize-and-confirm.png" /> <br> <br>

</details>

### Labels

Your email labels will automatically be recreated as labels inside Proton Mail and emails will be labelled as they were in Gmail.

Messages from Gmail’s **Inbox**, **Sent**, or **Draft** folders will be automatically placed in the same folders in Proton Mail.

> **Example:**
> A message labelled **To-do** in your Gmail inbox will be imported into your Proton Mail inbox with the **To-do** label applied to it.

Messages that are not in one of the three default folders (such as emails that were archived in Gmail) will be placed in the **All Mail** folder in Proton Mail. You will still be able to find them using the labels you applied to them in your external email account. 

> [!NOTE]
> Proton Mail does not offer nested labels. If a label in Gmail is nested under a parent label, Proton Mail will create a new label with the name <parent label>-<nested label>.

To make your original categories easier to distinguish, the colour of all nested labels will be the same as the parent label.

<details>

<summary>Figure: Nested labels</summary>

<img width="680" height="700" alt="Nested labels" src="https://github.com/RobynGrimsley/TCLoc-project-2/blob/main/customize-import.png" /> <br> <br>

</details>

> [!NOTE]
> Importing a calendar and your contacts works similarly:
>   * When you import a calendar from Google, Easy Switch will, by default, create a new calendar using Proton Calendar filled with all your saved events.
>   * When you import your contacts and contact groups from Google, Easy Switch will add them to your Proton Mail contacts. 

### Customise your email import

You can change the default email import settings.
1. Click `Customize` under `Email` to go to the Customize import screen.

<details>

<summary>Figure: Customize email import</summary>

<img width="680" height="400" alt="Customize email import" src="https://github.com/RobynGrimsley/TCLoc-project-2/blob/main/Customize-mail-import.png" /> 

</details>


2. Click `Edit label` to change the label that is applied to all imported messages, making it even easier to find your old data. 

3. Click `Import to email address` to change which of your Proton Mail email addresses to import your old emails to. 

  By default, Easy Switch will import emails and associate them with your [default Proton Mail address](https://proton.me/support/update-default-sending-address-on-web). You can change this to a different Proton Mail address. 

### Change the import interval

The Import interval setting allows you to change the time range of your import. You can choose between: 
* Import all messages since account creation
* Import all message from the last month 
* Import all message from the last 3 months 
* Import all message from the last 12 months 

Your import will always start with the most recent email messages. 

> **Example:**
> If you migrate your custom domain, you can [configure](https://proton.me/support/custom-domain) your custom domain on your Proton Mail account, create a custom domain address, and select this address before initiating the import.

### Choose which folders to import
In the Manage folders/labels section, click `Show folders/labels` to choose the folders you want to import into your Proton Mail account and edit their names. 

For Gmail, Easy Switch will automatically create labels inside Proton Mail.

By default, Easy Switch will import all folders and all emails since your account was created. All imported emails are labelled in Proton Mail to help you find them easily. 

Sometimes, you may need to customise your import options to address issues Easy Switch has discovered, for example:
* Folder names in your old account are longer than 100 characters (including spaces). Use short folder names to ensure they are properly displayed on your screen
* You are trying to import more than 2,000 folders 

Once you have customized your import, click `Save`.

## Start your import

Once you are happy with the import settings (either the default settings or your customized settings), click Start import. 

This will launch two import processes - one for your emails and one for your contacts - and you will see an **Import in progress** notification. 

<img width="480" height="360" alt="Import in progress notification" src="https://github.com/RobynGrimsley/TCLoc-project-2/blob/main/Import-in-progress.png" /> 

The import process can take days to complete if you have used your old email service for a long time. However, it is handled entirely by our servers, so no additional input is required from you.


--------------
#### Previous
* [Migrating to Proton with Easy Switch](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Migrating-to-Proton-Mail-with-Easy-Switch)

#### Next
* [Importing contacts with Easy Switch](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Importing-contacts-with-Easy-Switch)
* [Importing calendars with Easy Switch and ICS files](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Importing-calendars-with-Easy-Switch-and-ICS-files)

--------------
### Related information
* [Customising your import - Other providers](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Customising-your-input-%E2%80%90-Other-providers)
* [Troubleshooting Easy Switch](https://proton.me/support/troubleshooting-easy-switch/)