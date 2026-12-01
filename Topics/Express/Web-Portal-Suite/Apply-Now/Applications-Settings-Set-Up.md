# Set Up Apply Now Application Settings

Source: https://rmxhelp.rentmanager.com/Topics/Express/Web-Portal-Suite/Apply-Now/Applications-Settings-Set-Up.htm

Apply Now allows prospective tenants to submit an online application and automates the process of receiving rental applications, collecting application fees, and screening prospects. To ensure that these applications are sent to the appropriate property and provide the necessary information to make a decision, you need to create application templates.

 Before sending out your Apply Now applications to prospective tenants, it is recommended that you establish all system web preferences, application settings, and fees to meet your needs.

 More Information

 You can customize application settings and fees after the application templates are created. For more information, refer to Add a Primary Application Template and Add a Sub-Application Template .

 Customize Apply Now Default Application Settings

 Related Privileges

 Group
 Privilege
 Column

 System

 Manage Default Application Settings

 Enabled

 For more information, refer to Control User Access .

 The Apply Now Default Application Settings pop-up determine the default settings for your applications. These settings apply to all applications system wide unless they are overridden at the application or property level, which is covered later in this topic. For more information, refer to Default Application Settings (Pop-Up) .

 To set your default Apply Now application settings, go to arrow_forward Rental Info arrow_forward Rental Info Setup arrow_forward Tenants/Prospects arrow_forward Default Application Settings .

 General

 These settings allow you to set up default options for processing applications, such the property association, signature requirements,

 To set up the key Apply Now settings, do the following:

 -
 Select the General tab at the top left of the pop-up.

 -
 Check Enable Apply Now .

 -
 In the General section, select the following options:

 Option
 Description

 Allow X applications to be submitted within 5 minutes (1-200)

 The maximum number of applications that you would like to be submitted within five minutes from a single IP address. The maximum that you can enter is 200 ; the default is 10 . This option is meant to protect your site from spam and denial of service attacks.

 Default Application Template

 The application template selected in Rent Manager by default for properties unless specified on the property level. Only templates with a Template Type of Primary display.

 Default Property

 The property new prospects are assigned to when they initially create an account. Once a prospect submits an application, their assigned property is determined by the application template’s Default Property .

 Always use Default Property for prospect creation

 Determines which property prospects are assigned to when they submit an application using a template whose Default Property is set to <Default Application Settings> . If checked, these prospects are assigned to the Default Property set on this pop-up, such as a holding property used while applicants are screened. If unchecked, they are assigned to the property they applied to, or to the Default Property set on this pop-up if they do not select a property.

 If an application template has a specific Default Property selected (e.g., Riverview Apartments ), the prospects who submit applications using that template are always assigned to the template's Default Property , regardless of this option.

 -
 In the Application Options section, select the following options:

 Option
 Description

 Link applications submitted online to existing prospects

 If checked, Rent Manager searches your database for prospects whose phone number or email matches the applicant's. The applicant is then required to select the property they are interested in when signing up for Apply Now .

 If an existing prospect with the same email and/or phone number is found, Rent Manager then examines the property the applicant selected. If that property matches the Property selected on the prospect's details page, in the General tile, Rent Manager considers the prospects a match.

 When an applicant and an existing prospect are a match, Rent Manager does the following:

 -
 A matching prospect exists, but there is no application: The application is added to the existing prospect account.

 -
 A matching prospect exists, and they have submitted an application: A separate prospect account is created.

 More Information

 Only prospect accounts that have a Status of Prospect are included in the search. Prospect accounts marked as lost or rejected are not examined for linking applications.

 Reserve unit upon application completion

 If checked, the unit is automatically reserved when an application is received to prevent other applicants from reserving the same unit.

 In order to automatically populate a rent quote's Move In date from an Apply Now application to the prospect's Expected Lease Start field, the following conditions must be met:

 -
 The lease's Move In field is matched to a field on the application template.

 -
 The applicant entered a value in the application's field mapped to Move In .

 -
 The Create a rent quote with application using market rent option is enabled.

 If a Move In date is not provided in the Apply Now link, the Expected Lease Start automatically populates with the rent quote's Move In date. If a Lease Term is provided, the rent quote's term automatically populates in the prospect's Lease Term field. If a Move In date and Lease Term are provided, the Expected Lease Start and the provided term are used to calculate and automatically populate the Expected Lease End field.

 More Information

 If the Enable ePay option is checked in the ePay tab, the unit is reserved only if a payment is submitted with the application.

 Create a rent quote with application using market rent

 If checked, a rent quote for the selected unit is automatically generated when a primary applicant submits their application. In order for quotes to generate successfully, the following conditions must be met:

 -
 The application was submitted for a single unit. The application must have the ability to select a unit.

 -
 The prospect does not have an Active or Reserved quote for the unit they applied to.

 -
 The unit's details page must have an active market rent value in the Current Market Rent tile. If a move-in date is listed on the application, the market rent is used as of that date; otherwise, the market rent active as of the submission date is used.

 Rent quotes expire in X days

 If checked, the rent quote expires in the number of days entered. For example, if 7 is entered and an application is submitted on 1/1/ 2026 , the generated rent quote would expire on 1/8/ 2026 .

 Display warning if an application is submitted without additional applicants

 If checked, a default pop-up message in Apply Now applications displays when an application or subapplication with an Additional Applicants section is submitted and no information for additional applicants has been entered.

 In the text box below, a default message populates that can be edited, but the field cannot be left blank.

 -
 In the Apply Now Page Message section, enter a message to display to prospects in the Apply Now portal, up to 3,000 characters long. A default message populates that can be edited, but the field cannot be left blank.

 -
 Click Save .
