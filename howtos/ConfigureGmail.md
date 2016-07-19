> [Wiki](Home) ▸ [[HowTos]] ▸ **Configure Gmail**

##### Configure Gmail

You can send emails using your own Gmail Account but for not production environment we suggest to create a new free Gmail Account.

Before you can send email by running a ManyWho flow you should configure the Gmail Account to allow work with external clients.

##### Step 1: Enable IMAP

- Sign in to Gmail.
- Click the gear in the top right.
- Select Settings.
- Click Forwarding and POP/IMAP.
- Select Enable IMAP.
- Click Save Changes.

##### Step 2: Install the email service

All the configuration parameters needed can be found in the Gmail Site (section: "Outgoing Mail (SMTP) Server")
https://support.google.com/mail/troubleshooter/1668960?hl=en-GB&rd=1

When you are installing the email service you will need to introduce these values.

Configuration Name | Value
---- | -----------
**Host** | smtp.gmail.com
**Port** | 587
**Username** | Your Gmail username
**Password** | Your Gmail password
**Transport** | tls

After you have sent the first message using ManyWho your Gmail Account will be suspended until you verify your Gmail Account (only required first time).

And that should be enough to begin to send email using your flows.
