# Amazon Q

Amazon Q assistants for business users and developers, plus Amazon Quick. This page collects the Amazon Q material from the generative AI introduction.

> ⚠️ **Availability:** **Amazon Q Business is no longer open to new customers.** AWS describes Amazon Quick as its next evolution and points new users to it ([What is Amazon Q Business?](https://docs.aws.amazon.com/amazonq/latest/qbusiness-ug/what-is.html)). Guide 1.2 lists Amazon Quick, not Amazon Q, as in scope. The Q sections below remain useful background.

## Overview

- **Amazon Q Business:** generative AI assistant for enterprises that answers questions from company data with citations, respecting user permissions. Typical uses: HR, IT help desk, sales support.
- **Amazon Q Developer:** assistant for developers: code completion, error fixes, refactoring, documentation, AWS questions.
- **Amazon Q in QuickSight:** natural-language questions, visuals and summaries in BI dashboards.

### Amazon Q Business

- Connects to 40+ managed data source connectors (Amazon S3, RDS, Aurora, and external sources such as SharePoint, Slack, Google Drive) and supports custom connectors.
- 50+ plugins for third-party apps such as Jira, ServiceNow and Salesforce.
- **Personalised responses** based on the user's profile and permissions: users only get answers from content they can access.
- User management through **IAM Identity Center**, which can federate external identity providers via SAML or OpenID Connect.
- **CloudTrail** integration for audit trails.
- **Admin controls (guardrails):** global controls (for all users, e.g. file upload, personalisation) and topic-level controls (e.g. handle HR topics differently from IT).
- **Amazon Q Apps:** create generative AI apps from natural-language prompts without code.

### Amazon Q Developer

- Answers questions about AWS documentation and resources in your account.
- Code completion, error detection and fixes, refactoring, examples, architecture advice.
- Integrates with IDEs such as VS Code, Visual Studio and JetBrains, and with the AWS console and CLI.
- Data encrypted in transit and at rest; access controlled with IAM.
- Free tier with limits, and a Pro tier at 19 USD per user per month, confirmed on the [Amazon Q Developer pricing page](https://aws.amazon.com/q/developer/pricing/) (checked against AWS documentation).

### More Amazon Q details

- Q Business can answer questions with sources, summarise, generate content and automate routine tasks through plugins (for example creating a ticket).
- Plugins include prebuilt ones (Jira, ServiceNow, Zendesk, Salesforce) and custom plugins.
- Admin controls can block topics or words and choose whether answers use only company data or also the model's general knowledge.
- Q Developer combines AWS account/documentation assistance with a coding companion.

## Amazon Q Developer: code references

- **Amazon Q Developer:** generates code suggestions, explains and upgrades code, and offers **reference tracking**: it can flag suggestions similar to open-source code and show the source repository and licence ([Using code references](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/code-reference.html)). It is not a serverless runtime, a voice interface or a speech-to-text service.

## Amazon Quick and Amazon Q

See [Agentic AI and new AWS generative AI services · Amazon Quick and Amazon Q](agentic-ai-and-new-aws-genai-services.md#amazon-quick-and-amazon-q).