The Apply Now system default general settings are saved.

 Email

 These settings allow you configure how verifications emails are handled for Apply Now applications.

 To set up the email Apply Now settings, do the following:

 -
 Select the Email tab at the top left of the pop-up.

 -
 Enter information in the following fields:

 Option
 Description

 From Name

 The sender name that displays on the email the prospect receives, such as the name of the property manager or management company.

 Reply To Email

 The email address that displays as the sender of the email so that recipients can reply to the email notification. If you do not want recipients to reply to the email, leave this field blank.

 Email Subject

 The title of the email that is sent to verify their email account.

 Email Body before Account Finalization Link

 A message that displays to the prospect before clicking the finalization link to verify their account, such as a reminder that a TWA account has been created for them. To open the script builder for scripting assistance, click   arrow_forward  Script Builder .

 Email Body after Account Finalization Link

 A message that displays to the prospect after the prospect has verified their account through the finalization link, such as directions stating that no further action is needed. To open the script builder for scripting assistance, click   arrow_forward  Script Builder .

 -
 Click Save .
The Apply Now system default email settings are saved.

 Screening

 These settings determine how automatic screenings and income verifications are handled for Apply Now applications.

 Related Preferences

 In order to complete automatic screenings and income verifications, ePay must be enabled for the property from the ePay tab of this pop-up and in system preferences. For more information, refer to General ePay (System Preferences) .

 To set up your default screening settings, do the following:

 -
 Select the Screening tab at the top left of the pop-up.

 -
 Select the following options:

 Option
 Description

 Run screening when the application is completed

 If checked, an AmRent screening is automatically run once a prospect completes an Apply Now application and pays their application fee.

 Screening Report Type

 The type of screenings to be used for Apply Now applicants. For more information, refer to Types of Screening Reports .

 Require income verification when the application is completed

 If checked, prospects submitting applications in Apply Now are prompted to complete an income verification with AmRent .

 Allow applicant to refresh the expired verification link X times

 If checked, prospects can request a new income verification link when their previous session expires, up to the number of times specified. You can specify a number between 1 and 20 .

 Income Verification Page Message

 A message to display on the income verification section of the prospect's application.

 -
 Click Save .
The Apply Now default screening system default settings are saved.

 Disclaimers

 These settings allow you to customize the text that displays in disclaimers for applications, which applicants must acknowledge and agree to before their application can be submitted.

 To set up your default screening settings, do the following:

 -
 Select the Disclaimers tab at the top left of the pop-up.

 -
 In the General section, select the following options:

 Option
 Description

 Require signature to complete application

 If checked, requires the prospect to electronically sign their application(s) confirming that they are providing accurate information before they can submit the application.

 -
 In the Disclaimer Text section, enter information in the following fields:

 Option
 Description

 Extended Disclaimer

 Any additional disclaimer messages for your business that need to be communicated to prospects when they submit applications. This message displays at the beginning of the application. If no text is entered, this disclaimer does not display.

 Consent to Screening

 A message that applicants must check to consent to having the property management company conduct a background screening on them. This message displays at the end of the application.

 Information Accuracy Certification

 A message that applicants must check to confirm that the application contains accurate information. This message displays at the end of the application.

 -
 Click Save .
