> [Wiki](Home) ▸ [[Actions]] ▸ **Send an email**

##### Send an email

Using this action you can send an email, and specify the destination to, cc, bcc and attachments.

**Inputs**

Name | Type | Required | Description
---- | ---- | :------: | -----------
**From** | Contact | ✔ | Account from which the email is sent.
**To** | List of contact | ✔ | the list of email address to be include in "to" field.
**To (CC)** | List of contact | ✘ | the list of email address to be include in "cc" field .
**To (BCC)** | List of contact | ✘ | the list of email address to be include in "bcc" field.
**Subject** | String | ✘ | Subject of the email.
**Body** | String | ✘ | Body of the email.
**HTML Body** | String | ✘ | Html body of the email.
**Attachments** | List of $File| ✘ | List of files to be attached to the email.

**Outputs**

There isn't any output for this action

<aside class="notice">
<b>Debug Mode</b><br/>
 If this action is used in debug mode, you will be able to receive the most basic errors like wrong password, host, etc.
 You can run it in debug mode to check that everything works, but it will have an impact in the performance.
</aside>