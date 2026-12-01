# Export 1098

Source: https://rmxhelp.rentmanager.com/Topics/Express/Taxes/Loans-1098-Export.htm

If you are required by the IRS to produce 1098 tax forms for tenants who paid you interest on an owner-financed loan, you can export the forms as a text (TXT) file to submit directly to the IRS. These files are for use with the IRS File Information Returns Electronically (FIRE) system, which is different from the Information Returns Intake System (IRIS) filing portal and uses a separate Transmitter Control Code (TCC).

 The 1098 file should then be sent to the IRS by the IRS-mandated deadline(s).

 Related Privileges

 Group
 Privilege
 Column

 Loans Receivable

 Loans Receivable

 View, Edit

 For more information, refer to Control User Access .

 Step 1: Select Export Options

 To export your 1098 forms to your computer or network so that it can be sent to the IRS, do the following:

 -
 Go to   arrow_forward Receivables arrow_forward Loans Receivable arrow_forward Export 1098 .
The Export 1098 page displays.

 -
 Confirm you have the details listed on the Getting Started page, then click Next .

 -
 On the Export Options tab, in the Which tax year will be used for the export? field, select the year for which you are exporting 1098 information.

 -
 Click Next .

 Step 2: Enter Transmitter Information

 On the Transmitter Information tab, enter details about the person or company sending the 1098 export file to the IRS. Then click Next .

 To autofill the fields with information from the property set as your management company, click Copy From Management Company . This information is pulled from that property's details page. For more information, refer to Property Details (Page) .

 Related Preferences

 The management company is the property selected in the Property field of your management company settings in system preferences. For more information, refer to Management Company (System Preferences) .

 Field
 Description

 Tax ID

 The tax identification number (TIN) issued to your business by the IRS.

 If copied from the management company's information, this field populates the value from that property's Property Tax ID field.

 TCC

 The Transmitter Control Code (TCC) issued to your business by the IRS. This code must be obtained from the IRS before you attempt to submit the 1098 electronically.

 Transmitter Name

 The legal name of the entity (such as your company) transmitting the file. This must be the name associated with your TCC.

 If copied from the management company's information, this field populates the value from that property's Full Name field.

 Contact Name

 The name of the person the IRS should contact.

 If copied from the management company's information, this field populates the value from that property's Manager field.

 Contact Phone

 The associated phone number of your company or the person the IRS should contact.

 If copied from the management company's information, this field populates that property's phone number marked as Default .

 Contact Email

 The associated email address of the person the IRS should contact.

 If copied from the management company's information, this field populates the value from that property's Email field.

 Company Name

 The name of your company used for billing purposes.

 If copied from the management company's information, this field populates the value from that property's Billing Name 1 and Billing Name 2 fields.

 Street Address

 The number and street name of your company's billing address.

 If copied from the management company's information, this field populates the value from that property's address marked as Billing .

 City

 The city of your company's billing address.

 If copied from the management company's information, this field populates the value from that property's address marked as Billing .

 State

 The state of your company's billing address.

 If copied from the management company's information, this field populates the value from that property's address marked as Billing .

 Postal Code

 The ZIP or postal code of your company's billing address.

 If copied from the management company's information, this field populates the value from that property's address marked as Billing .

 Step 3: Select Properties

 On the Property Selection tab, in the Properties to Include field, select the properties for which to include loan interest data in the exported 1098 file. Then click Next .

 To display properties that are not currently active in Rent Manager in the drop-down list, check Inactive Properties . Alternatively, select a property Group from the drop-down list to include all properties in that group only.

 Step 4: Enter Lender Information

 On the Lender Information tab, select or enter the applicable lender information for this 1098. The data that populates in the available fields varies depending on the option you select, or you can opt to manually enter the required tax information.

 To establish your lender information, do the following:

 -
 In the Which lender will be used for this export? field, select the applicable lender for this 1098.

 Option
 Description

 Management Company

 The available fields below populate with information from the details page of the property marked as the management company in system preferences.

 You can manually edit the values in the fields as needed.

 Property

 Each exported 1098 form populates with information from the details page of its associated property. The available fields below do not populate information and cannot be edited. For more information, refer to Property Details (Page) .

 Owner

 Each exported 1098 form populates with information from the details page of its associated owner. The available fields below do not populate information and cannot be edited. For more information, refer to Owner Details (Page) .

 Manual Entry

 No information populates in the available fields. You must enter the values for each field manually.

 -
 After selecting your lender, verify or enter information into the available fields below. If you selected Property or Owner , skip this step, as these fields cannot be edited.

 Field
 Description

 Tax ID

 The tax identification number (TIN) issued to the lender by the IRS.

 If you selected Management Company , this field populates the value from the management company property's Property Tax ID field.

 Name

 The lender's legal name associated with the TIN.

 If you selected Management Company , this field populates the value from the management company property's Full Name field.

 Street

 The number and street name of the lender's address.

 If you selected Management Company , this field populates the value from the management company property's address marked as Billing .

 City

 The city of the lender's address.

 If you selected Management Company , this field populates the value from the management company property's address marked as Billing .

 State

 The state of the lender's address.

 If you selected Management Company , this field populates the value from the management company property's address marked as Billing .

 Postal Code

 The ZIP or postal code of the lender's address.

 If you selected Management Company , this field populates the value from the management company property's address marked as Billing .

 Phone

 The phone number for the lender.

 If you selected Management Company , this field populates the associated entity's phone number marked as Default .

 -
 Click Next .

 Step 5: Select Mortgage Insurance Charge Types

 On the Mortgage Insurance tab, in the Charge Types field, select the charge type(s) to use when calculating mortgage insurance premiums and interest data. Then click Next .

 Step 6: Select Borrower Options

 On the Borrower Options tab, select the mailing address to use for the export and whether to include values less than $600. Then click Next . Each field is described below.

 Field
 Description

 Should the borrower's mailing address be used as the property securing the mortgage?

 Select one of the options below to determine the mailing address used to secure the mortgage.

 Yes

 Use the borrower's address marked as Default , as entered on the tenant's details page. For more information, refer to Tenant Details (Page) .

 No

 Use the unit's address marked as Default , as entered on the unit's details page. For more information, refer to Unit Details (Page) .

 This uses the unit associated with the selected loan. If the tenant moves to a new unit, the loan's unit does not change.

 Should values less than $600 be excluded?

 If any tenants' interest payments did not exceed $600 in the tax year, you can select Yes to remove these loans from the export file. Otherwise, select No to include all loans regardless of how much the tenant paid in interest for the tax year.

 Step 7: Review Summary

 On the Summary tab, verify your information and download the file.

 -
 Review the information in each field to verify that it is accurate.

 More Information

 To export this file as a test file than can be sent to the IRS during their specified testing date range, check Generate Test File . For more information, refer to the IRS website .

 -
 In the File Name field, enter a name for your 1098 export file.

 -
 Click Download File to save the 1098 file to your downloads folder.

 Warning

 If any loans in the export do not have a tax ID entered in the borrower's Soc Sec # field, a warning pop-up displays to let you know those loans are excluded from the export. A tax ID must be added to the loan before you can download the file and print the export summary. For more information, refer to Loans Receivable Contacts (Pop-Up) .

 - On the Print Export Summary , if you would like to generate a printable summary report of the export options you selected, click Yes .