The Apply Now system default disclaimer settings are saved.

 Included Properties & Units

 These settings determine the properties, units, and/or unit types that are available to applicants when applying.

 Related Preferences

 Some options refer to using availability profiles to filter properties, units, or unit types by custom criteria. Availability profiles can be created in system web preferences. For more information, refer to Availability Profile (System Web Preferences) .

 To set the included properties and units settings, do the following:

 -
 Select the Included Properties & Units tab at the top left of the pop-up.

 -
 In the Properties to Include section, answer Which properties are available for prospects to apply to? by selecting an option below to determine which properties show as available to the applicant.

 Option
 Description

 Display Selected Properties

 Include specified properties. In the drop-down field, check each property eligible for applications through Apply Now .

 Display Properties by User Defined Field

 Include properties with a specified property-level user-defined field (UDF) with a type of Yes/No . All properties that have the selected UDF value set to Yes are eligible for Apply Now applications.

 In the drop-down field, select the UDF that determines which properties are eligible for applications through Apply Now .

 Display Properties by Availability Profile

 Include all properties which meet the availability criteria as determined in the selected property profile.

 In the drop-down field, select the property availability profile that determines which properties are eligible for applications through Apply Now .

 Related Preferences

 Property availability profiles are configured in your system web preferences. For more information, refer to Availability Profile (System Web Preferences) .

 -
 In the Units to Include section, answer Which units are available for prospects to apply to? by selecting an option below to determine which units or unit types show as available to the applicant.

 Option
 Description

 Display a Unit or Unit Type dropdown depending on the Property Type

 Use the Property Type set on the property's details page to determine whether prospects select a unit or unit type on the application.

 When applying, prospects select from a list of units for properties with a type of Commercial , Manufactured Housing , or Single Family . For all other property types, prospects select from a list of unit types.

 Display a Unit dropdown for all Property Types

 All property types prompt the applicant to select a specific unit. Define which units display in the drop-down list using one of the options below.

 All Units

 All units at the property display in the list.

 Display Units by User Defined Field

 Determines what units display based on the selected unit-level user-defined field (UDF) with a type of Yes/No . All units that have the selected UDF value set to Yes display in the drop-down list.

 Display Units by Unit Availability Profile

 The list displays units that meet the availability criteria specified in the selected unit availability profile.

 Related Preferences

 Unit availability profiles are configured in your system web preferences. For more information, refer to Availability Profile (System Web Preferences) .

 Display a Unit Type dropdown for all Property Types

 All property types prompt the applicant to select a unit type.

 To display the unit type's description instead of its name, check Use Unit Type Description as the Unit Type Name . For example, if the unit type is named 2B/1HB and the description is 2 Bed, 1.5 Bath , the description displays in the application's selection list and provides better clarity to your applicant when they make a selection.

 Define which unit types display in the drop-down lists using one of the options below.

 All Unit Types

 All unit types available at the property display in the list.

 Select Individual Unit Types

 Determine which unit types are available to select in the list.

 Warning

 Prospects can select only unit types that are both defined in this list and associated with the property, so you must ensure that you select unit types that are available at the property. For more information, refer to Unit Type Properties (Pop-Up) .

 Display Unit Types by Availability Profile

 The list displays unit types that meet the availability criteria specified in the selected unit availability profile.

 Related Preferences

 Unit availability profiles are configured in your system web preferences. For more information, refer to Availability Profile (System Web Preferences) .

 Do not display a Unit or a Unit type dropdown

 The prospect is sent directly to the application selection page without allowing them to select a unit or unit type. This is useful for industries such as student housing where all units are the same and are determined by the management company, or for manufactured housing properties where the unit is determined by the tenant's home-type asset.

 -
 Click Save .
