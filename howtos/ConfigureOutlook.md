> [Wiki](Home) ▸ [[HowTos]] ▸ **Configure Outlook**

##### Configure Outlook

You can send emails using your own Outlook Account but for not production environment we suggest to create a new free Outlook Account.

Before you can send email by running a ManyWho flow you should configure the Outlook Account to allow work with external clients.

##### Step 1: Enable POP and IMAP

- Sign in to Outlook.
- Click the gear in the top right.
- Select Settings.
- Click Options.
- Select Mail - Accounts - POP and IMAP.
- Select yes in "Let devices and apps use POP"
- Click "Save" at the top left.

(you will need the SMTP setting)

##### Step 2: Install the email service

When you are installing the email service you will need to introduce these values.

Configuration Name | Value
---- | -----------
**Host** | smtp-mail.outlook.com
**Port** | 587
**Username** | Your Outlook username
**Password** | Your Outlook password
**Transport** | tls

After you have sent the first message using ManyWho your Outlook Account will need to be verify again(only required first time).

And that should be enough to begin to send email using your flows.
