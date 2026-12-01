# Default Application Settings (Pop-Up)

Source: https://rmxhelp.rentmanager.com/Topics/Express/Web-Portal-Suite/Apply-Now/Applications-Default-Settings-Pop-Up.htm

Apply Now allows your prospects to submit applications online via Tenant Web Access (TWA) , automating the management of rental applications, the collection of application fees, and screenings. You can assign and customize the default settings of your Apply Now applications so that application configurations are easy, organized, and reusable.

 Related Privileges

 Group
 Privilege
 Column

 Setup

 Manage Default Application Settings

 Enabled

 For more information, refer to Control User Access .

 To set up your default application settings, go to arrow_forward Rental Info arrow_forward Rental Info Setup arrow_forward Tenants/Prospects arrow_forward Default Application Settings .

 General

 The General tab determines the system default application template and property for which new application-generated prospects are assigned, along with system options that occur after an application is completed.

 To set application settings, check Enable Apply Now . Then configure the settings described below and click Save .

 The following options are available:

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

 Application Options

 The following options are available in this section:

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

 Apply Now Page Message

 In the Apply Now Page Message section, a default message displays for prospects who have navigated to Apply Now . This text is editable, but cannot be left blank. If you wish to edit the text in this field, you cannot exceed 3,000 characters.

 Email

 The Email tab determines the sender name, reply email address, and default text of the email that is sent when an applicant signs up for an Apply Now account. Once the settings described below are configured, click Save .

 Account Setup

 The Account Setup section allows you to configure how verification emails are handled for Apply Now applications.

 The following options are available in this section:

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

 Screening

 The Screening tab determines your screening preferences with Rent Manager 's integration partner. Screenings provide you the ability to check and verify a prospect or tenant’s credit, criminal, and eviction history. Once the settings described below are configured, click Save .

 Related Preferences

 In order to complete automatic screenings and income verifications, ePay must be enabled for the property, from the ePay tab of this pop-up, and in system preferences. For more information, refer to Set Up Zego ePay .

 General

 The following options are available in this section:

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

 Disclaimers

 The Disclaimers tab allows you to determine if signatures are required to complete the application and the text in the disclaimers that displays on Apply Now applications. Once the settings described below are configured, click Save .

 More Information

 These settings can also be overridden on the property level. For more information, refer to Set Up Apply Now Application Settings .

 General

 The following options are available in this section:

 Option
 Description

 Require signature to complete application

 If checked, requires the prospect to electronically sign their application(s) confirming that they are providing accurate information before they can submit the application.

 Disclaimer Text

 In the Disclaimer Text section, you can write customized disclaimers for Apply Now applications. Each disclaimer is described below.

 Option
 Description

 Extended Disclaimer

 Any additional disclaimer messages for your business that need to be communicated to prospects when they submit applications. This message displays at the beginning of the application. If no text is entered, this disclaimer does not display.

 Consent to Screening

 A message that applicants must check to consent to having the property management company conduct a background screening on them. This message displays at the end of the application.

 Information Accuracy Certification

 A message that applicants must check to confirm that the application contains accurate information. This message displays at the end of the application.

 Included Properties & Units

 The Included Properties & Units tab determines which properties, units, and/or unit types display on Apply Now applications. Once the settings described below are configured, click Save .

 Properties to Include

 The Properties to Include section lets you determine which properties display as available when prospects start an Apply Now application.

 The following options are available:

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

 Units to Include

 The Units to Include section lets you determine which unit or unit types show as available to the applicant, based upon their property selection.

 More Information

 These settings can also be overridden on the property level. For more information, refer to Set Up Apply Now Application Settings .

 The following options are available:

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

 ePay

 The ePay tab allows you to set parameters for applicants to use Zego ePay to pay any fees charged for submitting an online application. Once the settings described below are configured, click Save .

 General

 In the General section, you can configure ePay for application fees. To allow applicants to use ePay for paying their application fees, check Enable ePay .

 Related Preferences

 To enable ePay for applications, ePay must first be set up in system preferences. For more information, refer to General ePay (System Preferences) .

 More Information

 These settings can also be overridden on the property level and the application template level. For more information, refer to Set Up Apply Now Application Settings .

 Enter information in the available fields.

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

 Platform Fees

 In the Platform Fees section, you can configure your ePay platform fees for Apply Now applications. Enter information in the available fields described below.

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
