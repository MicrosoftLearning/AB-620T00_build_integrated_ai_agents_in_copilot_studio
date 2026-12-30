---
lab:
   title: '2.0: Import the Dataverse tables and sample data'
   description: Import four Dataverse table definitions into your existing agent environment, then import the sample records used in the remaining labs.
   duration: 30 minutes
   level: 300
   islab: true
   primarytopics:
     - Microsoft Copilot Studio
---

# Import the Dataverse tables and sample data

The workflows, Dataverse tools, and specialist agent that you build in the remaining labs use four Dataverse tables:

| Table | Where you use it | Starting data |
| --- | --- | --- |
| **Returns** | Lab 2 workflows write return authorizations and refund outcomes to this table. | None |
| **Orders** | Lab 3 grounds the agent in order data. | Seven orders, including order **9876** for `priya@contoso.com` |
| **Customer Records** | Lab 3 grounds the agent in customer profiles. | Five customers, including `priya@contoso.com` |
| **Products** | Lab 4 grounds the Fulfillment agent in product data. | Six products, including SKU **BLD-100** |

In this exercise, you prepare the agent and four tables for Lab 2. If you completed Lab 1, keep your agent and add the table definitions with the additive solution. If you are starting at Lab 2, import the complete Lab 2 starter instead. Neither ZIP contains sample records; import any missing rows separately.

You will complete the following tasks:

- Choose the additive solution or the complete Lab 2 starter.
- Import the components missing from your environment.
- Import any missing sample rows.
- Confirm the starting state.

Allow approximately **30 minutes** for this setup. Import times vary by environment; the manual table-creation fallback takes longer.

## Before you start

Use a Copilot Studio environment with Dataverse and permission to import solutions and data. If you need an environment, complete [Lab 1, Exercise 1](../lab-1-design-and-configure-agent/exercise-1-create-environment.md); you don't need to complete the remaining Lab 1 exercises when using the Lab 2 starter. Choose one route:

- **Continue from Lab 1:** Keep the **Customer Support Rep Assistant** agent you created in this environment. If its four tables are missing, import the additive package; it does not replace your agent.
- **Start at Lab 2:** In an environment without a **Customer Support Rep Assistant** solution, import the Lab 2 starter. It includes the agent and four table definitions. Don't import an unmanaged starter over existing work; it can overwrite customizations.

> [!NOTE]
> If your agent and all four tables already exist, skip the solution import and check the rows in Task 3. If only some tables exist, ask your instructor before importing another package. The [manual table-creation fallback](../environment-setup/dataverse-manual-provisioning.md) supplies tables, **not** a missing agent.

## Task 1 — Download the solution and sample data you need

Download one solution ZIP for the route you chose and the files that supply missing sample rows. The Returns table starts empty in a new environment.

1. If you completed Lab 1 but need the tables, download [additive-components.zip](../environment-setup/starter-solutions/additive-components.zip). If you are starting at Lab 2 without the agent, download [lab-2-starter.zip](../environment-setup/starter-solutions/lab-2-starter.zip). **Use only one ZIP.** Save it without extracting or modifying it. If your agent and all four tables already exist, skip the ZIP download.

1. Download the following CSVs for tables that don't have the sample rows. If a file opens in the browser instead of downloading, press **Ctrl+S** to save it.

    - [orders.csv](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio/raw/main/Allfiles/sample-data/orders.csv)
    - [customer-records.csv](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio/raw/main/Allfiles/sample-data/customer-records.csv)
    - [products.csv](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio/raw/main/Allfiles/sample-data/products.csv)

1. Note where you saved any ZIP and CSV files. You'll use them in Tasks 2 and 3 if your environment needs them.

## Task 2 — Import the missing solution components

Import the solution you chose if your agent or tables are missing. If you imported the additive package, add its tables to your existing agent solution. The complete starter already includes both the agent and tables.

