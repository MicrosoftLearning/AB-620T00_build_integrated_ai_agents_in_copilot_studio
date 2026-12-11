---
lab:
  title: '5.0: Set up the starting state for evaluation'
  description: Import a prior-lab multi-agent solution when needed, then check its data, connections, and notification recipient before evaluation.
  duration: 20 minutes
  level: 300
  islab: true
  primarytopics:
    - Microsoft Copilot Studio
---

# Set up the starting state for evaluation

In this exercise, you prepare the **Customer Support Rep Assistant** and its connected **Fulfillment agent** for evaluation. Keep the solution you built in the previous lab, or import the Lab 5 starter if you are starting here.

You will complete the following tasks:

- Check whether you already have the complete multi-agent solution.
- Import the starter solution if you need that state.
- Check sample data, connections, and notification recipients.

This exercise should take approximately **20** minutes to complete if you need to import the starter and its sample data.

## Before you start

You need access to Copilot Studio in an environment with Dataverse, permission to import solutions and data if starting here, and approved test accounts for the connectors and workflows. If you need an environment, complete [Lab 1, Exercise 1](../lab-1-design-and-configure-agent/exercise-1-create-environment.md) first; you don't need the other Lab 1 exercises when importing this starter.

If you completed [the previous lab](../lab-4-configure-multi-agent-solution/exercise-3-connect-and-test.md) in this environment, **keep that solution**. Don't import an unmanaged starter over existing work: it can overwrite customizations. For a fresh start, use an environment without a **Customer Support Rep Assistant** solution. The starter contains the agents, tools, workflows, and table definitions, **not** sample rows.

> [!IMPORTANT]
> The supplied evaluation test set is designed with read-only prompts and doesn't explicitly request workflow actions or email. The agent still has action tools and can select them, so use an isolated environment and controlled email and approval recipients. The baseline doesn't validate action workflows; test those separately.

## Task 1 — Check the existing starting state

Check for both agents, their workflows, and Dataverse tables before downloading a ZIP.

1. In **Solutions**, open **Customer Support Rep Assistant** if it already exists. Confirm the orchestrator and its connected **Fulfillment agent** are present.

1. Confirm **Create return authorization** and **Approve refund request** are attached to the orchestrator, and **Create shipment request** is attached to Fulfillment. Check for **Returns**, **Orders**, **Customer Records**, and **Products**.

1. If all components are present, skip Task 2. If the solution is incomplete, resolve it or use a clean environment rather than importing a starter over it. The [manual table fallback](../environment-setup/dataverse-manual-provisioning.md) cannot restore missing agents, tools, or workflows.

## Task 2 — Import the starter when starting here

Import the cumulative Lab 5 starter only if you don't already have the multi-agent solution.

1. Download [lab-5-starter.zip](../environment-setup/starter-solutions/lab-5-starter.zip) without extracting or modifying it.

1. In [Microsoft Copilot Studio](https://copilotstudio.microsoft.com/) at `https://copilotstudio.microsoft.com`, select the environment you prepared, open the ellipsis (**...**) next to your account name, and select **Solutions**.

1. Select **Import solution**, choose the downloaded ZIP, and select **Next**. If prompted for **Shipment Email Recipient**, enter an approved test mailbox in **your** tenant; do not use a customer address. Select or create connections for this environment, review missing dependencies, and select **Import**. Wait for completion; if it fails, review the import log before continuing.

1. Open **Customer Support Rep Assistant** and select **Publish all customizations**. If necessary, on the **Solutions** page select **Set preferred solution** on the command bar and choose **Customer Support Rep Assistant**.

## Task 3 — Check data, tools, and notification safety

Check the imported multi-agent state and connections before running the 9-item baseline evaluation.

1. Follow [Import the sample Dataverse rows](../environment-setup/import-sample-data.md). Check for seven **Orders**, five **Customer Records**, and six **Products** rows; import only missing sets of rows.

1. Confirm the orchestrator has its skills, Dataverse lookup tools, Outlook tool, and Work IQ tool. Confirm **Fulfillment agent** is connected, has a **Products** lookup tool, and owns **Create shipment request**. Work IQ access and other connections might need target-tenant sign-in; don't assume they are usable merely because the tools appear.

1. Open each imported workflow and check its connections, Dataverse environment and table selections, and approval or email recipients. In particular, check that **Create shipment request** uses the **Shipment Email Recipient** variable and that its value is an approved test mailbox in this environment. If the import didn't prompt for a value, set one in the target solution and confirm it is effective before enabling or invoking the flow. Reconnect, save, and publish changes as needed.

1. Confirm order **9876**, customer `priya@contoso.com`, and SKU **BLD-100** are present. Verify routing to Fulfillment with a read-only Preview question before running the baseline evaluation. If a necessary component or connection cannot be restored, stop and ask your instructor or complete the earlier labs in sequence.

You've prepared the multi-agent solution, sample data, and safe recipient for this lab. In the next exercise, you evaluate the agent.
