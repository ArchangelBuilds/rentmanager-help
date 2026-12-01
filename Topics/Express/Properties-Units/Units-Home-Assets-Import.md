# Import Units and Home Assets

Source: https://rmxhelp.rentmanager.com/Topics/Express/Properties-Units/Units-Home-Assets-Import.htm

The importing tool allows you to pull in large amounts of data into Rent Manager at one time via a comma-separated values (CSV) file or other file type that uses supported delimiters. The file is first prepared outside Rent Manager using a program such as Microsoft Excel or Notepad, which contains rows of data representing the information that matches to designated Rent Manager fields. This greatly reduces the amount of time spent on data entry, especially when first setting up your Rent Manager database, or during routine additions that require a lot of new data, such as acquiring a new property.

 When importing lot units and home-type assets for your manufactured home properties, you can simultaneously add new lot unit and home-type asset records in Rent Manager .

 Related Privileges

 Group
 Privilege
 Column

 Importing

 Import Units

 Enabled

 Import Assets

 Enabled

 Properties / Units

 Units

 Add, View, Edit

 Asset Management

 Manage Assets

 Add, View, Edit

 For more information, refer to Control User Access .

 Step 1: Prepare Import File

 Before beginning the import process, prepare an import file (sometimes called a flat file or data file) outside of Rent Manager . The most common file type used for importing is a comma-separated values (CSV) file, and examples in this section are based on that file type. The following file types are accepted for importing:

 -
 Comma-separated values (CSV)

 -
 Text (TXT)

 -
 Tab-separated (TAB)

 -
 Intuit Interchange Format (IIF)

 Data in your import file should be organized with each row as a separate entity and each column containing information relevant to that entity. For example, an import of lot unit and home-type asset data is displayed with each row representing a different lot unit and it's linked home-type asset and each column representing information about that lot unit and home-type asset.

 Required Fields

 In order to import new lot units and home-type assets, the following fields are required:

 -
 Home Asset Name

 -
 Home Asset Type

 -
 Unit Name

 -
 Unit Type

 Lot Unit and Home-Type Asset Field Descriptions

 You can import values into any Rent Manager lot unit field. As long as your import file meets the field requirements above, you can include as many or as few additional fields of your choice.

 The following fields can be added as columns to import lot unit information:

 Field
 Description

 Bathrooms

 The number of bathrooms within the unit.

 Bedrooms

 The number of bedrooms within the unit.

 City

 The city as listed on the unit details page's Addresses tile.

 Comment

 If applicable, enter a note about the unit.

 Default Address Type

 One of the unit address types to be the default address type for the unit. The value must match an existing unit address type in Rent Manager .

 Display

 The color the unit displays as in various areas of Rent Manager , as listed on the unit details page's Display Color field.

 If the color name entered is not in Rent Manager , the unit is assigned the default color.

 Floor

 The floor on which the unit is located. Entries must match one of the floors created in Rent Manager . For more information, refer to Floors (Page) .

 Market Rent

 The average rent amount for units of the same type and size in the same area.

 Market Rent Start Date

 The date on which the market rent amount goes into effect.

 Marketing

 If this unit is going to be individually marketed online using an internet listing service (ILS) such as Zillow or Trulia, enter Yes or True in this field to enable unit-level marketing. If the unit's property is using property-level marketing or you are not using ILS online marketing, enter No or False .

 More Information

 Note that many ILS sites no longer accept unit-level marketing data for individual units and it is strongly recommended that you use property-level marketing. For more information, refer to Unit Marketing Setup (Pop-Up) and Property Marketing Setup (Pop-Up) .

 Max Occupancy

 The maximum amount of tenants who can live in this unit at one time.

 Postal Code

 The postal code as listed on the unit details page's Addresses tile.

 Property Short Name

 The property's Short Name , displayed on Property details page, which is used to match units to existing properties.

 Rent Amount

 The amount that tenants at this unit pay in rent. This information is imported as a unit-level recurring charge using the property's associated Rent Charge Type defined on the property's details page. If multiple rent charge types are defined, the information is imported as the first unit-level recurring charge established for the property.

 Site Classification

 If the unit is linked to a property with the Manufactured Housing property type, the unit's site classification Custom Name , as displayed on the Homeowner Statuses & Site Classifications page. For more information, refer to Homeowner Statuses & Site Classifications .

 If the import method is Add New Unit   and the unit's associated property has the Set site classification automatically field unchecked, this field is required. Conversely, if the unit's associated property has Set site classification automatically field checked, this field cannot be imported. For more information, refer to Automate Site Classifications .

 Site Classification Start Date

 If the unit is linked to a property with the Manufactured Housing property type, the date on which the unit's site classification takes effect. If no value is entered, the date of the import is used.

 Square Feet

 The total square footage of the unit.

 State

 The state as listed on the unit details page's Addresses tile.

 Street

 The street as listed on the unit details page's Addresses tile.

 Street 2

 If applicable, the second street address as listed on the unit details page's Addresses tile.

 Unit Default Security Deposit

 The total security deposit amount tenants are charged for the unit.

 Unit Name

 The unit's official name throughout Rent Manager .

 Unit Type

 The unit type to classify this unit. The value must match an existing unit type in Rent Manager . For more information, refer to Unit Types (Page) .

 User Defined Field

 Any unit-type user defined fields (UDFs) can be added as their own column. For more information, refer to Unit User Defined Fields (Pop-Up) .

 More Information

 Because you can only import new units with home assets for manufactured home properties, it is advised that you do not select any of the fields for RV/campground properties. Any data in columns with a RV/campground field ( Amps , Length , Width , Slide Outs , Pull-Through , and Prohibited Equipment ) are not imported to Rent Manager .

 The following fields can be added as columns to import home-type asset information:

 Field
 Description

 Home Allow Leasing

 If the asset is able to be rented by tenants and has a Community Owned homeowner status, enter Yes or True . If the asset is not able to be rented, or does not have a Community Owned homeowner status, enter No or False .

 If Home Track Financials is set to No or False , this field must also be entered as No or False .

 Home Asset Manufacturer

 The name of the company that makes the home asset.

 Home Asset Name

 The desired name of the home asset as it displays in Rent Manager .

 Home Asset Status

 The classification of the home asset. This is imported to the Home Status History tile on the home asset's details page. For more information, refer to Asset Status History (Pop-Up) .

 Home Asset Status Comment

 An internal note for users about the status of the home asset. This is imported to the Home Status History tile on the home asset's details page.

 Home Asset Status From Date

 The date on which the home asset was placed in its current status. This is imported to the Home Status History tile on the home asset's details page.

 Home Asset Type

 The exact classification of the home asset, such as Manufactured Home or Modular Home . For more information, refer to Asset Types (Page) .

 Home Bathrooms

 If your home asset is a manufactured home, provide the number of bathrooms within the asset.

 Home Bedrooms

 If your home asset is a manufactured home, provide the number of bedrooms within the asset.

 Home Comment

 An internal note for users about the home asset.

 Home Dimensions

 The length and width, entered in LxW format, of the home asset (e.g., 24x10 ).

 Home Financial Property

 If Home Track Financials is set to Yes or True , enter the Short Name of the property that is used to track the home asset's financial activity.

 Home Has Service Agreement

 If the home asset comes with a service agreement, enter Yes or True . If there is no service agreement, enter No or False .

 Home Lienholder

 The name of the financial institution that retains legal claim to the home asset until the loan associated with the Loan Number is paid off. This is imported to the Lienholder field on the home asset's details page.

 Home Loan Number

 The number assigned to the loan by the lender. This is imported to the Loan Number field on the home asset's details page.

 Home Location From Date

 The date on which the home asset was first moved to the location, in the MM/DD/YYYY format. The date must be on or between the Service Life Start and Service Life End dates.

 Home Location To Date

 The final date on which the home asset was at the location before being moved to another location, in the MM/DD/YYYY format. The date must be on or between the Service Life Start and Service Life End dates.

 Home Manufactured

 The date, entered in the MM/DD/YYYY format, the home asset was constructed.

 Home Market Rent

 If Home Allow Leasing is set to Yes or True , enter the amount to charge for renting this home asset. This is imported to the asset's details page in the Market Rent field.

 Home Market Rent Start Date

 The date on which the market rent amount goes into effect. This is imported to the home asset's View Market Rent pop-up in the From Date column.

 Home Model

 The asset's model name or number.

 Home Next Maintenance Date

 The due date, entered in the MM/DD/YYYY format, of the next maintenance date for the home asset.

 Home Purchase Date

 The date, entered in the MM/DD/YYYY format, when the home asset was purchased.

 Home Purchase Price

 The amount that was paid for the home asset.

 Home Sale Price

 The amount that you charge to sell this home asset.

 Home Serial Number

 The home asset's serial identification number.

 Home Service Expiration

 The date, entered in the MM/DD/YYYY format, on which the home asset's service agreement expires.

 Home Service Life End Date

 The date, entered in the MM/DD/YYYY format, when the home asset was taken out of service or is scheduled to be taken out of service.

 Home Service Life Start Date

 The date, entered in the MM/DD/YYYY format, when the home asset was put into service.

 Home Service Period

 The number of months between maintenance sessions.

 Home Square Footage

 If your home asset is a manufactured home, provide the total square footage of the asset.

 Home Title Status

 The exact title status of the home asset. For more information, refer to Asset Title Statuses (Page) .

 Home Track Financials

 Enter Yes or True to track financial and transactional records for this home asset. If financial information is not tracked for this asset, enter No or False .

 Home User Defined Field

 Any home asset-type user defined fields (UDFs) can be added as their own column. For more information, refer to Asset-Type User Defined Fields (Pop-Up) .

 Home Vendor

 The name of the vendor responsible for maintenance to this home asset.

 Home Warranty Expiration Date

 The date, entered in the MM/DD/YYYY format, on which the home asset's warranty expires.

 Home Warranty Info

 An internal note for users about the home asset's warranty.

 Homeowner Status

 The classification of the home-type asset. This is imported to the Homeowner Status field on the asset's details page. Homeowner statuses must match one of the system defined statuses.

 Homeowner Status Start Date

 The date on which the home-type asset status started. This is imported into the Date field on the asset's details page. The date entered must be between the Service Life Start and Service Life End date and cannot have the same start date as another status for the same asset. If a date is not specified during import, the current date is used.

 Step 2: Begin the Import

 To import lot units and home-type assets, do the following:

 -
 Go to arrow_forward Administration , then go to Import arrow_forward Import Records arrow_forward Import Units .