The included property and unit system default settings are saved.

 ePay

 These settings establish any associated fees for submitting applications. Many of these fee settings can be overridden at the application template level, which is covered later in this topic.

 To set the system default ePay settings for Apply Now , do the following:

 -
 At the top of the General section, check Enable ePay .

 Related Preferences

 To enable ePay for applications, ePay must first be set up in system preferences. For more information, refer to General ePay (System Preferences) .

 -
 Enter information in the following fields:

 Option
 Description

 Financial Property

 The property that receives Apply Now application fees by default. Select a property from the list, or select one of the following options:

 <Application Property>

 The property the prospect submits their application to, as displayed on the Prospect Application details page. If the prospect does not select a property in their application, fees are directed to the property the prospect is assigned to.

 <Default Property>

 The property the prospect is assigned to, as displayed on the prospect’s details page, in the General tile’s Property field.

 Application Fee Amount

 The dollar amount to charge as an application fee for applications completed online.

 Charge Type

 The charge type to be associated with application fees.

 Additional Application Fees

 Any additional fees to be charged when the application is submitted.

 To add another application fee, click   Add Item . For each additional application fee, enter a Description , the Charge Type for the fee, and the Fee Amount .

 Do not require payment for application to be submitted

 Check this box to allow applicants to submit an Apply Now application without paying the above application fees.

 In the Pay Later Message field, you can edit the default message that displays to the applicant who does not pay upon application submission. This space may be used to explain your organization's policies for handling an application that is not accompanied by payment.

 Warning

 Applicants who do not pay when submitting their application are not automatically screened. When payment is eventually received, you must manually initiate a screening of the applicant(s). For more information, refer to Run a Tenant or Prospect Screening .

 Allow Primary Applicant to pay fees for all applicants at time of submission

 If checked, the primary applicant can opt to pay the application fees of all subapplicants added to the primary application. If they do not, all additional applicants must pay their own application fees upon submitting their subapplication.

 Override available account types for System Preferences default

 If checked, you can customize the types of ePay accounts to use for paying application fees. Select each account type to make available.

 Related Preferences

 Payment methods that are not selected in system preferences are not selectable; however, additional payment methods can be removed as desired. For more information, refer to Advanced ePay (System Preferences) .

 Require the applicant to acknowledge an ePay disclaimer

 If checked, requires the applicant to check to acknowledge your disclaimer about using ePay to pay charges associated with the applications process.

 In the available field, you can customize the text of the disclaimer that displays to applicants.

 -
 In the Platform Fees section, enter information in the following fields:

 Option
 Description

 Platform Fee Charge Type

 The charge type to be associated with the platform fee charge.

 Have Zego manage platform fees

 If checked, Zego automatically collects its platform fees for online processing directly from applications based on their specifications.

 Related Preferences

 This option is available only if the Have Zego manage platform fees option is enabled in system preferences. For more information, refer to General ePay (System Preferences) .

 If unchecked, you are responsible for collecting platform fees from transactions and must pay those fees when invoiced by Zego . In the available fields, enter information below.

 CC platform fee amount

 The flat dollar amount to charge as a platform fee when the prospect uses a credit card ePay account.

 To charge a percentage amount of the total fees, check Percentage and enter the percent amount.

 ACH platform fee amount

 The flat dollar amount to charge as a platform fee when the prospect uses an automated clearing house (ACH) ePay account.

 To charge a percentage amount of the total fees, check Percentage and enter the percent amount.

 -
 Click Save .
The ePay system default settings for Apply Now are saved.

 Establish Property-Specific Settings

 If there are specific properties that need different settings than what is set in the system default, you can override those settings at the property-level. Property-level settings apply only to application templates associated with the selected property. For more information, refer to Property Application Settings (Pop-Up) .

 To override Apply Now settings at the property level, go to arrow_forward Rental Info arrow_forward General arrow_forward Properties and select the property. Then, on the action bar to the right, click arrow_forward Application Settings .

 Disclaimers

 To override your system default disclaimer settings for your property's application, do the following:

 -
 Select the Disclaimers tab at the top left of the pop-up.

 -
 Check Override Default Application Settings .

 -
 In the General section, select the following options:

 Option
 Description

 Require signature to complete application

 If checked, requires the prospect to electronically sign their application(s) confirming that they are providing accurate information before they can submit the application.

 -
 In the Disclaimer Text section, enter information in the following fields:

 Option
 Description

 Extended Disclaimer

 Any additional disclaimer messages for your business that need to be communicated to prospects when they submit applications. This message displays at the beginning of the application. If no text is entered, this disclaimer does not display.

 Consent to Screening

 A message that applicants must check to consent to having the property management company conduct a background screening on them. This message displays at the end of the application.

 Information Accuracy Certification

 A message that applicants must check to confirm that the application contains accurate information. This message displays at the end of the application.

 -
 Click Save .
