> [Wiki](Home) ▸ **Configuration**

#### Configuration

When installing the Service, you should use the following settings:

**Connection Uri**

`https://services.manywho.com/api/email/1`


**Configuration Values**

Name | Type | Required | Description
---- | ---- | :------: | -----------
Host | String | ✔ | E.g. smtp.gmail.com.
Port | Numeric | ✔ | E.g. 587.
Username | String | ✔ | The username of the account to send emails E.g. example@yourdomain.com.
Password | Password | ✔ | The password of the account to send emails
Transport | String | ✔ | Transport type can be "plain", "ssl" or "tls"
Attachments: Source | String | ✔ | It could be "box" or "s3"
Attachments: Box Enterprise ID | String | ✔ | Your Box Enterprise ID
Attachments: S3 Bucket | String | ✔ | Your own S3 Bucket name
Attachments: S3 Region | String | ✔ | The region of your own S3 Bucket
Attachments: S3 Access Key | String | ✔ | The AWS S3 Access Key
Attachments: S3 Secret Key | String | ✔ | The AWS s3 Secret Key

##### Note
> To learn who to configure specific email providers check the [[How Tos|HowTos]] section.