# Process a Manual ePay Payment

Source: https://rmxhelp.rentmanager.com/Topics/Express/Financial/Transactions/Payments-ePay-Add.htm

Handling tenant or prospect payments via ePay is an important part of your daily business processes. In the event that an ePay payment must be completed manually, Rent Manager makes this process easy to do. Before you can process a manual ePay payment ePay payments must first be enabled on the tenant or prospect account. For more information, refer to Set Up ePay for Tenants and Prospects .

 Related Privileges

 Group
 Privilege
 Column

 Tenants / Prospects

 Tenants

 View

 Prospects

 View

 ePay

 Set up and perform ePay operations

 Enabled

 Manually process individual ePay payments

 Enabled

 Receivables

 Take tenant payments

 Enabled

 For more information, refer to Control User Access .

 To manually process a payment using ePay from a tenant or prospect account, do the following:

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

 You do not need to make a selection here, as this field will automatically update to display ePay when the Process ePay option is checked.

 -
 In the Open Charges section's Current Payment column, verify that the correct open charges to pay are selected. If this payment does not cover all open charges, uncheck the box next to the open charge(s) that is not included in this payment.

 Option
 Description

 Full Payment

 If you are paying one or more charges in full, verify that the correct open charges to pay are selected. If this payment does not cover all open charges, uncheck the box next to the open charge(s) that is not included in this payment.

 Partial Payment

 If you are adding a payment that only partially covers an open charge, in the Current Payment column of the applicable charge, enter the partial payment amount to apply to that charge. For example, if there is an open charge for $250 and the tenant has provided a payment of $150, enter 150 .

 The dollar amount in the Amount field updates to reflect the total of all values in the Current Payment column.

 -
 In the New Late Fees column, verify the late fee amount is correct or enter the desired late fee amount for each charge. This column displays only if any daily (or per-day) late fees have accumulated for the open charges based on the date the charge was posted and the payment's Transaction Date .

 -
 In the Payment Summary tile, check Process ePay to have Zego ePay process the payment electronically.

 Related Preferences

 You can edit the ePay settings for tenants, such as specifying default ePay bank accounts, set warning limits for ePay transactions, and establish platform fees for tenant and prospect ePay transactions, in system preferences. For more information, refer to Tenant ePay (System Preferences) .

 -
 Optionally, in the Payment Summary tile, select any additional payment options and verify the payment is being applied appropriately.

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

 View Receipt

 Check to generate a printable receipt after accepting the payment.

 -
 Click Add Payment . If prompted, enter your ePay password.
The ePay Payment Information pop-up displays.

 -
 Select the payment method from the following options:

 Option
 Description

 Use Account on File

 If the tenant or prospect has one or no payment methods on file, apply the account's saved payment method.

 Make Default Account

 If the tenant or prospect has one or no payment methods on file, save payment information as the new default ePay account on file for this tenant. This option cannot be selected when Use Account on File is checked.

 Account

 If the tenant or prospect has multiple ePay payment methods on file, the Account field contains a drop-down. Depending on how the tenant wishes to pay, select to Use Default Account or Use Secondary Account . Alternately, to use a different payment method, select Enter New Account Information .

 -
 In the Account Information and Billing Address tiles, verify the payment information is correct. If adding a new payment method, ensure the information is entered correctly.

 -
 In the Summary tile, enter the following information:

 Field or Section
 Description

 Posting Date

 The date the transaction displays in Rent Manager as received. ePay , however, processes the actual payment today.

 Waive Platform Fee

 The tenant is not charged a platform fee for this payment. Otherwise, the Total Payment amount at the bottom of the section includes the platform fee.

 Payment by Phone

 The user who entered this payment spoke with the tenant or prospect over the phone to approve the payment.

 Related Preferences

 You can disable this option by checking Disable "Payment by Phone" in system preferences. For more information, refer to General ePay (System Preferences) .

 -
 Once the Total Payment amount is verified as correct, click Make Payment .
The ePay Payment Information pop-up displays.

 -
 Click OK .
If the payment was approved, it and any platform fee charged display in the tenant or prospect's transactions. If the payment is not approved or contains errors, the ePay is not processed.
