---
lab:
  title: '4.0: Set up the starting state for a specialist agent'
  description: Import a prior-lab agent solution when needed, then check its data and tool connections before creating a specialist.
  duration: 20 minutes
  level: 300
  islab: true
  primarytopics:
    - Microsoft Copilot Studio
---

# Set up the starting state for a specialist agent

In this exercise, you prepare the **Customer Support Rep Assistant** as the orchestrator for a Fulfillment specialist. Keep the agent and tools you built in the previous lab, or import the Lab 4 starter if you are starting here.

You will complete the following tasks:

- Check whether you already have the required orchestrator and tools.
- Import the starter solution if you need that state.
- Check sample data and target connections.

This exercise should take approximately **20** minutes to complete if you need to import the starter and its sample data.

## Before you start

You need access to Copilot Studio in an environment with Dataverse, permission to import solutions and data if starting here, and approved test accounts for the connectors and workflows. If you need an environment, complete [Lab 1, Exercise 1](../lab-1-design-and-configure-agent/exercise-1-create-environment.md) first; you don't need the other Lab 1 exercises when importing this starter.

If you completed [the previous lab](../lab-3-integrate-knowledge-and-tools/exercise-3-connector-and-workflow-tools.md) in this environment, **keep that solution**. Don't import an unmanaged starter over existing work: it can overwrite customizations. For a fresh start, use an environment without a **Customer Support Rep Assistant** solution. The starter contains the orchestrator, tools, workflows, and table definitions, **not** sample rows. You create the Fulfillment agent in Exercise 1.

## Task 1 — Check the existing starting state

Check for the orchestrator, its tools, and its tables before downloading a ZIP.

1. In **Solutions**, open **Customer Support Rep Assistant** if it already exists. Confirm the agent has its instructions and both `product-troubleshooting` and `faq-lookup` skills.

1. Confirm **Create return authorization** and **Approve refund request** are attached as tools. Check for the **Orders** and **Customer Records** Dataverse lookup tools, the Outlook email tool, and the Work IQ tool.

1. Confirm **Returns**, **Orders**, **Customer Records**, and **Products** exist. If all components are present, skip Task 2. If the solution is incomplete, resolve it or use a clean environment rather than importing a starter over it. The [manual table fallback](../environment-setup/dataverse-manual-provisioning.md) cannot restore missing agents, tools, or workflows.

## Task 2 — Import the starter when starting here

Import the cumulative Lab 4 starter only if you don't already have the orchestrator and tools.

1. Download [lab-4-starter.zip](../environment-setup/starter-solutions/lab-4-starter.zip) without extracting or modifying it.

1. In [Microsoft Copilot Studio](https://copilotstudio.microsoft.com/) at `https://copilotstudio.microsoft.com`, select the environment you prepared, open the ellipsis (**...**) next to your account name, and select **Solutions**.

   > [!NOTE]
   > If **Solutions** reroutes you to the classic Power Apps experience, select the ellipsis (**...**) next to your account name and select **Solutions** again.

1. Select **Import solution**, choose the downloaded ZIP, and select **Next** > **Next**. If prompted, select or create connections for this environment. Review missing dependencies and select **Import**. Wait for completion; if it fails, review the import log before continuing.

1. Open **Customer Support Rep Assistant** and select **Publish all customizations**. If necessary, on the **Solutions** page select **Set preferred solution** on the command bar and choose **Customer Support Rep Assistant**.

## Task 3 — Check data and connections

Check the orchestrator and product catalog before creating the Fulfillment agent.

1. Follow [Import the sample Dataverse rows](../environment-setup/import-sample-data.md) to import any missing sample rows. Verify that the Dataverse tables contain seven **Orders**, five **Customer Records**, and six **Products** rows; import only missing sets of rows. Don't reimport data that's already present. The **Returns** table can be empty.

1. Confirm the orchestrator has the `product-troubleshooting` and `faq-lookup` skills. In the **Tools** section, check that **Send ad-hoc email**, **Work IQ**, **Create return authorization**, **Approve refund request**, **List Orders**, and **List Customer Records** are attached. Work IQ requires access and a connection in the target tenant; if it doesn't load, flag the gap rather than assuming it transferred with the ZIP.

1. Review the imported tools and workflows for sign-in connections and Dataverse environment and table selections. Confirm email and approval recipients are approved for testing. Reconnect, save, and publish changes as needed **before** invoking any workflow.

1. Confirm order **9876**, customer `priya@contoso.com`, and SKU **BLD-100** are present. The Fulfillment agent is not required until Exercise 1. If a necessary component or connection cannot be restored, stop and ask your instructor or complete the earlier labs in sequence.

You've prepared the orchestrator and sample data for this lab. In the next exercise, you create the Fulfillment agent.
