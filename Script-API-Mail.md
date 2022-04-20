# Mail Settings
## active

**Description**

Switch delivery by mail on or off.

**Required:** Yes

**Default:** false

**Example**

    active: true

## sendAttachment

**Description**

Should the report be sent as an attachment or should only a notification be sent that the report was created.

**Default:** true

**Example**

    sendAttachment: true

## subject

**Description**

The subject line of the mail. 
Qlik formulas can be used for the text content.

**Required:** Yes

**Example**

    subject: My subject about the project

## mailType

**Description**

The type or mode of how the mail body text should be formatted.
*Text:* Format mail text with plain text.
*Html:* Format mail text with Html.
*Markdown:* Format mail text with markdown.
You can find information about the markdown syntax here: https://markdown.de

**Default:** Text

**Example**

    mailType: html

## message

**Description**

The text of the mail message. Qlik formulas can be used.
To use several lines of text in *text mode*, please use ''' at the beginning and end. If you need a line break in *text mode*, use the following placeholder {n}.

**Required:** Yes

**Example**

    message:
    '''
    This is a multi line
    message text.
    '''

## to

**Description**

Recipients of the report.
The recipient of the report. Multiple recipients can also be specified, separated by commas.

**Required:** Yes

**Example**

    to: yourmail@your-server.de

## cc

**Description**

The CC recipient of the report. Multiple recipients can also be specified, separated by commas.

**Required:** No

**Example**

    cc: yourmail@your-server.de,demo@your-server.com

## bcc

**Description**

The BCC recipient of the report. Multiple recipients can also be specified, separated by commas.

**Required:** No

**Example**

    bcc: yourmail@your-server.de,demo@your-server.com

## mailServer

**Description**

Hier werden alle relevanten Einstellungen zum Mailserver vorgenommen.

**Description**

All relevant settings for the mail server are made here.

**Required:** Yes

**Example**

    mailServer: 
    {
        host: mail.demoserver.net
        from: demoserver.net
        port: 587
        username: demoserveruser
        password: demoserverpassword
    }