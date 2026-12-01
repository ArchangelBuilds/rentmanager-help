# Add a Prepayment or Overpayment

Source: https://rmxhelp.rentmanager.com/Topics/Express/Financial/Transactions/Prepayments-Add.htm

If a tenant or prospect makes a payment before a corresponding charge is posted to their account, you can record it as a prepayment, which applies automatically to future charges. For example, if a tenant pays rent a month early, or if a prospect pays an application fee before you post the charge, you can record a prepayment to track these payments.

 You add prepayments the same way as regular payments, with the addition of specifying how the prepayment is allocated. Prepayments can be allocated toward specific future charges or left unallocated to cover any future charges. If a prospect or tenant makes a payment that exceeds the open charges on their account, it can also be recorded as overpayment when you add the prepayment to their account.

 If you manually process a payment that exceeds the open charges on a tenant or prospect's account, this is considered to be an overpayment. For example, if a tenant has open charges totaling $1,200 and makes a payment of $1,500, there is an overpayment of $300. You can then opt to preallocate the remaining $300 to specific charge types. The overpayment amount can also be automatically applied to future charges.

 More Information

 The steps for adding a full or partial payment are different from adding a prepayment or overpayment. For more information, refer to Add a Payment .

 Related Privileges

 Group
 Privilege
 Column

 Tenants / Prospects

 Tenants

 View

 Prospects

 View

 Receivables

 Tenant transactions

 Add

 Take tenant payments

 Enabled

 For more information, refer to Control User Access .

 To add a prepayment or overpayment to a tenant or prospect account, do the following:

 -
 Go to arrow_forward Receivables arrow_forward Payments arrow_forward Add Payment .
The Add Payment pop-up displays.

 -
 In the Tenant/Prospect field, enter the name, unit, or account number of the tenant or prospect account from whom you are receiving the payment. Optionally, filter the results that populate in the Tenant/Prospect field by using the following fields:

 Field
 Description

 Properties

 Limit the results in the Tenant/Prospect field to display only tenants and/or prospects at the selected properties.

 Status

 Limit the results in the Tenant/Prospect field to display only tenants and/or prospects with the selected account status(es). Prospects display only if the Prospect option is checked in this field.

 -
 In the Payment Info tile, enter the following information:

  
  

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

 -
 In the Open Charges section, depending on the type of payment you are making, do one of the following:

 Option
 Description

 Prepayment

 If this is a prepayment and there are no open charges on the account, the value entered in the Amount field automatically populates in the Payment Summary tile's Overpayment field.

 If there are open charges on the account to which the payment should not be applied, uncheck the box next to these open charges before proceeding.

 Overpayment

 If this is an overpayment, verify that the Current Payment amount entered is correct for the charge(s) you are applying the payment to. If this payment does not cover all open charges, uncheck the box next to the open charge(s) that is not included in this payment.

 The dollar amount in the Amount field updates to reflect the total of all values in the Current Payment column.

 -
 In the New Late Fees column, verify the late fee amount is correct or enter the desired late fee amount for each charge. This column displays only if any daily (or per-day) late fees have accumulated for the open charges based on the date the charge was posted and the payment's Transaction Date .

 -
 In the Payment Summary tile's Overpayment field, enter the dollar amount of the payment that is not being applied to open charges. Alternatively, in the Amount field, enter the full amount of the payment and this field automatically calculates the overpayment.

 -
 In the Payment Summary tile, select any additional payment options and verify the payment is being applied appropriately.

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

 Payment Notes

 Displays any history/note items with the Show on payments tab option enabled. If there are no items with this option checked, this field does not display.

 Process ePay

 Check to process the payment as an ePay payment. This option is available only if the account's associated property is set up for ePay . For more information, refer to Set Up ePay for Tenants and Prospects .

 When this option is checked, the Reference field is automatically updated to ePay and cannot be edited.

 Related Preferences

 You can edit the ePay settings for tenants, such as specifying default ePay bank accounts, set warning limits for ePay transactions, and establish platform fees for tenant and prospect ePay transactions, in system preferences. For more information, refer to Tenant ePay (System Preferences) .

 View Receipt

 Check to generate a printable receipt after accepting the payment.

 -
 Click Add Payment .

 -
 At the top of the pop-up, select the applicable options described below.

 Field
 Description

 Initial Prepay Unit

 The unit or rentable asset that this prepayment is associated with. If there are multiple units or assets associated with the account, the selected unit takes priority when allocating the prepayment.

 Restrict automatic allocations to the selected Unit

 If checked, future payment allocations apply only to the unit or rentable asset selected in the Initial Prepay Unit , even if the tenant has multiple leases or the prospect has multiple reserved units. If unchecked, future payment allocations can be applied to any unit or rentable asset.

 More Information

 If the Process ePay option is unchecked and the unit or rentable asset lease was already chosen in the Payment Info section, the Initial Prepay Unit field is unavailable and the Restrict automatic allocations to the selected Unit option is automatically selected.

 -
 If you want the prepayment or overpayment amount to be applied to future charges of only specific charge types (such as rent charges), in the row(s) for the charge type(s), add the Amount you want to allocate to that charge type. You can allocate the prepayment to multiple charge types, as long as the total amount allocated does not exceed the payment amount available.

 More Information

 If a Tenant Web Access (TWA) user makes an online payment that exceeds the open charges on their account, any excess amount is automatically applied to the next open charge. Online payments cannot be preallocated to specific charge types, and must be manually allocated to individual charges. For more information, refer to Clear Transaction Allocations and Apply Credits to Open Charges .

 -
 If you allocated the prepayment or overpayment to specific charge types, click Allocate . Otherwise, click Do Not Allocate to automatically apply the extra amount to any future open charge.
The Prepay Allocations pop-up closes and the prepayment or overpayment applies to future charges the next time they post to the account.

 More Information

 After a prepayment or overpayment is added, the Prepay Unit field displays on the Payment Details page, indicating the unit the allocations are associated with.
