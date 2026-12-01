# Smart Check Scan Powered by Orion AI

Source: https://rmxhelp.rentmanager.com/Topics/Express/Financial/Checks/Orion-Smart-Check-Scan.htm

The Smart Check Scan—powered by Orion AI —is a powerful tool that reads and validates check data before it reaches the ledger. This feature reads written and numeric amounts, flags discrepancies, and helps identify the correct information when it is unclear. Instead of relying on manual review, Smart Check Scan catches errors and provides clear, actionable insights as checks are scanned and processed. Checks scanned in batches load progressively and display validation status in real time. Additionally, this feature can automatically match the tenant, prospect, vendor, and owner to which the check is applied. For more information on scanning checks, refer to Scan Tenant/Prospect Checks and Scan Vendor/Owner Checks .

 More Information

 This feature is licensed and must be purchased separately. For more information, contact your sales representative at sales@rentmanager.com .

 Catch Check Scanning Discrepancies with Orion AI

 When scanning a check, Smart Check Scan automatically reviews for discrepancies. If there is a discrepancy, such as the numeric and the written amounts of the check do not match, Orion AI flags the error. The batch of scanned checks can be posted only if the user has the privileges to override the discrepancy. Without the override privilege, the check with the discrepancy must be removed before the batch can be processed, helping to maintain your financial data's integrity and reduce mistakes.

 Related Preferences

 If Auto fill tenant balance when check scanner does not read amount is enabled in system preferences, a scanned check’s Amount is automatically set to the account’s full balance when the scanner fails to read the written (non numeric) amount from the check's dollar line. If the check scanner successfully reads the written (non-numeric) amount from check, the amount read by the scanner is automatically entered in the Amount field. For more information, refer to Check Scanning (System Preferences) .

 Match Scanned Checks to Rent Manager Entity Accounts

 Smart Check Scan can recognize the name on the scanned check and search your Rent Manager database for a matching account (tenant, prospect, vendor, or owner). If a single match is found with a high confidence score, the payer field is automatically populated with the matched account.

 Once an account has been matched, Rent Manager remembers the associated routing and account numbers and will match to that account whenever that routing and account number combination is scanned in the future. If the account and routing numbers do not have a matched account, Rent Manager examines the check's payer name and payer address and locates an account with matching information. If multiple accounts are identified with high confidence of possible matches, the Account Matches pop-up displays, where you can select the account to use from the drop-down list.
