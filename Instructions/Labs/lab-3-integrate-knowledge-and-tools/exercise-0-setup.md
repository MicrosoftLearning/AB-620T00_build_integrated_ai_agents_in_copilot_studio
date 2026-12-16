---
lab:
  title: '3.0: Set up the starting state for data and tools'
  description: Import a prior-lab agent solution when needed, then check its Dataverse data and workflow connections before adding tools.
  duration: 20 minutes
  level: 300
  islab: true
  primarytopics:
    - Microsoft Copilot Studio
---

# Set up the starting state for data and tools

In this exercise, you prepare the **Customer Support Rep Assistant** for Dataverse and external tools. Keep the agent you built in the previous lab, or import the Lab 3 starter if you are starting here.

You will complete the following tasks:

- Check whether you already have the required agent and workflows.
- Import the starter solution if you need that state.
- Check the sample data and target connections.

This exercise should take approximately **20** minutes to complete if you need to import the starter and its sample data.

## Before you start

You need access to Copilot Studio in an environment with Dataverse, permission to import solutions and data if starting here, and approved test accounts for the workflows. If you need an environment, complete [Lab 1, Exercise 1](../lab-1-design-and-configure-agent/exercise-1-create-environment.md) first; you don't need the other Lab 1 exercises when importing this starter.

If you completed [the previous lab](../lab-2-add-workflows-to-agent/exercise-3-monitor-runs.md) in this environment, **keep that solution**. Don't import an unmanaged starter over existing work: it can overwrite customizations. For a fresh start, use an environment without a **Customer Support Rep Assistant** solution. The starter contains the agent, workflows, and table definitions, **not** sample rows.

## Task 1 — Check the existing starting state

Check for the agent and its return and refund workflows before downloading a ZIP.

1. In **Solutions**, open **Customer Support Rep Assistant** if it already exists. Confirm the agent has its instructions and both `product-troubleshooting` and `faq-lookup` skills.

1. Confirm `Create return authorization` and `Approve refund request` are in the solution and attached to the agent as tools. Check that **Returns**, **Orders**, **Customer Records**, and **Products** exist.

1. If all components are present, skip Task 2. If the solution is incomplete, resolve it or use a clean environment rather than importing a starter over it. The [manual table fallback](../environment-setup/dataverse-manual-provisioning.md) cannot restore missing agents or workflows.

## Task 2 — Import the starter when starting here

Import the cumulative Lab 3 starter only if you don't already have the configured agent and the return authorization, and refund request workflows.

1. Download [lab-3-starter.zip](../environment-setup/starter-solutions/lab-3-starter.zip) without extracting or modifying it.

1. In [Microsoft Copilot Studio](https://copilotstudio.microsoft.com/) at `https://copilotstudio.microsoft.com`, select the environment you prepared, open the ellipsis (**...**) next to your account name, and select **Solutions**.

   > [!NOTE]
   > If **Solutions** reroutes you to the classic Power Apps experience, select the ellipsis (**...**) next to your account name and select **Solutions** again.

1. Select **Import solution**, choose the downloaded ZIP, and select **Next** > **Next**. If prompted, select or create connections for this environment. Review missing dependencies and select **Import**. Wait for completion; if it fails, review the import log before continuing.

1. Set **Customer Support Rep Assistant** as your preferred solution if it isn't already. On the **Solutions** page, select **Set preferred solution** on the command bar, choose **Customer Support Rep Assistant (sup)**, and then select **Apply**.

## Task 3 — Check data and connections

Check the target state before invoking an imported workflow or adding the new tools.

1. Follow [Import the sample Dataverse rows](../environment-setup/import-sample-data.md) to import any missing sample rows. Verify that the Dataverse tables contain seven **Orders**, five **Customer Records**, and six **Products** rows; import only missing sets of rows. Don't reimport data that's already present. The **Returns** table can be empty.

1. Open the **Customer Support Rep Assistant** agent. Confirm that its instructions, `product-troubleshooting` and `faq-lookup` skills, memory, safety settings, and both **Create return authorization** and **Approve refund request** workflows are attached as tools.

1. Open each imported workflow and confirm the connections belong to your target account, Dataverse actions use the current account connection and the **Returns** table, email or approval recipients are approved for testing. Reconnect, save, and publish changes as needed **before** running either workflow.

1. Confirm order **9876** and customer `priya@contoso.com` exist. If the package or a required connection doesn't work in this environment, stop and ask your instructor or complete the earlier labs in sequence; don't treat a failed import as a ready starting state.

You've prepared the agent, workflows, and sample data for this lab. In the next exercise, you add Dataverse lookup tools.
