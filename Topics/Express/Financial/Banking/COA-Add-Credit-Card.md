# Add a Credit Card Account

Source: https://rmxhelp.rentmanager.com/Topics/Express/Financial/Banking/COA-Add-Credit-Card.htm

General ledger (GL) accounts can be created for credit cards, which are used to track credit card liability transactions based on your real-life credit card accounts. For example, some liabilities are not related to credit cards, like security deposits. When you set up a separate GL account for a credit card as opposed to a security deposit, you are able to match your real-life finances when performing actions such as credit card reconciliations.

 Warning

 Please speak with your accountant about the financial implications to ensure this is the best course of action for your business.

 Related Privileges

 Group
 Privilege
 Column

 Accounting

 General ledger accounts

 Add, View

 For more information, refer to Control User Access .

 To add a new credit card account, do the following:

 -
 Go to   arrow_forward Accounting arrow_forward General arrow_forward Chart of Accounts .
The Chart of Accounts page displays.

 -
 Click Add GL Account .

 -
 In the Type field, select Credit Card .

 -
 Enter the following information for a new credit card account:

 Field
 Description

 Active

 This option is checked by default, allowing the account to be assigned to transactions for tracking finances linked to this account. If unchecked, you can create the GL account, but it cannot be used until this box is checked.

 Associated Card Numbers

 The Last Four Digits of each credit card to be linked to this GL account. These are used when uploading Smart Receipts to validate if a company credit card was used for the purchase. For more information, refer to Smart Receipts .

 Enter the last four digits and then click to add the number. If there are multiple cards associated with the GL account, repeat to add the last four digits of each card. Each number added displays to the right of the Associated Card Numbers field.

 Description

 A more detailed summary of the account. This is for internal use and does not display on all reports but is useful when determining differences between various GL accounts that are similarly named and numbered.

 GL Account No

 The unique alphanumeric account number to be used as a system-wide identifier for the new GL account.

 The next available account number automatically populates based on the Type you select. If you are building on the Rent Manager default chart of accounts, it is recommended you follow the existing numerical system to keep your chart of accounts clean and easy to follow.

 The default numbers for credit card accounts label them as liabilities or accounts payable, so your credit card account should be assigned a number from 2000 to 2999.

 Name

 A unique name that matches your real-life account to identify its purpose at a glance. This name displays when expensing this GL account and on some reports such as the Balance Sheet and Financial Statement reports.

 More Information

 As a best practice, add the last four digits of the real-life account number to the GL name. Doing so is particularly helpful when an electronic reconciliation sync is done for bank and credit card accounts.

 Selected Users

 The Rent Manager users who require access to the bank account when managing its financial transactions.

 More Information

 Users with the option *** All Banks/Credit Cards enabled on their user account are selected by default. For more information, refer to Limit Access to a Bank or Credit Card .

 Subaccount of

 If this account is a child account of a larger GL account, search for a GL account from the drop-down list to act as the parent GL account for this new account.

 Think of parent accounts as category headings. Actual finances are tracked in the subaccounts.

 In the following example, the 2100 Refundable Deposits account acts as a parent account, with accounts 2100 through 2103 representing subaccounts to specifically track different types of security deposit funds.

 For this reason, it is a best practice to not use parent accounts to track transactions in Rent Manager .

 Warning

 If you choose a parent account, it must be the same type GL account as the child account. If you choose a parent account of a different type, your new account will automatically switch to the parent account's GL account type.

 Type

 These account types impact your financial reporting and the organization of all financial data.

 Indicating that an account is a Credit Card type account causes this account to show as a liability on reports, such as the Balance Sheet or the Financial Statement .

 -
 When you are satisfied with the information you have entered, click Save & Close . Alternatively, click Save & New to continue adding credit card accounts.
The credit card-type account(s) is added to the Chart of Accounts page.
