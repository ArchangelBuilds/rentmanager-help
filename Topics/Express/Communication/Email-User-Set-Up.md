# Set Up User Email

Source: https://rmxhelp.rentmanager.com/Topics/Express/Communication/Email-User-Set-Up.htm

If you send emails from Rent Manager using the email setup in system preferences, you can override those settings to display your own email address in personal preferences. You can either set your system email account email to display your name followed by <email@rentmanager.com> or, when using an external server, connect to your email account to use it in place of the system email account. In addition, system preferences determine whether features like email reply tracking are used with your emails. Email reply tracking affects if replies to your emails pull into Rent Manager .

 Step 1: Customize System Email Account

 In your personal preferences, you can determine the name and email address you want to display on emails sent from your Rent Manager account that is set up in system preferences.

 To customize your system email account and set up additional email account, go to   arrow_forward   Administration , then go to Preferences arrow_forward Personal Preferences arrow_forward Email Settings .
The Personal Preferences: Email Settings page displays.

 System Email Connected with Rent Manager Default Server

 If your system email account is connected to the Rent Manager default server in system preferences, in the Email Settings section, enter the information in the following fields. Then, click Save .

 Option
 Description

 From Email

 The email address to which replies to emails sent through Rent Manager by the user are rerouted.

 More Information

 Alternatively, you can determine which email address replies should be redirected to system-wide through system preferences, or on each individual email. If you use either of the alternatives, the email you enter is used instead of what is entered in the Default From Email field.

 Redirect email replies per
 Description

 Email

 Each email contains its own From Address field at the top of the Send Email pop-up to enter or change the email address as necessary. For more information, refer to Send an Email .

 Rent Manager Database

 In system preferences, under Email Settings , locate the field labeled Default From Email . For more information, refer to Email Settings (System Preferences) .

 From Name

 The name that displays on outgoing emails sent from your Rent Manager system account, followed by <email@rentmanager.com> . At the top of the Send Email pop-up, the name entered here automatically populates the From Name field.

 More Information

 Alternatively, you can determine which name should display on each individual email. At the top of the Send Email pop-up, each email contains its own From Name field to enter or change the name that displays on the email as necessary. For more information, refer to Send an Email .

 System Email Connected with Modern Authentication

 If your system email account is connected to a Google email, in the From Name field, enter the name you want displayed on emails sent from your Rent Manager system account. Then, click Save . This field is not available if your system email account is connected to a Microsoft email.

 System Email Connected with SMTP

 If your system email account is connected to an external email provider using Simple Mail Transfer Protocol (SMTP), customize your system email account by entering information in the following fields. Then, click Save .

 Option
 Description

 From Email

 The email address to which replies to emails sent through Rent Manager by the user are rerouted.

 Depending on your email provider established in system preferences, this option may be read-only.

 More Information

 Alternatively, you can determine which email address replies should be redirected to system-wide through system preferences, or on each individual email. If you use either of the alternatives, the email you enter is used instead of what is entered in the Default From Email field.

 Redirect email replies per
 Description

 Email

 Each email contains its own From Address field at the top of the Send Email pop-up to enter or change the email address as necessary. For more information, refer to Send an Email .

 Rent Manager Database

 In system preferences, under Email Settings , locate the field labeled Default From Email . For more information, refer to Email Settings (System Preferences) .

 From Name

 The name that displays on outgoing emails sent from your Rent Manager system account, followed by <email@rentmanager.com> . At the top of the Send Email pop-up, the name entered here automatically populates the From Name field.

 Depending on your email provider established in system preferences, this option may be unavailable.

 More Information

 Alternatively, you can determine which name should display on each individual email. At the top of the Send Email pop-up, each email contains its own From Name field to enter or change the name that displays on the email as necessary. For more information, refer to Send an Email .

 Override system default credentials

 Select to use your user-specific email credentials for your company's SMTP email provider, then enter your credentials in the available fields below.

 Related Preferences

 This setting is available only if, in system preferences, you have established a connection using Connect to SMTP Provider and the setting Allow users to override system default credentials in Personal Preferences is enabled. For more information, refer to Email Settings (System Preferences) .

 Username

 The username for your user-specific email account associated with your company's SMTP email provider. This is typically the email address.

 Password

 The app password generated by your email client for the email account entered in the Username field. An app password is a unique account password that provides a secure way to give outbound email access without requiring a personal password.

 Warning

 Depending on your email client and its settings, you may need assistance from your IT representative or administrator to generate an app password.

 Test Connection Email

 The email address used as the recipient when testing your SMTP connection. Click Test Connection to test your SMTP connection. If successful, the test email can be seen in the inbox of the email address entered in this field.

 Step 2: Set Up an Additional Email Connection

 You can set up an additional email account in Rent Manager in your personal preferences in the Other Email Account section. The additional email can be set up with a provider that uses Modern Authentication (e.g., Google or Microsoft), or with an external provider through SMTP.

 Related Preferences

 The option to add an additional email account is available only if, in system preferences, Allow users to add an email account in Personal Preferences is checked. For more information, refer to Email Settings (System Preferences) .

 More Information

 If you add an additional email address, you can select which email account to use as the default sender address for outgoing emails. Check Make Default on the tile you wish to use as the default email.

 Set Up Email with Modern Authentication

 To add email account in your personal preferences with a provider that uses Modern Authentication, in the Other Email Account section, click either the Microsoft or Google provider. Then, complete the email provider's authentication process in the pop-up window that displays. After completing the authentication, click Save .

 Set Up Email with SMTP Provider

 To add an email account in your personal preferences through SMTP, in the Other Email Account section, click Connect to SMTP Provider . Enter information in the following fields that display in the SMTP Information pop-up. Then, click Save .

 Setting

 Description

 Mail Server (SMTP)

 The server used by your email provider to send and receive email correspondence.

 More Information

 Your email provider may be different from your email client. For example, you may use GoDaddy as your email provider, but use Outlook for your email client.

 Mail Port (SMTP)

 The port number for the external server entered in the Mail Server (SMTP) field. The standard mail port for SMTP is 587 . The port defines a direction for the data being transferred.

 More Information

 In the rare occurrence that port 587 does not work, try using mail port 2525 . You may need assistance from your IT representative or administrator to test your port connection using the telnet command in the Windows or Mac operating systems.

 Enable Encryption (via STARTTLS)

 A command that tells the receiving end that the email data needs to be encrypted and checks for encryption support. If supported, the email is sent and the receiving end handles the encryption.

 Enable SMTP Authentication

 The system default email account used for emails from Rent Manager when using an external provider.

 Username

 The username for the email account to use as the system default email account. This is typically the email address.

 Password

 The app password generated by your email client for the email account entered in the Username field. An app password is a unique account password that provides a secure way to give outbound email access without requiring a personal password.

 Warning

 Depending on your email client and its settings, you may need assistance from your IT representative or administrator to generate an app password.

 Test Connection Email

 The email address used as the recipient when testing your SMTP connection. Click Test Connection to test your SMTP connection. If successful, a test email is sent to the inbox of the email address entered in this field.

 Use Proxy from internet access in Rent Manager

 This is available for email accounts or servers that require third-party connections to be passed through a proxy server instead of connecting to them directly.

 Proxy Server

 The name or IP address used to connect to the proxy server provided by your IT representative or administrator.

 Proxy Port

 The port number for the server entered in the Proxy Server field.

 Next Steps

 At this point, you can start sending emails using your email account in Rent Manager . Go to   arrow_forward Communication arrow_forward Email arrow_forward Email Center to view received emails or send additional correspondence.