The Import Units Settings pop-up displays.

 -
 Select one of the available options and click Next .

 Option
 Description

 Import without using template

 Proceed to importing the file without using preestablished settings.

 Import using template

 Use a previously created template, which allows you to use the options established during a prior import. In the available drop-down list, select which template to use.

 -
 In the File Name field, click Upload File to select the data file to import. Then, click Next .

 -
 In the Add or Update section, select Add New Units and click Next .

 More Information

 If you need to update information for existing units or existing home assets, you must update these entities separately. For more information, refer to Import Units and Import Assets .

 -
 In the Property field, select the manufactured housing-type property to apply the imported records.

 -
 To create homes for every unit in this import using the Home Asset Name and Home Asset Type you supply in each row of your import file, check Create new homes .

 -
 Click Next .
The pop-up closes and the Import Units page displays.

 Step 3: Configure Import File for Rent Manager

 In the Import Settings section, you may view or edit the previously entered default values to apply to the imported accounts or records. In the Details section's File Name field, you can view the currently selected import file, or click Upload Files to select a different import file. If you have selected a valid, readable file, its data is displayed in a preview on the lower half of the page.

 To continue importing, do the following:

 -
 In the Field Settings section, select an option for the available fields described below.

 Field
 Description

 Delimited Fields

 The character used to mark the beginning and ending of the columns of data.

 Generally, CSV files use commas, TXT files use spaces, and TAB files use tabs. If the data displays incorrectly in the preview, you can select each character option until the data displays correctly.

 Fixed Length Fields

 Tells the import tool to interpret your source file based on specific character positions, rather than a delimiter (comma, tab, pipe, etc.) that marks where one field ends and the next begins.

 Text Qualifier

 If your import file uses a delimiter that can be found within the actual text data, you may need to surround that data in quotation marks or apostrophes to indicate that it is all part of one data column. This is not commonly needed for CSV files, but may be necessary for simpler formats such as TXT files.

 For example, while importing properties, if you use spaces as the delimiter in a TXT file and a property name is two words, you would need to use a text qualifier to indicate that both words apply to the property Name column.

 In the image above, the property name Willow Bridge was not entered in quotation marks. Because the delimiter used for the TXT file is spaces, the property name was split into two separate columns. As a result, all data after is shifted one column over and the imported data cannot be matched accurately.

 None

 Column data is separated only by the selection in the Delimited Fields field.

 Quote

 Column data is first separated by quotation marks ("), then by the selection in the Delimited Fields field.

 Apostrophe

 Column data is first separated by apostrophes ('), then by the selection in the Delimited Fields field.

 -
 In the Begin import from line field, enter the starting line number from which information should be imported. For example, if the first row in your import file has old or irrelevant data you do not want to import, enter 2 to start the import from the second line of data. Empty rows are ignored.

 -
 If the line on which the import begins (as specified above) contains field names or column headers, check Line # is a header . This helps Rent Manager automatically match columns and fields and can save time by requiring less manual input for matching fields.

 Step 4: Match Data Fields

 Now that Rent Manager is configured to read your import file, you can begin matching columns from your import file to specific fields in Rent Manager . Columns that you need to manually match display in orange and are labeled Not Matched . If you checked Line # is a header , columns that matched to your header titles display in green and are labeled Import Ready .

 To match columns to their associated Rent Manager fields, do the following:

 -
 In the Details section, click an orange column labeled Not Matched .

 -
 Select information for the available fields described below.

 Field
 Description

 Match To

 The Rent Manager field where the data in this column should be imported.

 Handling

 Some Rent Manager fields require further specification, such as address information or user defined fields (UDFs). If no handling is needed, this field is disabled.

 For example, if the Match To field has Postal Code selected, you must select the address type to which that postal code information applies. For most UDFs, set the Match To field to User Defined Field , then in the Handling field, select the specific UDF where the column data belongs.

 The column name populates with the selected field and the label changes to Import Ready in green.

 -
 Repeat for every orange column labeled Not Matched until all columns you wish to import are correctly matched to the appropriate fields. Only green columns labeled Import Ready will be imported.

 -
 On the left, all rows of data are selected by default. If there are any rows you do not wish to import, uncheck the row(s).

 More Information

 If you are matching to fields with system-defined options or user defined fields with set values, the data in your import file must match Rent Manager 's field options exactly (including spaces).

 -
 In the Details section's Required Columns field, verify that all Rent Manager fields in the list have been matched to their associated column. Required fields that have been matched display a display a , while unmatched fields are followed by an asterisk (*). All Required Columns must be matched in order to proceed.

 -
 Click Next .
The Import Review page displays.

 Step 5: Review and Complete Import

 On this page, you can review the information before you import it into Rent Manager and, if needed, make any edits or corrections. Once you have verified the information is correct, click Import .

 Your data is imported, and a summary of the import displays in the Import Result column. Rows listed as Success in green were successfully imported. Any rows that failed to import are listed in red with an error that displays why that row could not be imported.

 For any rows that failed to import, correct the data in your import file, restart the import process, and select only the rows that failed to import in the previous attempt.

 More Information

 You can use importing templates to save time and use the same importing settings during future imports of the same type. To create an importing template based on the import you just performed, on the action bar, click .
