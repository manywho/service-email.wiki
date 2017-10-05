> [Wiki](Home) ▸ **Install**

## Installing the Service

In order to install the Email Service, you will need an SMTP provider. The information that you need from your provider is in the [[Configuration]] section.

### Attachments

#### Box 

> **WARNING:** This enables access to any file inside the configured Box Enterprise from any Boomi Flow app using this service

To enable fetching attachments from Box, you'll need to authorize the "Boomi Flow (Email Service)" app inside your Enterprise, by clicking the "Authorize New App" button on [this page](https://app.box.com/master/settings/openbox) as an Enterprise administrator. Enter `ea9swafxnbqjlvor3w8relaxa90wta2r` as the API key, click "Next" and ensure the permissions shown are comfortable for your Enterprise.

When configuring the service in your flow, you'll need to supply a value for `Attachments: Box Enterprise ID`, which can be found [here](https://app.box.com/master/settings/account).

