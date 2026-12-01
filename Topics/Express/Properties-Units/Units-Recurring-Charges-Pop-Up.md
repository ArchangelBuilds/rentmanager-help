# Unit-Level Recurring Charges (Pop-Up)

Source: https://rmxhelp.rentmanager.com/Topics/Express/Properties-Units/Units-Recurring-Charges-Pop-Up.htm

Recurring charges are charge templates that are assigned to tenant, unit, unit type, or property records and can be posted regularly as one-time charges for the associated tenant.

 A unit-level recurring charge is posted as a one-time charge for the tenant(s) occupying the unit. Any charge that occurs regularly can be entered as a recurring charge to save you time. Unit-level recurring charges are entered as a charge that always applies to that specific unit, no matter who occupies the unit.

 After your recurring charges are set up, you must post recurring charges to apply there charges to tenant accounts. Additionally, you can automate recurring charge postings to have recurring charges posted automatically on a predetermined schedule.

 Related Privileges

 Group
 Privilege
 Column

 Properties / Units

 Units

 View

 For more information, refer to Control User Access .

 To view the unit's entire record of recurring charges, go to arrow_forward Rental Info arrow_forward General arrow_forward Units and select a unit from the list. Then on the Recurring Charges tile, click .

 More Information

 If you have purchased and enabled the Rainmaker LRO integration, a Pricing button displays in the upper right of the pop-up. This button opens the Unit Pricing pop-up, which displays the Lease Terms , Base Rent , Concessions , and Effective Rent for the selected unit.

 Filter Options

 The following filters are available on this pop-up:

 Option
 Description

 Past

 Expired recurring charges that no longer apply to this account display (the To Date for the charge has passed).

 Future

 Recurring charges to be applied to this account at a later time display (the From Date for the charge has not yet arrived).

 Exceptions

 Recurring charges that are excluded from this unit display. For example, all units at a property may inherit a garage fee, but an exception is made for a unit. When you uncheck the recurring charge's row, the charge is disinherited and it becomes an exception.

 Column Descriptions

 To the left of each recurring charge, a column displays which recurring charges are set at the unit level and which recurring charges are inherited from the property or unit type level. A indicates that the inherited recurring charge is active and is applied to the occupying tenant account when recurring charges are posted.

 More Information

 Past inherited recurring charges may be checked, but they are not applied to the tenant account if today's date is after the To Date on the charge. Inherited recurring charges can be edited only on the details page for the entity type from which the charge originates. For example, to edit a recurring charge inherited from the property, go to the property account and open the View Recurring Charges pop up to edit the charge.

 The following columns are available on this pop-up:

 Column

 Description

 Charge Type

 The charge type to use when this recurring charge is posted. The posted charge impacts the general ledger (GL) account linked to the charge type.

 $ / Sq. Ft.

 If you calculate this charge based on the unit's square footage, enter the amount per square foot charged annually. The Amount field automatically calculates the recurring charge dollar amount based on the following calculation:

 Amount = ($ per sq ft * Unit sq ft) / 12 Months

 This column displays only if the selected unit is associated with a Commercial -type property.

 Amount

 The total dollar amount of the desired recurring charge.

 Frequency

 The number of months, weeks, or days that should elapse between each posting of the recurring charge.

 The duration of month, week, or day is determined by the tenant's detail page in the Rent Period field. For example, a tenant with a Monthly rent period, a frequency of 1 means this recurring charge posts once every month, and a frequency of 3 means it posts once every three months.

 If no value is specified, the Frequency defaults to 1 .

 From Date

 Establishes when this recurring charge begins posting to the tenant. If no date is entered, the charge is considered infinite, and begins posting to the account the next time recurring charges are posted.

 To Date

 Establishes when this recurring charge expires and stops posting. If no dates are entered, the charge is considered infinite, and is posted perpetually.

 Comment

 A phrase or note to show on the View Recurring Charges pop-up, such as why you are adding the charge.

 If the recurring charge uses a calculation to determine the amount, this column displays (Calculated Value) .
