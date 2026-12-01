# Create a Signable Document Template

Source: https://rmxhelp.rentmanager.com/Topics/Express/Communication/Letters/Signable-Templates-Add.htm

Signable documents are personalized forms delivered electronically to tenants, prospects, or owners for their signature. These documents are created as letter templates or PDFs with signature and initial fields, along with optional checkboxes and drop-down menus that can be linked to specific Rent Manager data. You can send rental agreements, lease addenda, and other important documents to tenants and prospects via Tenant Web Access (TWA) , or provide management agreements and tax form verifications to be signed by owners via Owner Web Access (OWA) .

 Related Privileges

 Group
 Privilege
 Column

 Letter / Email Templates / Reports / Packets

 Letter / Email templates / packets

 View

 Additionally, you need the Add column selected for each signable template-type you wish to create (e.g., Owner templates / packets ).

 For more information, refer to Control Letter / Email Template Access .

 Option 1: Signable Letter Template

 You can create a signable template by creating a letter template and then adding signable fields to the template. A letter template allows you to utilize Rent Manager scripting to add dynamic scripting commands and generate customized content for each recipient, such as addressing each tenant by the name listed on their account.

 More Information

 To use an existing letter template as a signable template, you can do so from the letter template's details page by checking Make Signable at the top. You will then be prompted to update the letter template settings before you add your signable fields. Refer to the headings below for establishing settings and adding signable fields.

 Alternatively, you can import a document from your computer or from the online template library. From the Letter/Email Templates page, click the drop-down arrow next to Import and select Import From Online Template Library . For more information, refer to Online Template Library (Page) .

 Create the Signable Letter Template

 To create a new letter template to use as a signable document, do the following:

 -
 Go to arrow_forward Communication arrow_forward Signable Documents arrow_forward Signable Templates .
The Signable Templates page displays.

 -
 Click Add Template .
The Add Signable Template pop-up displays.

 -
 Enter or select information in the following fields:

 Field
 Description

 Type

 The entity for which the signable document is intended (i.e., Owner , Owner Prospect , Prospect , or Tenant ).

 Number of Signers

 The number of people that are required to sign this document. This should indicate the number of individuals; as there may be a larger total number of signature fields.

 Show labels for signatures

 If checked, displays labels beneath the signature fields in the template to distinguish between multiple signers. Then in the available text boxes, enter the alphanumeric label for each signer, such as Occupant 1 and Occupant 2 .

 These labels do not display to recipients when signing documents in Tenant Web Access (TWA) or Owner Web Access (OWA) .

 -
 Click Add .
The signable letter template's details page displays.

 Add Signable Fields

 Once you have created your signable letter template or after establishing the settings of an existing signable letter template, you can add the signature fields. You can also add other interactive options for the signer(s) such as checkboxes or date selections.

 The template must have at least one Signature Block or Initial Block for the recipient(s) to fill out on the document. If you entered 2 or higher in the Number of Signers field, when you add a signature block or initial block, blocks are created for each signer, grouped together, and indicated by a specific color.

 To add signer fields to a signable letter template, do the following:

 -
 In the left column for insertable fields, under the Signatures group, click and drag at least one of the following insertable fields onto the template:

 Option
 Description

 Signature Block

 Allows the recipient(s) to type their name as a digital signature when completing the document.

 Initial Block

 Allows the recipient(s) to enter their initials as a digital signature when completing the document.

 For more information about adding signature blocks and other signable document fields, refer to Insertable Fields for Signable Document Templates .

 -
 Add any additional insertable fields for signatures, preparer input, or signer input as needed. Click and drag each field block (or field group if there are multiple signers) to reposition it. To edit the settings of an insertable field on a letter template, right-click the field block.

 -
 Click Save .
The Letter/Email Template Settings pop-up displays.

 Establish Settings and Assign Users

 Each signable document has its own settings and permissions. To updates these settings for this signable letter template, do the following:

 -
 In the General section, enter or select information in the following fields:

 Field
 Description

 Name

 A unique name to identify the signable template, such as Rental Agreement - 2 Signers .

 Folder

 The folder where the letter template is stored on the Letter/Email Templates page.

 Description

 A brief summary or explanation about the letter template's content and/or when to use the letter template. This is for internal reference and does not display to recipients.

 Users

 The user(s) and/or user role(s) that have access to this signable letter template.

 By default, ***All Users is selected and grants all current and future users access to the template. To limit access to this template, uncheck ***All Users and select each user or user role in the list that can publish this template.

 History/Note Category

 The category assigned to the history/note item created when using this template. If left blank, no category is assigned to the history/note item.

 -
 To make this letter template available in additional areas of Express , in the Format section, check Letter Template . This makes the letter template available to select when writing letter batches and when using the arrow_forward Write Letters menu for an individual account. Additionally, it makes the template available using the right-click menu in Rent Manager 12 .

 -
 If you are updating an existing letter template to be signable, in the Signer Settings section, enter information in the following fields.

 Field
 Description

 Number of Signers

 The number of people that are required to sign this document. This should indicate the number of individuals; as there may be a larger total number of signature fields.

 Show labels for signatures

 If checked, displays labels beneath the signature fields in the template to distinguish between multiple signers. Then in the available text boxes, enter the alphanumeric label for each signer, such as Occupant 1 and Occupant 2 .

 These labels do not display to recipients when signing documents in Tenant Web Access (TWA) or Owner Web Access (OWA) .

 More Information

 If you created a new signable letter template, the Signer Settings section displays as read-only during this step because it was already established at the start. If you need to update the number of signers or labels at a later date, you can do so from the letter template's details page by clicking Settings .

 If you make any changes to the Number of Signers or label names, the signature blocks in the letter update automatically update to match when you save.

 -
 To establish additional settings for the letter template, such as printing options, filtering options, or scripts to run when generating the letter template, click Advanced . For more information, refer to Letter/Email Template Settings (Pop-Up) .

 -
 Click Save .