The property's Apply Now disclaimer settings are saved.

 Included Units

 To override the system default settings to determines which units or unit types are available for prospects to select when completing their applications to your property, do the following:

 -
 Select the Included Units tab at the top left of the pop-up.

 -
 Check Override Default Application Settings .

 -
 In the General section, answer Which units are available for prospects to apply to? by selecting or modifying an option below:

 Option
 Description

 Display a Unit or Unit Type dropdown depending on the Property Type

 Use the Property Type set on the property's details page to determine whether prospects select a unit or unit type on the application.

 When applying, prospects select from a list of units for properties with a type of Commercial , Manufactured Housing , or Single Family . For all other property types, prospects select from a list of unit types.

 Display a Unit dropdown for all Property Types

 All property types prompt the applicant to select a specific unit. Define which units display in the drop-down list using one of the options below.

 All Units

 All units at the property display in the list.

 Display Units by User Defined Field

 Determines what units display based on the selected unit-level user-defined field (UDF) with a type of Yes/No . All units that have the selected UDF value set to Yes display in the drop-down list.

 Display Units by Unit Availability Profile

 The list displays units that meet the availability criteria specified in the selected unit availability profile.

 Related Preferences

 Unit availability profiles are configured in your system web preferences. For more information, refer to Availability Profile (System Web Preferences) .

 Display a Unit Type dropdown for all Property Types

 All property types prompt the applicant to select a unit type.

 To display the unit type's description instead of its name, check Use Unit Type Description as the Unit Type Name . For example, if the unit type is named 2B/1HB and the description is 2 Bed, 1.5 Bath , the description displays in the application's selection list and provides better clarity to your applicant when they make a selection.

 Define which unit types display in the drop-down lists using one of the options below.

 All Unit Types

 All unit types available at the property display in the list.

 Select Individual Unit Types

 Determine which unit types are available to select in the list.

 Warning

 Prospects can select only unit types that are both defined in this list and associated with the property, so you must ensure that you select unit types that are available at the property. For more information, refer to Unit Type Properties (Pop-Up) .

 Display Unit Types by Availability Profile

 The list displays unit types that meet the availability criteria specified in the selected unit availability profile.

 Related Preferences

 Unit availability profiles are configured in your system web preferences. For more information, refer to Availability Profile (System Web Preferences) .

 Do not display a Unit or a Unit type dropdown

 The prospect is sent directly to the application selection page without allowing them to select a unit or unit type. This is useful for industries such as student housing where all units are the same and are determined by the management company, or for manufactured housing properties where the unit is determined by the tenant's home-type asset.

 -
 Click Save .
