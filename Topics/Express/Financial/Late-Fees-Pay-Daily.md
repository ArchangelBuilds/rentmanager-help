# Pay Off Daily Late Fees

Source: https://rmxhelp.rentmanager.com/Topics/Express/Financial/Late-Fees-Pay-Daily.htm

Daily (also called per-day) late fees accrue each day a tenant is delinquent on a rent charge. Daily late fees are not included when posting late fees in Rent Manager , and are instead posted automatically at the moment you receive a full payment from a delinquent tenant. Rent Manager examines the payment date and uses that to calculate the late fee amount. Once a full payment is received and applied to the rent charge(s), Rent Manager applies a new late charge to the tenant's transactions for the calculated amount of all the per-day fees.

 Tenants can view their pending per-day late fee charges in Tenant Web Access (TWA) . Rent Manager users can view the pending per-day late fee charges from the Add Payment pop-up in the New Late Fees column.

 More Information

 Daily late fees are calculated only on rent charges. The charge types counted as rent charge types are established on each property's details page. For more information, refer to Property Details (Page) .

 Partial payments do not stop daily late fees from accruing; daily late fees are applied until the rent is paid in full.

 Related Privileges

 Group
 Privilege
 Column

 Tenants / Prospects

 Tenants

 View, Edit

 Receivables

 Take tenant payments

 Enabled

 For more information, refer to Control User Access .

 To process daily late fees while accepting a payment, do the following:

 -
 Go to arrow_forward Rental Info arrow_forward General arrow_forward Tenants and select a tenant.
The tenant's details page displays.

 -
 On the Transactions tile, click Add Payment .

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
 In the Open Charges section, enter information into the available columns:

 Column
 Description

 New Late Fees

 Verify the late fee amount is correct or enter the desired late fee amount for each charge.

 This column displays only if any daily (or per-day) late fees have accumulated for the open charges based on the date the charge was posted and the payment's Transaction Date .

 Current Payment

 Verify that the correct open charges to pay are selected. If this payment does not cover all open charges, uncheck the box next to the open charge(s) that is not included in this payment (such as a newer charge that has not yet accumulated late fees or a non-rent open charge).

 The dollar amount in the Amount field updates to reflect the total of all values in the Current Payment column.

 -
 In the Payment Summary tile, select additional payment options and verify the payment is being applied appropriately.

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
The Confirm Late Charge Assessment pop-up displays.

 -
 To proceed with making the payment and adding the per-day late fee charge, click Yes .
The payment and daily late fee charge are added to the tenant's list of transactions.
