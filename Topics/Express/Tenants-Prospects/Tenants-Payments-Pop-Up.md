# Tenant Payments (Pop-Up)

Source: https://rmxhelp.rentmanager.com/Topics/Express/Tenants-Prospects/Tenants-Payments-Pop-Up.htm

Once a tenant has made a payment in the real world, this payment can be entered in Rent Manager using the Add Payment pop-up. This allows you to record payments and prepayments and apply credits to the selected tenant account.

 Related Privileges

 Group
 Privilege
 Column

 Tenants / Prospects

 Tenants

 View, Edit

 For more information, refer to Control User Access .

 To access the Add Payment pop-up, go to arrow_forward Rental Info arrow_forward General arrow_forward Tenants and select a tenant from the list. then on the Transactions tile, click Add Payment .

 General Information

 At the top of the pop-up, the tenant's name, property, unit, and Balance Due display. If the tenant is enrolled in Flexible Rent, their Flexible Rent status displays (i.e., Enrolled , Paused , Deactivated , or Ineligible ).

 More Information

 Flexible Rent is available only for tenants that are not associated with Commercial -, Association -, Short Term Rental -, or RV/Campground -type properties. For more information, refer to Flexible Rent .

 Payment Info

 The Payment Info tile includes fields to enter details about the tenant payment. Each field is described below.

  
  

 Amount

 The full dollar amount of the payment received.

 The calculated amount that populates is the total sum of all values entered in the Current Payment column in the Open Charges section and the value entered in the Overpayment field.

 Amount = Current Payment(s) + Overpayment

 Date

 The date on which the payment is posted.

 Memo

 A brief comment about this payment, such as how it was applied. Payment memos display in the Comment column of the account's View Transactions pop-up.

 Reference

 The payment method of this payment.

 Select a payment method, such as Cash , MO (money order), or CC (credit card), or enter another method such as a check number or ACH .

 Related Preferences

 You can customize the list of available payment methods in system preferences. For more information, refer to Payment Options (System Preferences) .

 More Information

 If, in the Payment Summary section, the Process ePay option is selected, this field displays ePay and cannot be edited.

 Open Charges

 The Open Charges section displays the account's current open charges. In the section header, the following options are available.

 Option
 Description

 Account Group Items

 The open charges for all tenants in the account group display. An additional Account column specifies the tenant associated with each open charge.

 This option displays only for tenant accounts that are part of an account group. For more information, refer to Manage Account Groups .

 Collapse Invoices

 A single line item displays for the combined total of all items on an invoice. If unchecked, a separate line for each item on each invoice displays.

 The columns that display in this section are described below.

 Column
 Description

 (Pay)

 A displays if the charge is currently selected to be fully or partially paid.

 Amount Due

 If applicable, the dollar amount due for the charge after any partial payments are applied.

 Amount Paid

 If a partial payment is allocated to the charge, the dollar amount of that partial payment displays.

 Current Payment

 The dollar amount you are currently applying to the charge.

 Date

 The date the charge, credit, or payment is posted to the account. Past due dates display in red.

 Description

 The description as entered on the associated charge type for the transaction.

 New Late Fees

 The late fee amount associated with each charge. This column displays only if any daily (or per-day) late fees have accumulated for the open charge(s) based on the date the charge was posted and the payment's Transaction Date .

 Original Amount

 The total dollar amount of the charge before any partial payments are applied.

 Property

 The property that the open charge is associated with. This column displays only if, in the Payment Info tile's Unit field, a unit or rentable asset is selected.

 Reference

 A unique number or phrase to help further identify the charge. If the charge is linked to an invoice, the invoice number displays.

 Unit

 The unit or rentable asset that the open charge is associated with. This column displays only if, in the Payment Info tile's Unit field, a unit or rentable asset is selected.

 Payment Summary

 The Payment Summary tile includes additional payment options and an overview of the payment's information. Each field is described below.

 Field
 Description

 Amount Due

 If applicable, the total dollar amount due for all open charges after any partial payments and late fees are applied.

 Amount Paid

 If partial payments were previously allocated to any charges, the total dollar amount of those partial payments displays.

 Current Payment

 The total dollar amount of the payment as entered in the Payment Info tile in the Amount field.

 Late Fees

 If applicable, the total dollar amount of late fees accumulated from the open charges.

 Original Amount

 The total dollar amount of all open charges before any partial payments or late fees are applied.

 Overpayment

 If the full Amount of the payment exceeds the total Amount Due , the exceeded amount displays.

 Overpayment = Amount – Amount Due

 Optionally, you can manually enter an amount to this field, and the Amount field updates automatically to include the overpayment.

 More Information

 If a prepayment or an overpayment is added, the Prepay Unit field displays on the payment's details page, indicating the unit the allocations are associated with.

 Payment Notes

 Displays any history/note items with the Show on payments tab option enabled. If there are no items with this option checked, this field does not display.

 Process ePay

 Check to process the payment as an ePay payment. This option is available only if the account's associated property is set up for ePay . For more information, refer to Set Up ePay for Tenants and Prospects .

 When this option is checked, the Reference field is automatically updated to ePay and cannot be edited.

 Related Preferences

 You can edit the ePay settings for tenants, such as specifying default ePay bank accounts, set warning limits for ePay transactions, and establish platform fees for tenant and prospect ePay transactions, in system preferences. For more information, refer to Tenant ePay (System Preferences) .

 View Receipt

 Check to generate a printable receipt after accepting the payment.