The property's Apply Now settings for included units are saved.

 ePay

 The ePay tab allows you to set parameters for applicants to use Zego ePay to pay any fees charged for submitting an online application for your property.

 -
 Select the ePay tab at the top left of the pop-up.

 -
 Check Override Default Application Settings .

 -
 At the top of the General section, check Enable ePay .

 Related Preferences

 To enable ePay for applications, ePay must first be set up in system preferences. For more information, refer to General ePay (System Preferences) .

 -
 Enter information in the following fields:

 Option
 Description

 Application Fee Amount

 The dollar amount to charge as an application fee for applications completed online.

 Charge Type

 The charge type to be associated with application fees.

 Additional Application Fees

 Any additional fees to be charged when the application is submitted.

 To add another application fee, click   Add Item . For each additional application fee, enter a Description , the Charge Type for the fee, and the Fee Amount .

 Do not require payment for application to be submitted

 Check this box to allow applicants to submit an Apply Now application without paying the above application fees.

 In the Pay Later Message field, you can edit the default message that displays to the applicant who does not pay upon application submission. This space may be used to explain your organization's policies for handling an application that is not accompanied by payment.

 Warning

 Applicants who do not pay when submitting their application are not automatically screened. When payment is eventually received, you must manually initiate a screening of the applicant(s). For more information, refer to Run a Tenant or Prospect Screening .

 Allow Primary Applicant to pay fees for all applicants at time of submission

 If checked, the primary applicant can opt to pay the application fees of all subapplicants added to the primary application when applying to this property . If they do not, all additional applicants must pay their own application fees upon submitting their subapplication.

 Override available account types for System Preferences default

 If checked, you can customize the types of ePay accounts to use for paying this property's application fees. Select each account type to make available.

 Related Preferences

 These settings override your account types selected in system preferences and default application settings. For more information, refer to Advanced ePay (System Preferences) and Default Application Settings (Pop-Up) .

 Require the applicant to acknowledge an ePay disclaimer

 If checked, requires the applicant to check to acknowledge your disclaimer about using ePay to pay charges associated with the applications process.

 In the available field, you can customize the text of the disclaimer that displays to applicants.

 -
 In the Platform Fees section, enter the information in the following fields:

 Option
 Description

 Platform Fee Charge Type

 The charge type to be associated with the platform fee charge.

 To use the charge type established in your system's default application settings, select <Use Default Application Settings> .

 Have Zego manage platform fees

 If checked, Zego automatically collects its platform fees for online processing directly from applications based on their specifications.

 Related Preferences

 This option is available only if the Have Zego manage platform fees option is enabled in system preferences. For more information, refer to General ePay (System Preferences) .

 If unchecked, you are responsible for collecting platform fees from transactions and must pay those fees when invoiced by Zego . In the available fields, enter information below.

 CC platform fee amount

 The flat dollar amount to charge as a platform fee when the prospect uses a credit card ePay account.

 To charge a percentage amount of the total fees, check Percentage and enter the percent amount.

 ACH platform fee amount

 The flat dollar amount to charge as a platform fee when the prospect uses an automated clearing house (ACH) ePay account.

 To charge a percentage amount of the total fees, check Percentage and enter the percent amount.

 -
 Click Save .
The property's Apply Now ePay settings are saved.

 Establish Application-Specific Settings

 If there are specific application templates that need different settings than what is set in system web preferences or on the property-level application settings, you can override those settings at the application template level. Application-level settings apply only to the selected application template.

 To override Apply Now settings at the application template level, do the following:

 -
 Go to arrow_forward Rental Info arrow_forward Leasing arrow_forward Application Templates and select a template.
The application template's details page displays.

 -
 On the action bar to the right, click .
The Application Template Settings pop-up displays.

 -
 To override application options, check Override Default Application Settings at the top of the Application Options section. Then select or modify the options described below.

 Option
 Description

 Do not require payment for application to be submitted

 Check this box to allow applicants to submit the application without paying application fees.

 In the Pay Later Message field, you can edit the default message that displays to the applicant who does not pay upon application submission. This space may be used to explain your organization's policies for handling the application without the accompanied payment.

 Warning

 Applicants who do not pay when submitting their application are not automatically screened. When payment is eventually received, you must manually initiate a screening of the applicant(s). For more information, refer to Run a Tenant or Prospect Screening .

 Reserve unit upon application completion

 If checked, the unit is automatically reserved when the application is received to prevent other applicants from reserving the same unit.

 In order to automatically populate a rent quote's Move In date from an Apply Now application to the prospect's Expected Lease Start field, the following conditions must be met:

 -
 The lease's Move In field is matched to a field on the application template.

 -
 The applicant entered a value in the application's field mapped to Move In .

 -
 The Create a rent quote with application using market rent option is enabled.

 If a Move In date is not provided in the Apply Now link, the Expected Lease Start automatically populates with the rent quote's Move In date. If a Lease Term is provided, the rent quote's term automatically populates in the prospect's Lease Term field. If a Move In date and Lease Term are provided, the Expected Lease Start and the provided term are used to calculate and automatically populate the Expected Lease End field.

 More Information

 If the Enable ePay option is checked in the ePay tab, the unit is reserved only if a payment is submitted with the application.

 Run screening when the application is completed

 If checked, an AmRent screening is automatically run once a prospect completes the application and pays their application fee.

 Screening Report Type

 The type of screenings to be used for applicants. For more information, refer to Types of Screening Reports .

 Require income verification when the application is completed

 If checked, prospects submitting applications are prompted to complete an income verification with AmRent .

 Allow applicant to refresh the expired verification link X times

 If checked, prospects can request a new income verification link when their previous session expires, up to the number of times specified. You can specify a number between 1 and 20 .

 Income Verification Page Message

 A message to display on the income verification section of the application.

 -
 To override application fee settings, at the top of the Application Fee Settings section, check Override Property Settings and Enable Online Application ePay . Then select or modify the options described below.

 Option
 Description

 Application fee amount

 The dollar amount to charge the applicant for submitting the application.

 Fee Charge Type

 The charge type to be associated with this application's fees.
