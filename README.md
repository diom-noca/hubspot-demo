# Show a sample HubSpot contact list

The [HubSpot Integration](https://noca.ai/integrations/hubspot/) connects Noca to HubSpot records and workflows. This demo is a public page with a fictional contact list. The same connection can be used from Claude or ChatGPT through the [HubSpot MCP Server](https://noca.ai/mcp/hubspot/).

## What the demo does

The list has three fictional contacts: Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC. Each has a lifecycle stage. Changing a lifecycle stage downloads an updated record. It does not sign in to a live HubSpot account.

There is no public Noca URL yet. Add it to `demo_url` when the published view link loads without a sign-in.

## Flow

```mermaid
flowchart LR
  list[Sample contact list] --> change[Change a lifecycle stage]
  change --> file[Download updated record]
```

## Quick start

1. Read the prompt below.
2. Paste it into Noca and publish the page.
3. Change one lifecycle stage and download the record.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=hubspot-demo).

## The exact prompt

```text
Create a public page that shows a sample HubSpot contact list. Prefill three fictional contacts: Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC, each with a lifecycle stage. Changing a lifecycle stage downloads an updated record. Do not connect a live HubSpot account. No login.
```

## How it works

The prompt asks for the contact list, not a live connection. Noca builds the page from the fictional records. This repository stores the prompt and the product links. It does not call the HubSpot API. A real HubSpot connection can replace the sample contacts after the page works. When you publish the view URL, that link becomes the live demo.

## FAQ

### Where is the live demo?

A public view URL is added here after the contact page is published in Noca. Until then, the prompt in demo/prompt.md is the demo.

### Does this demo connect to a live HubSpot account?

No. It uses three fictional contacts so the demo does not need a paid HubSpot sandbox. Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC are not real customers.

### What should happen when a lifecycle stage changes?

The page should download an updated contact record. A dialog with only Done is not enough for this demo.

### Can I run HubSpot actions from Claude or ChatGPT?

Yes, through the Noca MCP Server HubSpot tools, once a real connection exists. Do not paste a workspace URL or a HubSpot token into this repo.

### Why is there no HubSpot API script?

A local script would not show the Noca HubSpot integration. The published page is the demo. A live account can replace the sample contacts later.

### How is this different from the Salesforce demo?

The Salesforce demo shows opportunities and stages. This demo shows HubSpot contacts and lifecycle stages, using fictional data.

## Related Noca products

- [HubSpot Integration](https://noca.ai/integrations/hubspot/)
- [HubSpot MCP Server](https://noca.ai/mcp/hubspot/)
- [Integration Platform](https://noca.ai/integration-automation/)
- [Noca Flows (Prompt to Flow)](https://noca.ai/prompt-to-flow/)
- Solution: [Customer onboarding automation](https://noca.ai/solutions/customer-onboarding/)
- Customer story: [All customer stories](https://noca.ai/customers/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
