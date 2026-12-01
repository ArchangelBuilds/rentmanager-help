# Export Corrected Vendor 1099

Source: https://rmxhelp.rentmanager.com/Topics/Express/Taxes/Vendors-1099-Export-Corrected.htm

If you are required by the IRS to produce 1099 tax forms for your vendors, you can export and save the forms as text (TXT) files to a location on your computer or network. These files are for use with the IRS Filing Information Returns Electronically (FIRE) system, which is different from the Information Returns Intake System (IRIS) filing portal and uses a separate Transmitter Control Code (TCC). If you submitted incorrect information on a 1099 generated from Rent Manager , you can quickly generate a corrected form using the Export Corrected 1099 page.

 The corrected 1099 file should then be sent to the IRS by the IRS-mandated deadline(s).

 Related Privileges

 Group
 Privilege
 Column

 Payables

 Export 1099

 Enabled

 For more information, refer to Control User Access .

 Step 1: Select Export Options

 To export your corrected 1099 forms, do the following:

 -
 Go to arrow_forward Payables arrow_forward General arrow_forward Export Corrected 1099 .
The Export Corrected 1099 page displays.

 -
 Confirm you have the details listed on the Getting Started page, then click Next .

 -
 On the Export Options tab, select an option in each of the following fields:

 Field
 Description

 Which tax year will be used for the export?

 The year for which you are exporting corrected 1099 information.

 Which type of information return are you correcting?

 Select the Vendor 1099 option.

 More Information

 To export corrected 1099s for owners, this process must be done separately. For more information, refer to Export Corrected Owner 1099 .

 -
 Click Next .

 Step 2: Enter Transmitter Information

 On the Transmitter Information tab, enter details about the person or company sending the corrected 1099 export file to the IRS. Then click Next .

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

 Step 3: Enter Payer Information

 On the Payer Information tab, in the On the original export file, were properties grouped under a single payer? field, select Yes or No to indicate how the properties were grouped in the original file.

 The available fields vary depending on the option you select. Enter information into the available fields, then click Next .

 Group Properties Under a Single Payer

 If you selected Yes , you must select which payer is used for this export or manually enter the details for the payer's information. Select one of the following options:

 Options
 Description

 Transmitter Info

 The details you entered on the Transmitter Information tab display and are read-only. If you need to update this information, select the Transmitter Information tab to return to those details.

 Management Company

 The information from the management company property displays. The information that populates here pulls from the same fields as selecting Copy From Management Company on the Transmitter Information tab, but can be edited as needed.

 Manual Entry

 No information populates in the available fields. You must enter the values for each field manually.

 Do Not Group Properties Under a Single Payer

 If you selected No , you must establish which property fields were used for the payer records. Enter information in the available fields described below.

 Field
 Description

 Payer Name Source

 Determines the payer's name on the exported 1099 is pulled from. The available options are described below.

 Property Name

 Use the value entered in the Full Name field from each property's details page.

 User Defined Field

 Use the value entered in a property-type user-defined field (UDF) from each associated property. In the UDF field, select the UDF to pull information from.

 Phone Number Source

 Determines the payer's phone number on the exported 1099 is pulled from. The available options are described below.

 Property Default Number

 Use the phone number marked at Default on the property's details page.

 Phone Number Type

 Use the phone number from one of the phone number types on the property's details page (e.g., Office , Billing ). Each phone number type added in Rent Manager displays as an option in the drop-down list. For more information, refer to Phone Number Types (Page) .

 User Defined Field

 Use the value entered in a property-type UDF from each associated property. In the UDF field, select the UDF to pull information from.

 Address Type Source

 Determines the payer's address on the exported 1099 is pulled from. The available options are described below.

 Property Default Address

 Use the address marked at Default on the property's details page.

 Property Billing Address

 Use the address marked at Billing on the property's details page.

 Address Type

 Use the address from one of the address types on the property's details page (e.g., Primary , Secondary ). Each address type added in Rent Manager displays as an option in the drop-down list. For more information, refer to Address Types (Page) .

 Step 4: Select Property

 On the Property Selection tab, select the property or properties associated with the original file you are correcting. Then click Next .

 The following fields display based on the option you selected in the On the original export file, were properties grouped under a single payer? field on the previous tab:

 Option Selected
 Description

 Yes

 In the Which properties are associated with the corrections? field, select each property for which to include corrected 1099 transaction data.

 Alternatively, select a property Group from the drop-down list to include all properties in that group only.

 No

 In the Which property is associated with the corrections? field, select the singular property for which to include corrected 1099 transaction data.

 To display properties that are not currently active in Rent Manager in the drop-down list, check Inactive Properties .

 Step 5: Select Vendor

 On the Vendor Selection tab, in the Which vendor requires corrections? field, select the vendor for whom you are submitting a corrected 1099. Then click Next .

 More Information

 As of tax year 2025, Excess Golden Parachute Payments can no longer be filed using the FIRE system. Consequently, vendors with that 1099 Category selected do not display. To report corrections to such payments, speak with your accountant about alternative filing methods, such as the IRIS system.

 Step 6: Select Correction Type

 On the Correction Type tab, in the What information needs to be corrected?  field, check each option that has information to be corrected on the 1099 . Then click Next .

 Step 7: Enter Original File Information

 On the Original File tab, enter information as it was on your original file to ensure that Rent Manager correctly matches fields. Then click Next .

 The fields that display on this tab depend on the options you select on the Correction Type tab. Some options do not require you to enter original file information.

 Step 8: Enter Corrected Information

 On the Correction File tab, enter corrected information as it should display on the new 1099 form. Then click Next .

 The fields at the top are for providing correct information. Depending on the information you were required to add on the Original File tab, the fields at the bottom may request additional information for filing (but are not part of the correction). The fields that display on this tab depend on the options you select on the Correction Type tab.

 Step 9: Review Summary

 On the Summary tab, verify your information and download the file.

 -
 Review the information in each field to verify that it is accurate.

 More Information

 To export this file as a test file than can be sent to the IRS during their specified testing date range, check Generate Test File . For more information, refer to the IRS website .

 -
 In the File Name field, enter a name for your corrected 1099 export file.

 -
 Click Download File to save the corrected 1099 file to your downloads folder.

 - On the Print Export Summary , if you would like to generate a printable summary report of the export options you selected, click Yes .