To use the charge type established in your property's application settings, select <Property Preference Default> .

 Additional Application Fees

 To add additional application fees, click Add Item and set the Charge Type , Fee Amount , and Description for that fee in the available columns.

 Allow Primary Applicant to pay fees for all applicants at time of submission

 If checked, the primary applicant can opt to pay the application fees of all subapplicants added to the primary application when applying to this property. If they do not, all additional applicants must pay their own application fees upon submitting their subapplications.

 -
 Click Save .
The application settings are saved.

 Manage Additional Applicant Types

 On each application, you can also specify general application and fee settings specific to the subapplicants added to an application. The subapplication retains its settings for other applications, but these settings override them when submitted with the current application template. Additionally, you can establish separate settings for each type of additional applicant. For example, a roommate may need to pay an additional application fee but a guarantor may not.

 To set application fees for additional applicants, do the following:

 -
 Go to arrow_forward Rental Info arrow_forward Leasing arrow_forward Application Templates and select a template.
The application template's details page displays.

 -
 In the template designer's section for additional applicants, click arrow_forward Manage Applicant Types .

The Manage Applicant Types pop-up displays.

 -
 To add a new applicant type for subapplications, at the top left of the pop-up, select Add Applicant Type .

 -
 In the General section, enter or modify information in the following fields:

 Field
 Description

 Applicant Type

 The type of applicant to be created when an associated subapplication is submitted (i.e., Co-Applicant , Guarantor , Occupant , Partner , or Spouse ). This option is populated in the contact account's Applicant Type field.

 Display Name

 The name that displays to the primary applicant when selecting an applicant type for the subapplication. For example, if the subapplication is sent to a guarantor, you may prefer to have the Guarantor option display to the applicant as Party Financially Responsible .

 Description

 A note that displays when the primary applicant is selecting an applicant type and filling out the subapplicant's contact information. For example, if you use different applicant types for adult occupants and minor occupants, you can explain which option the primary applicant should select.

 Sub-Application Template

 The subapplication template to send to additional applicants of the selected Applicant Type .

 -
 To override the system default application settings, at the top of the Screening Options section, check Override Default Application Settings . Then, select or modify the following options:

 Option
 Description

 Run screening when the application is completed

 If checked, automatically run an AmRent screening once the subapplicant completes an Apply Now application. In the Screening Report Type field, select the type of screening to be used.

 More Information

 Automated screenings can only be completed if ePay is enabled for the submitted application's associated property. For more information, refer to Property ePay Settings (Pop-Up) .

 Screening Report Type

 The type of screenings to be used for applicants. For more information, refer to Types of Screening Reports .

 Require income verification when the application is completed

 If checked, prospects submitting applications are prompted to complete an income verification with AmRent .

 Allow applicant to refresh the expired verification link X times

 If checked, prospects can request a new income verification link when their previous session expires, up to the number of times specified. You can specify a number between 1 and 20 .

 Income Verification Page Message

 A message to display on the income verification section of the application.

 -
 To override the application fee settings, at the top of the Property Defaults section, check Override Property Application Settings . Then, select or modify the following options:

 Option
 Description

 Application Fee Amount

 The dollar amount to charge the applicant for submitting the application.

 Charge Type

 The charge type to be associated with this application's fees.
To use the charge type established in your property's application settings, select <Property Preference Default> .

 Additional Application Fees

 To add additional application fees, click   Add Item and set the Charge Type , Fee Amount , and Description for that fee in the available columns.

 -
 Click Add to save the settings for the subapplicant. To save the settings and close the pop-up, click Add & Close .
