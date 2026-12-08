# SOC automation projects: Ghaith Basly

Two tools built for a Security Operations Center (SOC) team. The code is private (company context); this page describes them.

## AutoSOC User

Assistant for SOC operators who handle monitoring alerts 24/7.

- Reads alert emails in Outlook (Datadog, Nagios, CrowdStrike Falcon, Microsoft Defender)
- Sets the priority (P1/P2) and takes the Datadog / Nagios screenshots automatically; checks URLs and pings hosts
- Creates and updates the Jira tickets and adds the evidence as comments
- Prepares or sends the notification email to the right team, with a semi-automatic mode (operator approval) and an automatic one
- Teams notifications and approval from the phone (Power Automate)
- Web dashboard

**Stack:** Python, FastAPI, SQLite, Playwright, Outlook COM, Jira REST API, Power Automate

## AutoRapport

Daily, weekly and yearly incident reports built from Jira (outages per client, durations), prepared as Outlook drafts for review.

**Stack:** Python, Jira REST API, Outlook COM

*Private repositories: code available on request.*
