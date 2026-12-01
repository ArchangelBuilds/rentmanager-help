# Send a One-Time Signable Document

Source: https://rmxhelp.rentmanager.com/Topics/Express/Communication/Letters/Signable-Documents-Publish-One-Time.htm

Signable documents are personalized forms delivered electronically to tenants, prospects, owners, or owner prospects for their signature. When you publish (i.e., send) a signable document, the recipient(s) receive an email asking them to electronically view and sign the document(s) through either the Tenant Web Access (TWA) or Owner Web Access (OWA) portal. They also receive a notification on their TWA or OWA portal letting them know that a document is available to sign.

 For recurring signable documents, you would need to create a signable template or document packet. However, if you are publishing a signable document that is specific to the recipient(s) and that will not be used again, you can upload a PDF document and send it as a signable document a single time. This allows you to add the necessary signer fields and collect signatures without needing to add a signable template that is not going to be used again.

 For instructions on sending signable documents using signable templates and document packets, refer to Send Signable Documents .

 Related Privileges

 Group
 Privilege
 Column

 Letter / Email Templates / Reports / Packets

 Letter / Email templates / packets

 View

 Edit merged documents

 Enabled

 Publish document packets

 Enabled

 Signable templates

 Add, View, Edit

 For more information, refer to Control User Access .

 Step 1: Document Selection

 The first step in publishing signable documents is to select the type of document (tenant, owner, and so on), the account associated with the recipient, and the PDF document.

 To select a PDF document, do the following:

 -
 Go to arrow_forward Communication arrow_forward Signable Documents arrow_forward Signable Documents .
The Signable Documents page displays.

 -
 Click Publish New Document .

 -
 In the Select Document section, select from the following options:

 Option
 Description

 Type

 The entity type that determines what displays in the Select Account field.

 Select Account (Owner, Owner Prospect, Prospect, Tenant)

 The name of the recipient to whom the signable document is sent.

 -
 In the Select Document field, click Add New PDF Document at the bottom of the drop-down list.
Your device's file manager displays.

 -
 Select the PDF file you wish to send from your computer or network.

 -
 Click Next .
The Signer Settings pop-up displays.

 Step 2: Add Signable Fields

 The next step is to establish the number of people who need to sign the document and add the signature fields. You can also add other interactive options for the signer(s), such as checkboxes or date selections.

 To add signable and insertable fields, do the following:

 -
 On the Signer Settings pop-up, in the Number of Signers field, enter how many people need to provide a signature for this document.

 -
 If desired, select Show labels for signatures to display labels for each signature field indicating which signer the field is for. These labels are visible only when adding fields.

 -
 When finished setting the number of signers, click OK .
The Signer Settings pop-up closes.

 -
 From the Insertable Fields list, drag and drop at least one Signature Block or Initial Block onto the document preview and enter information in the following fields:

 Field
 Description

 Name

 The unique identifier for the signature/initial block(s). Each signer must sign/initial every block.

 Format

 Determine whether the grouped signature/initial blocks display next to each other ( Row ) or on top of each other ( Column ).

 This option displays only if you entered 2 or higher in the Number of Signers field and have the blocks grouped together.

 Field Size

 Determine the size of the signature/initial block.

 Ungroup Signatures

 If you entered 2 or higher in the Number of Signers field, a block is created for each signer and grouped together. To place each signature/initial block individually, select this option. To regroup the blocks, click Group Signatures .

 If the document has only one signer, this option does not display.

 -
 Add any additional signature, preparer, or signer fields. For more information, refer to Insertable Fields for Signable Document Templates .

 -
 Click Next .

 Step 3: Set Up Signatures

 The next step is to determine which of the contacts associated with the account should sign the document(s).

 To add the signers, do the following:

 -
 Select each contact on the recipient's account who should sign the document(s). By default, all contacts are selected. There cannot be more signers than there are signature/initial blocks in the document.

 -
 Optionally, to add an additional recipient, click Add Signer , check the box, and enter the recipient's Email address. To add an additional recipient to all documents, click Add Signer to All and enter the recipient's Email address in the pop-up.

 -
 Click Next .

 More Information

 If your document contains an Ask preparer field, the Edit Signable Document Fields tab displays. For each prompt in the Field column, enter the information specific to that recipient in the Value column, and your answers populate in the according locations in the document.

 Step 4: Preview and Publish Document

 After selecting the document's signers, you need to review and verify the information in the document(s).

 To review the document(s) and send to the recipient(s), do the following:

 -
 On the Preview and Publish tab, review the document. If you are publishing a document packet, use the Select Document to Preview drop-down list to view other documents in the packet.

 -
 If applicable, enter the following fields:

 Field
 Description

 Document Expiration

 A date to ensure the document is valid only until the date entered. The day after the date, the document is voided for all signers and no longer available to sign unless the document is published again to the recipient(s).

 Landlord Signature/Company Representative

 Related Privileges

 Group
 Privilege
 Column

 Letter / Email Templates / Reports / Packets

 Sign document packets

 Enabled

 For more information, refer to Control User Access .

 Check Landlord Signature (sign by manager before publishing) or Company Representative Signature (sign by manager before publishing) to sign the document before sending it. The signature populates with the First Name and Last Name entered on your Rent Manager user account. This option is available only if a Landlord Signature or Company Representative block was added to the document.

 Warning

 It is recommended to leave this option unchecked until the document has been signed by the recipient(s), as it becomes legally binding with both the landlord and recipient(s) signatures.

 Recipient Message

 A comment that the recipient can view in Tenant Web Access (TWA) or Owner Web Access (OWA) when accessing the document.

 -
 Click Publish .
The document is published, and an email is sent to the recipient(s) informing them they have a new document to sign. The published document displays on the Signable Documents page, where you can view the recipient's progress in signing the document.