The letter template settings are saved and the signable letter template is updated.

 Option 2: Signable PDF Template

 A PDF is a standardized file format that includes formatted text and images. This file format allows a document to display the same across all computers, regardless of application software, hardware, or operating system. Documents must be in PDF format to be imported as signable templates.

 Create the Signable PDF Template

 To create a signable document from a PDF, do the following:

 -
 Go to arrow_forward Communication arrow_forward Signable Documents arrow_forward Signable Templates .
The Signable Templates page displays.

 -
 Click Import PDF .
The Signable PDF Import pop-up displays.

 -
 In the General section, enter or select information in the available fields described below:

 Field
 Description

 Name

 A unique name to identify the signable template, such as Property Disclaimer - 2 Signers .

 Template Type

 The entity for which the signable document is intended (e.g., Owner , Owner Prospect , Tenant , or Prospect ).

 Import File

 Click Upload File to select the PDF document from your computer or network to use as the signable template.

 Description

 A brief summary or explanation about the PDF's content and/or when to use the PDF. This is for internal reference and does not display to recipients.

 Users

 The user(s) and/or user role(s) that have access to this signable PDF.

 By default, ***All Users is selected and grants all current and future users access to the template. To limit access to this template, uncheck ***All Users and select each user or user role in the list that can publish this template.

 -
 In the Signer Settings tile, enter or select information in the available fields described below:

 Field
 Description

 Number of Signers

 The number of people that are required to sign this document. This should indicate the number of individuals; as there may be a larger total number of signature fields.

 Show labels for signatures

 If checked, displays labels beneath the signature fields in the template to distinguish between multiple signers. Then in the available text boxes, enter the alphanumeric label for each signer, such as Occupant 1 and Occupant 2 .

 These labels do not display to recipients when signing documents in Tenant Web Access (TWA) or Owner Web Access (OWA) .

 -
 Click Import .
The PDF document's details page displays.

 Add Signable Fields

 Once you have created your signable PDF template, you can add the signature fields. You can also add other interactive options for the signer(s), such as checkboxes or date selections.

 The template must have at least one Signature Block block or Initial Block for the recipient(s) to fill out on the document. If you entered 2 or higher in the Number of Signers field, when you add a signature block or initial block, blocks are created for each signer, grouped together, and indicated by a specific color.

 To add signer fields to a signable PDF template, do the following:

 -
 In the left column for Insertable Fields , under the Signatures group, click and drag at least one of the following insertable fields onto the template:

 Option
 Description

 Signature Block

 Allows the recipient(s) to type their name as a digital signature when completing the document.

 Initial Block

 Allows the recipient(s) to enter their initials as a digital signature when completing the document.

 For more information about adding signature blocks and other signable document fields, refer to Insertable Fields for Signable Document Templates .

 -
 Add any additional insertable fields for signatures, preparer input, or signer input as needed. Click and drag each field block (or field group if there are multiple signers) to reposition it. To edit the settings of an insertable field on a PDF, select the field block and click .

 -
 Click Save .
The signable PDF template is updated.

 Establish Settings and Assign Users

 Each signable document has its own settings and permissions. To updates these settings for this signable PDF template, do the following:

 -
 In the top right, click Settings .
The Edit Signable PDF Template Settings pop-up displays.

 -
 In the General section, enter or select information in the following fields:

 Field
 Description

 Name

 The unique name to identify the signable template, such as Property Disclaimer - 2 Signers . This field populates with the name you entered during the import.

 Users

 The user(s) and/or user role(s) that have access to this signable PDF. The users selected during the import are selected by default.

 Description

 A brief summary or explanation about the PDF template's content and/or when to use the template. This is for internal reference and does not display to recipients.

 Active

 If checked, the PDF template can be published to recipients as a signable document. If unchecked, the template is disabled and cannot be published, but can be reactivated at any time.

 -
 In the Signer Settings section, the fields populate with the information you entered during the import. If you make any changes to the Number of Signers or label names, the signature blocks in the PDF automatically update to match when you save.

 -
 Click Save .
The signable PDF template is updated.
