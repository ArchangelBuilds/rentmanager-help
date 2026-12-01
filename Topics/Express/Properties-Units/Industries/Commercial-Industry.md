# Commercial Industry

Source: https://rmxhelp.rentmanager.com/Topics/Express/Properties-Units/Industries/Commercial-Industry.htm

Rent Manager is equipped to manage more than just residential real estate. A property in  Rent Manager is defined as a financial entity that generates revenue and incurs expenses. Commercial entities designed for business operations, such as offices, retail stores, shopping malls, and more, fall under this definition and therefore can be considered properties. For example, a shopping mall can be managed as a property, and each store in the mall as an occupying tenant of that property. Rent Manager has built-in tools designed for commercial management, so you can handle the complex and unique challenges of this industry. Commercial properties should be assigned a Property Type of Commercial .

 Step 1: Set Up Commercial Accounting

 Before creating your commercial portfolio, you need to have the proper settings and tools enabled and set up in Rent Manager . The first step is to establish your commercial recoverable expense (CRE) and common area maintenance (CAM) accounting information. It is recommended to set up CRE charge types and general ledger (GL) accounts. CRE is the entire pool of recoverable expenses for a commercial property, while CAM refers to the maintenance and daily operations of common areas, such as lobbies or the main concourses of shopping malls. While CAM is a part of CRE, it does not encompass all of its fees and expenses. Establishing CRE charge types allows you to collect income and link specific transactions to your uniquely created CRE GL accounts.

 Chart of Accounts

 The chart of accounts acts as the financial backbone of your operation. General ledger (GL) accounts, or chart accounts, help you determine where money comes from, goes, and how it is handled and used. The chart of accounts can be adjusted to fit your business needs, including tailoring it towards more common chart account practices for the commercial industry. These changes include creating CRE GL accounts and their corresponding charge types. The following GL accounts and charge types should be considered in the industry:

 Tool
 Description

 CRE Accounts

 Adding a CRE GL account to your chart of accounts allows you to track your commercial property's expenses, including but not limited to CAM expenses, that must be reconciled for your commercial portfolio. It is recommended that you have one CRE expense-type GL account, and two income-type GL accounts: one for a recovery charge type and one for a reconciliation charge type.

 For more information, refer to Add a CRE General Ledger (GL) Account .

 CRE Charge Types

 CRE charge types allow you to link the transactions for specific services or products with unique GL accounts and are used to recover the cost of CRE and calculate and perform a CAM reconciliation. For more information, refer to Set Up a CRE Charge Type .

 After establishing that the created GL account is a CRE account, CRE charge types can be assigned to one of the following expense types:

 GL Account Reconcile Type

 The charge type used for end-of-period tenant transactions when their portion of the expenses is posted to their account after a CAM reconciliation to balance CRE income and expenses.

 GL Account Recovery Type

 The charge type examined on tenant accounts to determine the charges applied to each tenant account.

 When a CAM reconciliation is performed, the expenses on this GL account are checked against the charges on tenant accounts with this charge type, the corresponding difference between your expenses and these tenant charges determines the charge amount for the Reconcile Type charge type.

 Track Retail Sales

 Retail sales are typically the main source of income for your retail commercial tenants. In some cases, commercial leases have clauses that require the consistent tracking of the tenant's retail sales. For example, a clause in the lease contract may require that a portion of the tenant's rent be a percentage of their monthly sales. You can enable retail sales tracking in Rent Manager to record your tenant's monthly sales totals through their commercial lease. For more information, refer to Track Retail Sales on a Commercial Lease .

 Step 2: Customize Commercial Settings

 Before creating your commercial portfolio, make sure to consider the other settings you can customize to best fit your commercial business needs. You can create your own specialized fields to track information when necessary, and set system-wide settings and preferences to have Rent Manager 's functionality tailored to your industry.

 Commercial Lease UDFs

 User-defined fields (UDFs) are custom fields you can make to track information that Rent Manager does not track by default. Create UDFs to capture any information and include any data that’s important to your business, such as multiple lease locations, CAM reconciliation dates, and more. For more information, refer to Add a User Defined Field .

 More Information

 In some cases, UDF information can be sensitive and should not be accessible to all users, such as lockbox key codes. You can control access to those UDF values by creating encrypted text UDFs and setting user privileges. For more information, refer to Add an Encrypted User Defined Field .

 System Preferences

 You can set Rent Manager system defaults for commercial tenants that affect the information tracked on their leases. For more information, refer to Commercial (System Preferences) .

 Step 3: Create Commercial Portfolio

 Once you've established your settings and financial information, you can set up your commercial portfolio in Rent Manager , consisting of your commercial properties, tenants, and lease contracts for the tenants.

 Add Commercial Properties

 To create a commercial property, go to arrow_forward Rental Info arrow_forward General arrow_forward Properties . Then, click Add Property . In the Property Type field, select Commercial from the drop-down list.

 These properties can be in the form of, but not limited to, offices, hotels, industrial complexes, malls, or retail stores. All transactions (tenant or prospect payments, journal entries, and so on) in Rent Manager are linked to at least one property, offering better data organization and reporting capabilities. For more information, refer to Add a Commercial Property

 Add Commercial Tenants

 Tenants in Rent Manager are most commonly defined as lease-holders of units at a property. In the commercial industry, tenants can be owners of a commercial property, retail stores within a shopping mall, an occupying company office within a large business office building, and more. A tenant's commercial information is established on their lease. Create commercial tenants in your Rent Manager database and enter information regarding the tenant that best fits your business operations. For more information, refer to Add a Tenant .

 While adding your commercial tenants, you can create their CRE recurring charges, primarily used to distribute the expenses related to owning and maintaining the facility, including maintenance, taxes, and insurance. You can also add CRE recurring charges at any time after the tenant is created from the tenant's account. For more information, refer to Add a CRE Recurring Charge .

 Add Commercial Leases

 Commercial leases allow you to create charge escalations, track retail sales, and configure fees and pro rata share percentages. Commercial lease information is used by tools in Rent Manager such as CAM reconciliations, retail sales, CRE expense tracking, and commercial reports.

 To add a commercial lease to a tenant, go to arrow_forward Rental Info arrow_forward General arrow_forward Tenant Register and select a tenant who is linked to a commercial property. Then on the Leases tile, click arrow_forward Add Lease and check Commercial Lease .

 For more information, refer to Add a Commercial Lease .

 Next Steps

 After setting up your commercial portfolio, perform your commercial property management duties in Rent Manager , such as posting non-recurring CREs, CAM reconciliations, performing CAM expense adjustments, and more.

 Post Non-Recurring CRE

 Non-recurring CRE fees are one-time expenses typically related to owning and maintaining your facilities, such as building renovations or a pest fumigation. These one-time expenses can be posted and split among your commercial tenants in many, customizable ways in Rent Manager . For more information, refer to Post Non-Recurring CRE .

 CAM Reconciliation

 CAM reconciliation is the process of comparing the total amount of CRE incurred by selected properties and the corresponding CRE charges posted to tenants of those properties over a specified period of time to determine if your tenants were over- or under-charged to cover the actual CRE for the respective properties. Rent Manager can make these calculations for you based on your customizations and settings. After the calculation, your tenants receive either a credit or a charge to their account(s), depending on the result. For more information, refer to CAM Reconciliation .

 CAM Expense Adjustments

 You can make one-time CAM expense adjustments to an expensed GL account for a specific charge or to account for one-time exceptions or discounts. The purpose of these adjustments is to ensure that your CAM reconciliation values are accurate. These adjustments do not display on any financial statements, they only affect the reconciliation. Additionally, you can amortize the adjustment to split the amount evenly over a specified number of months or years. For more information, refer to Add a One-Time CAM Expense Adjustment and Add Amortization Expense Adjustment .

 Reporting

 Rent Manager delivers a variety of commercial-specific reports to streamline the documentation and communication process.

 Reports

 The following reports are recommended for this industry:

 Report
 Description

 Commercial Rent Roll

 Displays commercial tenant lease information to track commercial leases and analyze current and annual financial standings. For more information, refer to Commercial Rent Roll (Report) .

 CAM Reconciliation Statement

 Displays a breakdown of the CAM activity for each commercial tenant, examining CRE charges posted to the tenant over the selected date range compared to the correlating CRE expenses that have been paid out by the property. For more information, refer to CAM Reconciliation Statement (Report) .

 Retail Sales

 Displays the retail sales amounts entered for commercial tenants at your properties for a selected month, providing an indication of how your commercial tenants are performing. For more information, refer to Retail Sales (Report) and Retail Sales History (Report) .

 CAM Expense Breakdown

 Displays the total property CAM expense, the selected commercial tenant's share of the expense minus any capped amount, the total amount charged against the CAM expense, and the reconciliation amount over a specified date range. For more information, refer to CAM Expense Breakdown (Report) .

 Tenant CAM Expense Adjustments

 Displays the amortization and one-time expense adjustments that were charged to tenants, allowing you to verify that the correct expense adjustments are set up for tenants before performing a CAM reconciliation. For more information, refer to Tenant CAM Expense Adjustments (Report) .

 Dashboard Tiles

 The Previous Month Retail Sales dashboard tile displays a list of commercial tenants who have not had retail sales amounts entered for the previous month. The name of the tenant and the unit tied to their commercial lease display. For more information, refer to Previous Month Retail Sales (Dashboard Tile) .