1. In [Microsoft Copilot Studio](https://copilotstudio.microsoft.com/) at `https://copilotstudio.microsoft.com`, make sure you're in the correct environment. Select the ellipsis (**...**) next to your account name, and then select **Solutions**.

   > [!NOTE]
   > If **Solutions** reroutes you to the classic Power Apps experience, select the ellipsis (**...**) next to your account name and select **Solutions** again.

1. If your agent and all four tables already exist, skip the import and go to Task 3. Otherwise, on the command bar, select **Import solution**, choose the ZIP from Task 1, and select **Next** > **Next**. If prompted, select or create connections for this environment, enter any required target values, and select **Import**. Wait for the import to complete. If it fails, review the import log before continuing.

1. In **Solutions**, confirm **AB-620 Additive Components** is present if you used the additive ZIP, or **Customer Support Rep Assistant** if you used the complete starter. Open **Customer Support Rep Assistant** and confirm the agent is present.

1. **Only if you imported the additive package:** Open **Customer Support Rep Assistant**, select **Objects** or **See all**, then **Add existing** > **Table**. Select **Returns**, **Orders**, **Customer Records**, and **Products**. Select **Next**, choose **Include all objects** for each table, and select **Add**. The complete starter already includes these tables.

1. Confirm the tables appear in your agent solution. Their columns use the `sup` publisher prefix.

1. Set **Customer Support Rep Assistant** as your preferred solution if it isn't already. On the **Solutions** page, select **Set preferred solution** on the command bar, choose **Customer Support Rep Assistant (sup)**, and then select **Apply**.

## Task 3 — Import the sample data

Import the sample rows into the existing Orders, Customer Records, and Products tables. A solution import doesn't carry their records, so newly imported tables need the CSVs. If Skillable, an instructor, or an earlier lab already provided data, check the tables before importing: skip any complete sample set, and ask your instructor or reconcile missing rows if a table has only *some* sample rows. Don't import the whole file again and create duplicates. The expected rows are listed in Task 4.

1. In the **Customer Support Rep Assistant** solution, locate and open the **Orders** table. Check whether order **9876** for `priya@contoso.com` is already present. Check **Customer Records** for `priya@contoso.com` and **Products** for SKU **BLD-100**. If a table has only *some* sample rows, ask your instructor before importing the whole file so you don't create duplicates.

1. For any table missing **all** its sample rows, open the matching table and select **Import** > **Import data from Excel**. If this command isn't available, in Power Apps select **Tables** > **Import** > **Import data with Dataflows** > **Text/CSV** and choose the same existing table.

1. Select **Select from device** and select the matching CSV that you downloaded in Task 1: `orders.csv` for **Orders**, `customer-records.csv` for **Customer Records**, or `products.csv` for **Products**.

1. If prompted to select a table, select the existing table and then **Next**.

1. Review the column mappings before you import the data. The CSV headers match the table column display names. Verify that each source column maps to the correct table column, especially date, currency, and choice columns. To resolve a mapping error, select **Map columns**, update the mapping, and then select **Save changes**.

1. Confirm that the required columns are mapped and ready for import, then select **Import** and wait for it to finish. Repeat for each table that is entirely missing its sample rows.

## Task 4 — Confirm the starting state

Confirm that everything is in place before you author workflows. If something's missing, fix it now so that the workflows you author have tables to read from and write to.

1. If you imported a solution or added tables in Task 2, select **Publish all customizations** in **Customer Support Rep Assistant**. If your environment already contained the agent and tables, skip this step.

1. Open the **Customer Support Rep Assistant** agent. Confirm that its instructions, `product-troubleshooting` and `faq-lookup` skills, memory, and safety settings are present. If you started at Lab 2, check this imported agent before creating workflows.

1. Open the **Returns** table. Confirm that the primary column is **Authorization number** and that the table has seven other columns: **Customer email**, **Order ID**, **Reason**, **Condition**, **Expected refund**, **Status**, and **Approved by**. It starts with no rows. The first workflow you author writes the first row.

1. Open the **Orders** table and confirm it has seven sample rows, including order **9876** for `priya@contoso.com`.

1. Open **Customer Records** and confirm it has five sample rows, including `priya@contoso.com` with preferred channel **Email** and loyalty tier **Gold**.

1. Open **Products** and confirm it has six sample rows, including SKU **BLD-100**, **Countertop Blender (700W)**, 24-month warranty.

> [!NOTE]
> The first time you use a connector (**Office 365 Outlook**, **Microsoft Dataverse**, or **Approvals**) in this environment, Power Automate prompts you to sign in and asks for an optional **display name** for the connection. Leave the display name blank so that Power Automate names it, or enter a short name like `Outlook - AB-620`. This prompt appears once per connector for each user in an environment. If it doesn't appear when you configure an action later in this lab, the connection already exists.

You've confirmed the agent, table definitions, and sample rows needed for Lab 2. In the next exercise, you author the return-request workflow.
