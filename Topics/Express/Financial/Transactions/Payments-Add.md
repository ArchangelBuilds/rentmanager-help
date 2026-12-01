# Add a Payment

Source: https://rmxhelp.rentmanager.com/Topics/Express/Financial/Transactions/Payments-Add.htm

To account for the many reasons you need to handle payments in your business, Rent Manager offers multiple solutions for entering tenant and prospect payments. The payment function in Rent Manager allows you to add payments that cover a single charge, payments that cover multiple charges, or partial payments that only cover a portion of a charge.

 More Information

 The steps for adding an overpayment or prepayment are different from adding a full or partial payment. For more information, refer to Add a Prepayment or Overpayment .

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

 Take tenant payments

 Enabled

 For more information, refer to Control User Access .

 To add a payment for a tenant or prospect, do the following:

 -
 Go to arrow_forward Receivables arrow_forward Payments arrow_forward Add Payment .
The Add Payment pop-up displays.

 -
 In the Tenant/Prospect field, enter the name, unit, or account number of the tenant or prospect account from whom you are receiving the payment. Optionally, you can filter the results that populate in the Tenant/Prospect field by using the following fields:

 Field
 Description

 Properties

 Limit the results in the Tenant/Prospect field to display only tenants and/or prospects at the selected properties.

 Status

 Limit the results in the Tenant/Prospect field to display only tenants and/or prospects with the selected account status(es). Prospects display only if the Prospect option is checked in this field.

 -
 In the Payment Info tile, enter the information about your payment.

  
  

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
 In the Open Charges section's Current Payment column, verify that the correct open charges to pay are selected. If this payment does not cover all open charges, uncheck the box next to the open charge(s) that is not included in this payment.

 Option
 Description

 Full Payment

 If you are paying one or more charges in full, verify that the correct open charges to pay are selected. If this payment does not cover all open charges, uncheck the box next to the open charge(s) that is not included in this payment.

 Partial Payment

 If you are adding a payment that only partially covers an open charge, in the Current Payment column of the applicable charge, enter the partial payment amount to apply to that charge. For example, if there is an open charge for $250 and the tenant has provided a payment of $150, enter 150 .

 The dollar amount in the Amount field updates to reflect the total of all values in the Current Payment column.

 More Information

 If a tenant or prospect comes to you with multiple payments for their account, you should record each payment to reflect how the payments were deposited in real life. To do this, use the same process to enter a single payment for as many payments you received.

 For example, if a tenant gives you three checks to cover three separate open charges, enter each check for each payment, one at a time.

 -
 In the New Late Fees column, verify the late fee amount is correct or enter the desired late fee amount for each charge. This column displays only if any daily (or per-day) late fees have accumulated for the open charges based on the date the charge was posted and the payment's Transaction Date .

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

 Overpayment

 If the full Amount of the payment exceeds the total Amount Due , the exceeded amount displays.

 Overpayment = Amount – Amount Due

 Optionally, you can manually enter an amount to this field, and the Amount field updates automatically to include the overpayment.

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
The partial payment is recorded for the prospect or tenant.
