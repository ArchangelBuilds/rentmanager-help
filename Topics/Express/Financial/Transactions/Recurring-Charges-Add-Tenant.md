# Add a Tenant Recurring Charge

Source: https://rmxhelp.rentmanager.com/Topics/Express/Financial/Transactions/Recurring-Charges-Add-Tenant.htm

Recurring charges are charge templates that save information about charges you will post to tenant accounts at regular intervals, such as monthly rent payments or weekly garbage fees. They can be set at the property, unit type, unit, and tenant levels.

 Tenants automatically inherit charges set for the property, unit type, or unit linked to their account. Whereas recurring charges set at the tenant level to apply only to this tenant account.

 Related Privileges

 Group
 Privilege
 Column

 Properties / Units

 Tenants

 View

 Recurring Charges / Market Rent

 Recurring charges

 Add

 For more information, refer to Control User Access .

 To add a new recurring charge to a single tenant account, do the following:

 -
 Go to arrow_forward Rental Info arrow_forward General arrow_forward Tenant Details and select a tenant from the list.
The tenant's details page displays.

 -
 On the Recurring Charges tile, click Add Charge .

 -
 In the Unit field, select the tenant's leased unit to which this recurring charge applies.

 -
 Enter information in the following fields:

 Field

 Description

 Charge Type

 The charge type to use when this recurring charge is posted. The posted charge impacts the general ledger (GL) account linked to the charge type.

 $ / Sq. Ft.

 If you calculate this charge based on the unit's square footage, enter the amount per square foot charged annually. The Amount field automatically calculates the recurring charge dollar amount based on the following calculation:

 Amount = ($ per sq ft * Unit sq ft) / 12 Months

 This field displays only if the selected unit is associated with a Commercial -type property.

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
The new recurring charge(s) is added to the tenant.
