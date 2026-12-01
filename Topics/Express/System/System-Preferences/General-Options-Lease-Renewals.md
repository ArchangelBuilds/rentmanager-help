# Lease Renewals (System Preferences)

Source: https://rmxhelp.rentmanager.com/Topics/Express/System/System-Preferences/General-Options-Lease-Renewals.htm

These preferences allow you to select default settings for how lease renewal offers and the associated recurring charges are updated when a tenant accepts the renewal offer.

 Related Privileges

 Group
 Privilege
 Column

 System

 System Preferences

 View, Edit

 For more information, refer to Control User Access .

 To set these system preferences, do the following:

 -
 Go to arrow_forward Administration , then go to Preferences arrow_forward System Preferences arrow_forward General Options arrow_forward Lease Renewals .
The System Preferences: General Options - Lease Renewals page displays.

 -
 Edit the settings as desired. Each setting is described in the headings below.

 -
 Click Save .
The system preference configuration is updated.

 Renewal Offers - Recurring Charge Options

 In this section, set options for when and how recurring charges should be created for lease renewals.

 Option
 Description

 Create new recurring charges when the amount does not change

 If checked, Rent Manager still creates a new recurring charge(s) when a lease renewal is completed, even if the recurring charge(s) did not escalate. Rent Manager assigns a To Date on the original recurring charge(s) to match the previous lease's End Date and creates a new recurring charge with a From Date for the same date as the renewed lease's Start Date .

 More Information

 To maintain accurate historical data, it is considered a best practice to always end recurring charges associated with an outdated lease and add new recurring charges, even when the amount of the recurring charge does not change.

 Use renewal lease end date as the To Date on new recurring charges

 If checked, Rent Manager uses the renewed lease's End Date as the To Date for the new recurring charge. If this option is not checked, a To Date is not set for the new recurring charge. Recurring charges will continue to post to a tenant until either the recurring charge's To Date or the tenant's Move Out date passes.

 Renewal Rent Increases

 In this section, you can control how to rent increases are handled with lease renewals.

 Option
 Description

 Require approval of renewal rent increases before sending offer

 If checked, users are prevented from sending renewal offers without approval for the set renewal increase amount.

 Allow renewal offer rent amount to be greater than the approved rent amount

 If checked, allows users to generate a renewal offer with a higher rent amount than what was approved.

 This option becomes available only if Require approval of renewal rent increases before sending offer is enabled.

 Lease Term Rent Offset

 In this section, the Allow rent offset to be overridden at the property level option can be enabled. If checked, the Lease Term Rent Offset tile to property details pages and allows users to manually set rent offset amounts and rounding rules for properties or to fully override any system preferences. For more information, refer to Lease Term Rent Offset (Pop-Up) .
