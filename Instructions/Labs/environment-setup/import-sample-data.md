# Import the sample Dataverse rows

The Lab 2–5 starter solutions contain the **Returns**, **Orders**, **Customer Records**, and **Products** table definitions, but not the records used in the exercises. Use this page after importing a starter if your environment doesn't already contain the sample rows. If you completed earlier labs in the same environment, check the rows before importing anything again.

## Download the sample data

Download [orders.csv](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio/raw/main/Allfiles/sample-data/orders.csv), [customer-records.csv](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio/raw/main/Allfiles/sample-data/customer-records.csv), and [products.csv](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio/raw/main/Allfiles/sample-data/products.csv). If a file opens in your browser, press **Ctrl+S** to save it. The **Returns** table starts empty; don't import a schema-only file as records.

## Check the tables before importing

In **Customer Support Rep Assistant**, check these tables:

| Table | Expected rows | Example to confirm |
| --- | --- | --- |
| **Orders** | Seven | Order **9876** for `priya@contoso.com` |
| **Customer Records** | Five | `priya@contoso.com`, preferred channel **Email**, loyalty tier **Gold** |
| **Products** | Six | SKU **BLD-100**, **Countertop Blender (700W)**, 24-month warranty |

If all the rows are present, skip the import. If a table contains *some* sample rows but not all of them, don't import the whole file again; ask your instructor or reconcile the missing rows first to avoid duplicates.

## Import any missing rows

You need the **Environment Maker** security role to import data into the environment. For each table that has **none** of its sample rows:

1. Open the table and select **Import** > **Import data from Excel**. If prompted to select a table, select the *existing* table and then **Next**. If this command isn't available, in Power Apps select **Tables** > **Import** > **Import data**, choose **Text/CSV**, and select the same existing table.

1. Select **Upload** and choose the matching CSV: `orders.csv` for **Orders**, `customer-records.csv` for **Customer Records**, or `products.csv` for **Products**.

1. Review the mappings. Confirm that **Order ID**, **Customer email**, **SKU**, the date and currency fields, and the **Preferred channel** and **Loyalty tier** choices map to their intended columns. If mapping shows an error, select **Map columns**, correct it, and select **Save changes**.

1. When **Mapping status** shows **Mapping was successful**, select **Import** and wait for it to finish. Repeat for each table missing all its sample rows.

1. Reopen the three tables and confirm the row counts and examples above. Return to your lab's setup exercise after the rows are present.
