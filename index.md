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

These labs are designed for learners with hands-on experience building agents in Copilot Studio, an intermediate understanding of generative AI, proficiency with REST APIs, and familiarity with Microsoft cloud services. 

Familiarity with Power Platform environments, solutions, Dataverse, and Power Automate flows will also help you complete the exercises successfully.

- **Copilot Studio:** Learn about the capabilities of Microsoft Copilot Studio and how agents and workflows work. For more information, see [Copilot Studio overview](https://learn.microsoft.com/en-gb/microsoft-copilot-studio/fundamentals-what-is-copilot-studio).
- **Workflows:** Learn how workflows automate business processes using triggers, actions, and connections. For more information, see [Workflows overview](https://learn.microsoft.com/en-us/microsoft-copilot-studio/workflows-experience/flows-overview).

Before starting a lab, complete the appropriate setup exercise or confirm that you have its required starting state, access, permissions, and environment configuration. If you need assistance, contact your instructor.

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
