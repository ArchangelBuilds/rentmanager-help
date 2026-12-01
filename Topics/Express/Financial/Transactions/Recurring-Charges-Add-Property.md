# Add a Property Recurring Charge

Source: https://rmxhelp.rentmanager.com/Topics/Express/Financial/Transactions/Recurring-Charges-Add-Property.htm

Recurring charges are charge templates that are assigned to properties, unit types, units, and tenants and for charges that are posted regularly. When you post recurring charges, these charges post to the associated tenant as one time charges.
Property-level recurring charges are posted to all tenants at the property. This is helpful when you have a charge that applies to all tenants at a particular property, as it allows you to set up a single recurring charge at the property level rather than setting up a recurring charge on each individual tenant account.

 Related Privileges

 Group
 Privilege
 Column

 Properties / Units

 Properties

 View

 Recurring Charges / Market Rent

 Recurring charges

 Add

 For more information, refer to Control User Access .

 To add a recurring charge to a property, do the following:

 -
 Go to arrow_forward Rental Info arrow_forward General arrow_forward Properties and select an property from the list.
The property's details page displays.

 -
 On the action bar to the right, click arrow_forward Add Recurring Charge .

 -
 Enter information in the following fields:

 Field

 Description

 Charge Type

 The charge type to use when this recurring charge is posted. The posted charge impacts the general ledger (GL) account linked to the charge type.

 Amount

 The total dollar amount of the desired recurring charge.

 Calculation

 Instead of entering an Amount , enter a custom calculation that use scripts to calculate the amount for the charge. When recurring charges post, Rent Manager calculates the appropriate amount for the charge.

 To open the script builder for scripting assistance, click .

 Frequency

 The number of months, weeks, or days that should elapse between each posting of the recurring charge.

 The duration of month, week, or day is determined by the tenant's detail page in the Rent Period field. For example, a tenant with a Monthly rent period, a frequency of 1 means this recurring charge posts once every month, and a frequency of 3 means it posts once every three months.

 If no value is specified, the Frequency defaults to 1 .

 From

 Establishes when this recurring charge begins posting to the tenant. If no date is entered, the charge is considered infinite, and begins posting to the account the next time recurring charges are posted.

 To

 Establishes when this recurring charge expires and stops posting. If no dates are entered, the charge is considered infinite, and is posted perpetually.

 Comment

 A phrase or note to show on the View Recurring Charges pop-up, such as why you are adding the charge.

 -
 To finish, click Save & Close , or to add additional recurring charges, click Save & New .
The new recurring charge(s) is added to the property.
