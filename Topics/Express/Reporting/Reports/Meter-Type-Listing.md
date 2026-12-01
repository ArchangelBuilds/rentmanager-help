# Meter Type Listing (Report)

Source: https://rmxhelp.rentmanager.com/Topics/Express/Reporting/Reports/Meter-Type-Listing.htm

The Meter Type Listing report displays details on the meter type, charge calculations used for standard and Metered Utilities Plus , and assignments to properties and utilities. You can use this report to export a list of existing meter types to compare details or to print a physical copy for reference.

 Related Privileges

 Group
 Privilege
 Column

 Letter / Email Templates / Reports / Packets

 Run reports

 Enabled

 Additionally, on the Reports tab, you must have access to Meter Type Listing .

 For more information, refer to Control User Access .

 To view the Meter Type Listing report, do the following:

 -
 Go to arrow_forward Services arrow_forward Metered Utilities arrow_forward Meter Type Listing .
The Reports: Meter Type Listing page displays.

 -
 Adjust the report options as desired. Each option is described below.

 -
 Generate the report in your desired file format(s).

 Related Preferences

 Reports may look different depending on whether or not the Use modernized report style system preference is enabled. For more information, refer to General Report Options (System Preferences) .

 Report Options

 The report options described below determine what data displays in the report.

 Page Break

 Select Continuous pages to allow multiple utilities to display on a page. Select New page each record to break to a new page for each utility.

 Meter Types to Include

 Select each meter type to be examined in the report.

 Report Results

 The report results are described below including, if applicable, section, column, and subreport descriptions.

 Field Descriptions

 The fields that display in the report are described below.

 Field
 Description

 Added Charge

 Lists the Added Charge (flat fee) included in the amount billed each cycle.

 Base Rate

 The standard rate for billing the tenant for their consumption of the utility set on the meter type's details page. Displays only on MU-Plus meter types.

 Charge Amount = BR (Base Rate) * C (Consumption)

 Baseline

 The allotted consumption amount the tenant can use for the specified utility set on the meter type's details page. Displays only on MU-Plus meter types.

 Excess Rate

 The value to be billed if the tenant uses more than the allotted amount established on the meter type's details page Base Line (BL) field. Displays only on MU-Plus meter types.

 Meter Conversion Formula

 The Conversion Formula set on the meter type's details page. Displays only on Standard meter types.

 Minimum Charge

 Lists the Minimum Charge included in the amount billed each cycle.

 Optional Variables

 The Name and Value of variables set on the meter type's details page. Displays only on Standard meter types.

 Per Day

 If Yes , the Minimum Charge is applied for each day in the meter billing period. If No , the Minimum Charge is applied only once per billing period.

 Short Name

 The Short Name set on the meter type's details page.

 Type

 Defines if the meter type is either Standard Meter or MU-Plus Meter .

 Utility Charge Calculation Method

 Defines if the Utility charge Calculation Method is Standard and charges based on consumption using a single calculation or Graduated and charges based on the calculation set in the consumption tier for the usage amount. Displays only on Standard meter types.

 Section Descriptions

 The sections that display in the report are described below.

 Section
 Description

 Consumption Ranges & Rates

 The range From and To , which is determined by the Level and range method ( Under or Equal ), that determines the Rate or Calculation used based on the consumption amount. Displays only on Standard meter types.

 MU-Plus Calculations

 The Variable , Calculation Formula , Round , and Description used for calculating charges as set on the meter type's details page. Displays only on MU-Plus meter types.

 MU-Plus Rate Schedule

 The Variable , Date , Standard Rate , Low Income Rate , and Description that define when a specific calculation is to be used. Displays only on MU-Plus meter types.

 Properties Defined To This Meter Type

 The Properties associated with this meter type as selected on the meter type's details page.

 Utilities Defined To This Meter Type

 The utilities containing meters with the corresponding Meter Type selected on the Meter Readings Setup page.
