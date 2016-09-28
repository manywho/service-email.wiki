> [Wiki](Home) ▸ **Configuration**

#### Configuration

When installing the Service, you should use the following settings:

**Connection Uri**

`https://services-staging.manywho.com/api/email/1`


**Configuration Values**

Name | Type | Required | Description
---- | ---- | :------: | -----------
Host | String | ✔ | E.g. smtp.gmail.com.
Port | Numeric | ✔ | E.g. 587.
Username | String | ✔ | The username of the account to send emails E.g. example@yourdomain.com.
Password | Password | ✔ | The password of the account to send emails
Transport | String | ✔ | Transport type can be "plain", "ssl" or "tls"

##### Note
> To learn who to configure specific email providers check the [[How Tos|HowTos]] section.