# Owner ePay (System Preferences)

Source: https://rmxhelp.rentmanager.com/Topics/Express/System/System-Preferences/ePay-Owner.htm

These system preferences control default bank accounts, warning limits, and platform charges that should be applied for owner contributions processed using ePay .

 Related Privileges

 Group
 Privilege
 Column

 System

 System Preferences

 View, Edit

 Owners

 Owners

 View

 ePay

 Access ePay Settings

 Enabled

 Set up and perform ePay operations

 Enabled

 For more information, refer to Control User Access .

 -
 Go to arrow_forward Administration , then go to Preferences arrow_forward System Preferences arrow_forward ePay arrow_forward Owner ePay .
The System Preferences: ePay - Owner ePay page displays.

 -
 Edit the settings as desired. Each setting is described in the headings below.

 -
 Click Save .
The system preference configuration is updated.

 System Defaults

 In this section, you can select a default bank account for receiving ePay transaction and set a warning limit when receiving a tenant ePay payment equal to or beyond the specified threshold.

 Option
 Description

 Platform Fee Information

 Click this link to view a disclaimer about the application of platform fees. Rent Manager cannot provide specific guidance on the implementation of platform fees, as these requirements vary by contract and local, state and federal laws.

 ePay Banks

 Assign ePay IDs (provided by Zego ) to any of your bank accounts that are involved in ePay transactions, such as owner withdrawals and contributions .

 Only banks assigned an ePay ID can be used for ePay transactions.

 Warning Limit

 Enter a value to display a warning message when an ePay transaction involving an owner is equal to or beyond the specified threshold. For example, to have a warning display whenever a user attempts to process an ePay  transaction that is five hundred dollars or more, enter 500 .

 Zego Platform Fees

 Platform fees are collected for transactions that are processed differently than traditional methods, such as cash or checks. Electronic payments in Rent Manager are processed through Zego ePay , and platform fees are collected by Zego . The fields below customize how the platform fees are collected.

 Related Preferences

 If the Have Zego manage platform fees option is enabled in system preferences, the fields below are replaced by a list of platform fees Zego automatically collects directly from the ePay transaction. Click Update ePay Fees to generate the most up-to-date platform fee information directly from Zego . For more information, refer to General ePay (System Preferences) .

 Preference
 Description

 Charge platform fees in Rent Manager for

 Check the following options to determine how platform fees are charged on owner ePay transactions in Rent Manager .

 Enter the flat fee dollar amount(s) in the field(s) to the right. Optionally, check Percentage and enter a value to charge a percentage of the amount collected instead of a flat fee.

 ACH

 Check to charge platform fees on ACH transactions in Rent Manager .

 Credit Card

 Check to charge platform fees on credit card transactions in Rent Manager .

 Debit Card

 Check to charge platform fees on debit card transactions in Rent Manager .

 Charge platform fees in Owner Web Access for

 Check the following options to determine how platform fees are charged on owner contributions in Owner Web Access (OWA) .

 Enter the flat fee dollar amount(s) in the field(s) to the right. Optionally, check Percentage and enter a value to charge a percentage of the amount collected instead of a flat fee.

 ACH

 Check to charge platform fees on ACH transactions in OWA .

 Credit Card

 Check to charge platform fees on credit card transactions in OWA .

 Debit Card

 Check to charge platform fees on debit card transactions in OWA .

 Liability Account

 Select a liability general ledger account to track platform fees charged for owner ePay contributions. This account prevents platform fees from being wrongly recorded as income. When an owner pays a platform fee, this account's balance increases. When you are charged by Zego for the platform fee, this account's balance decreases.
