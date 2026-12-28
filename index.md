---
title: Exercise Instructions
permalink: index.html
layout: home
---

<!--
Change the title above AND IN THE _config.yml FILE (so that the page header in the GitHub Pages site automatically shows the site name).

When you're ready for the labs to be live - make the repo public and enable GitHub Pages publishing from the main branch (in the repo Settings | Pages).
-->

These AB-620 labs build the **Customer Support Rep Assistant** in Microsoft Copilot Studio. Complete them in order in the same environment, or start at a later lab by importing its starter solution and checking the sample data.

## Before you begin

These labs assume basic familiarity with navigating Power Platform environments and solutions, creating and testing an agent in Copilot Studio, and building a Power Automate flow. You don't need to be an expert, but if either tool is new to you, review the following introductions before starting:

- **Copilot Studio:** An agent uses instructions and knowledge to respond and can use tools to take actions. See [Create agents with Microsoft Copilot Studio](https://learn.microsoft.com/en-us/training/paths/power-virtual-agents-workshop/).
- **Power Automate:** A flow starts with a trigger and runs actions; connectors and their signed-in connections let those actions access services such as Dataverse and Outlook. See [Get started with Power Automate](https://learn.microsoft.com/en-us/training/modules/get-started-flows/).

The setup exercises list the access and environment requirements for each starting point. If you're unsure about access or permissions, check with your instructor.

## Choose your starting lab

| Lab | Start here |
| --- | --- |
| 1 — Design and configure an agent | [Create a Power Platform environment]({{ site.github.url }}/Instructions/Labs/lab-1-design-and-configure-agent/exercise-1-create-environment.html) |
| 2 — Add workflows | [Set up the agent and Dataverse tables]({{ site.github.url }}/Instructions/Labs/lab-2-add-workflows-to-agent/exercise-0-setup.html) |
| 3 — Integrate knowledge and tools | [Set up the starting agent and workflows]({{ site.github.url }}/Instructions/Labs/lab-3-integrate-knowledge-and-tools/exercise-0-setup.html) |
| 4 — Configure a multi-agent solution | [Set up the starting orchestrator]({{ site.github.url }}/Instructions/Labs/lab-4-configure-multi-agent-solution/exercise-0-setup.html) |
| 5 — Evaluate, publish, and monitor | [Set up the starting multi-agent solution]({{ site.github.url }}/Instructions/Labs/lab-5-evaluate-publish-and-manage/exercise-0-setup.html) |

If you completed the preceding lab, keep your work and use its setup exercise to check the starting state; don't import a starter over an existing agent. If you're starting here, use a separate environment with Dataverse. Each starter includes the previous lab's components, **not** the sample rows or your connections. Import any missing rows separately and review connections and email recipients before testing. The full exercise list follows.

<!-- You can edit the paragraph above to provide a more specific description and links to content on Learn.

Include the following note if an Azure subscription is required (or add something similar for any other requirements, such as a Microsoft 365 account).

> **Note**: To complete these exercises, you will need a [Microsoft Azure subscription](https://azure.microsoft.com/free) in which you have sufficient permissions to create and configure the required resources.

If a more complex setup is required, create a separate markdown file with setup instructions at \Instructions\Labs\00-setup.md - being sure to include "lab.title"" metadata at the top so it shows up the list below
-->

<hr>

{% assign labs = site.pages | where_exp:"page", "page.url contains '/Instructions/Labs'" | sort: "url" %}
{% for activity in labs  %}
{% if activity.lab.title %}
### [{{ activity.lab.title }}]({{ site.github.url }}{{ activity.url }})


{% if activity.lab.level %}**Level**: {{activity.lab.level}} \| {% endif %}{% if activity.lab.duration %}**Duration**: {{activity.lab.duration}}{% endif %}

{% if activity.lab.description %}
*{{activity.lab.description}}*
{% endif %}
<hr>
{% endif %}
{% endfor %}
