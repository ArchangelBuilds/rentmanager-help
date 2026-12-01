# Property Application Settings (Pop-Up)

Source: https://rmxhelp.rentmanager.com/Topics/Express/Web-Portal-Suite/Apply-Now/Properties-Application-Settings-Pop-Up.htm

Property application settings allow you to configure property-level options for your Apply Now applications. These settings are used for properties that require different setups from what is established in your system's default application settings, such as disclaimer information, determining which units or unit types can be selected, and configuring ePay application fees and platform fees.

 Related Privileges

 Group
 Privilege
 Column

 Properties / Units

 Properties

 View, Edit

 For more information, refer to Control User Access .

 To manage the property application settings, go to arrow_forward Rental Info arrow_forward Properties and select a property. Then on the action bar to the right, click   arrow_forward Applications arrow_forward  Application Settings .

 Related Preferences

 The Application Settings option is available only if one of the following is true:

 -
 The Enable Apply Now option is toggled on in your system's default application settings.

 -
 The associated database location is checked in system web preferences.

 For more information, refer to Default Application Settings (Pop-Up) and Licensing (System Web Preferences) .

 Disclaimers

 The Disclaimers tab allows you define the text that displays as disclaimers when submitting an application for the property.

 To set unique disclaimers for this specific property, select the Disclaimers tab and check Override Default Application Settings . Then configure the settings described below and click Save .

 General

 In the General section, you can determine if signatures are required for applications and how to display disclaimers to the prospect. Each option is described below.

 Option
 Description

 Require signature to complete application

 If checked, requires the prospect to electronically sign their application(s) confirming that they are providing accurate information before they can submit the application.

 Disclaimer Text

 In the Disclaimer Text section, you can write customized disclaimers for applications assigned to this property. Each disclaimer is described below.

 Option
 Description

 Extended Disclaimer

 Any additional disclaimer messages for your business that need to be communicated to prospects when they submit applications. This message displays at the beginning of the application. If no text is entered, this disclaimer does not display.

 Consent to Screening

 A message that applicants must check to consent to having the property management company conduct a background screening on them. This message displays at the end of the application.

 Information Accuracy Certification

 A message that applicants must check to confirm that the application contains accurate information. This message displays at the end of the application.

 Included Units

 The Included Units tab allows you to determine which units or unit types are available for prospects to select when completing their Apply Now applications.

 To set unique unit and unit type availability for this specific property, select the Included Units tab and check Override Default Application Settings . Then configure the settings described below and click Save .

 General

 In the General section, you can select which units are available for prospects to apply to. Select one of the options below.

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

 The ePay tab allows you to set parameters for applicants to use Zego ePay to pay any fees charged for submitting an online application.

 To set unique ePay configurations for this specific property, select the ePay tab and check Override Default Application Settings . Then configure the settings described below and click Save .

 General

 In the General section, you can configure ePay for application fees at this property.

 More Information

 These setting can also be overridden on the application template level. For more information, refer to Set Up Apply Now Application Settings .

 To allow applicants to use ePay for paying their application fees at this property, check Enable ePay . Then enter information in the available fields.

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

 Platform Fees

 In the Platform Fees section, you can configure your ePay platform fees for applications at this property. Enter information in the available fields described below.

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
