_Category: email | security_

### On this page
| [What is encryption?](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/What-is-encryption%3F#what-is-encryption) | [What data is encrypted by Proton?](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/What-is-encryption%3F#what-data-is-encrypted-by-proton) || [End-to-end encryption (E2E)](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/What-is-encryption%3F#end-to-end-encryption-e2ee) || [Zero-access encryption](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/What-is-encryption%3F#zero-access-encryption) || [Password-protected emails](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/What-is-encryption%3F#password-protected-emails) | [Related information](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/What-is-encryption%3F#related-information) |


# Summary

On this page, you will find a brief explanation of encryption and the types of encryption Proton Mail uses to keep your messages secure.

# What is encryption?

Encryption is a process of converting messages or information in such a way that only authorized parties can read it. Using complex algorithms, a message is transformed into an illegible string of characters. The only way to transform the message into its original format is to use a unique encryption key.

# What data is encrypted by Proton?

## End-to-end encryption (E2EE)
When you send an email to other Proton Mail users or when you receive a message from another Proton Mail user, the message body and the attachments are fully and automatically encrypted at every step. This is called [end-to-end encryption  (E2EE)](https://proton.me/support/what-is-encryption), and only you and the intended recipient can read emails sent in this way.

<img width="680" height="300" alt="E2EE" src="https://github.com/RobynGrimsley/TCLoc-project-2/blob/main/E2E_encryption.png" />

The **blue lock** icon indicates that the message is end-to-end encrypted.

If the correct private key needed to decrypt the message is not present, you will see a **Decryption error**. This happens when you have [reset your password](https://proton.me/support/reset-password/).

<img width="680" height="400" alt="Decryption error" src="https://github.com/RobynGrimsley/TCLoc-project-2/blob/main/Decrypt_error.png" />

If you find or remember your old password after a password reset, you can reactivate your old encryption keys to [restore messages in your mailbox](https://proton.me/support/recover-encrypted-messages-files/).

## Zero-access encryption
All the messages and attachments you receive in your Proton Mail mailbox are also stored with [zero-access encryption](https://proton.me/blog/zero-access-encryption), including messages from other email providers. Only you have the key to access your messages and files on our secure servers. That means your data isn't accessible to anyone else — not even us.

<details>

<summary>How does zero-access encryption work?</summary>

[Zero-access encryption](https://proton.me/blog/zero-access-encryption) is a type of [encryption](https://proton.me/support/what-is-encryption) for data at rest that renders digital files inaccessible to the service provider. The files can only be decrypted using the user’s private encryption key. Because the server does not have access to the user’s private encryption key, once the files are encrypted with the user’s public encryption key they are no longer accessible to the server or the server’s owner. When the data owner wants to view their data, they request the encrypted files from the server and decrypt them locally on their device, not on the server.


</details>


## Password-protected emails
You can also send end-to-end encrypted messages to people on other email providers using [Password-protected Emails](https://proton.me/support/password-protected-emails). Otherwise, they will be protected with TLS encryption if the non-Proton Mail server supports it.

<details>

<summary> What is Password-protected Email?</summary>

A Password-protected Email is an email that requires a password to open it. It’s a way you can send a secure, end-to-end encrypted email to anyone who isn’t on Proton Mail.
With Password-protected Emails, the person you’re writing to receives an email telling them they’ve been sent a secure encrypted message. To read the message, they must enter a previously agreed-upon password.

This takes them to a secure Proton Mail mailbox where they can read your message and respond using end-to-end encryption. You don’t need a Proton Mail account to access this inbox.

</details>

[How to send Password-protected Emails in Proton Mail](https://proton.me/support/password-protected-emails)

----------------
### Related information
* [Why choose Proton Mail?](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Why-choose-Proton-Mail%3F)
* [How secure is Proton Mail?](https://github.com/RobynGrimsley/TCLoc-project-2/wiki/Security)
* [End-to-end encryption](https://proton.me/support/what-is-encryption)
* [Zero-access encryption](https://proton.me/blog/zero-access-encryption)
* [Password-protected emails](https://proton.me/support/password-protected-emails)