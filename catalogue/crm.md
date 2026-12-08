# The AI CRM and Social Index

CRM, email, social publishing and community care platforms and their AI/LLM workflows. The assessment belongs to the named route, not the whole product.

Catalogue updated: 2026-12-08. Editorial lead: [Léon Houlier](https://github.com/leonhoulier).

All entries: **Documentation reviewed**. No account connection or executed workflow is claimed. [Methodology](../METHODOLOGY.md#cms-companion).

| Platform | Route | Grade | Readiness | Read | Create | Edit | Delete | Publish or send |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HubSpot | Remote HubSpot MCP server | A- | Production | Yes | Yes | Yes | No | N/A |
| Salesforce | Salesforce Hosted MCP Servers | B | Test | Yes | Depends | Depends | Depends | N/A |
| Zoho CRM | Zoho CRM pre-built MCP servers | B+ | Test | Yes | Yes | Yes | Yes | N/A |
| Attio | Attio MCP | A- | Production | Yes | Yes | Yes | Partial | N/A |
| Klaviyo | Klaviyo MCP server (remote) | A | Production | Yes | Yes | Yes | Yes | Yes |
| Mailchimp | Mailchimp MCP server | B+ | Production | Yes | Yes | Yes | Unverified | Partial |
| Braze | Braze MCP server (remote) | B | Production | Yes | Yes | Partial | Partial | No |
| Customer.io | Customer.io MCP server | B+ | Test | Yes | Yes | Yes | Partial | Depends |
| Buffer | Buffer MCP server | A- | Production | Yes | Yes | Yes | Yes | Yes |
| Hootsuite Perch | Hootsuite Perch MCP server | B | Test | Yes | Yes | Unverified | Unverified | Unverified |
| Zoho Social | Zoho Social MCP | B+ | Test | Yes | Yes | Yes | Unverified | Yes |
| Facebook Pages and Instagram | Pages API and Instagram content publishing (custom integration) | D | Research | Unverified | Unverified | Unverified | Unverified | Unverified |
| Intercom | Intercom MCP server | B | Production | Yes | Partial | Partial | No | Partial |
| Hootsuite Nest | Hootsuite Nest MCP server | B | Test | Yes | Partial | Yes | Unverified | Partial |
| Zendesk | Zendesk Support API (custom integration) | D | Research | Unverified | Unverified | Unverified | Unverified | Unverified |

## HubSpot

Read, create and update CRM records such as contacts, companies, deals and tickets through the remote HubSpot MCP server.

Reviewed: 2026-12-08. Documentation reviewed.

**Read:** Contacts, companies, deals, tickets, line items, products and their associations.

**Write:** Contacts, companies, deals, tickets, leads, line items and products, within user permissions. Not applicable to CRM records.

**Connection type:** native-app

**Connection status:** official · generally-available. Official remote server, generally available; it also powers HubSpot's AI connectors.

- **read:** Contacts, companies, deals, tickets, line items, products and their associations.
- **create:** Contacts, companies, deals, tickets, leads, line items and products, within user permissions.
- **modify:** The same CRM records; pipeline stage validation and conditional field logic still apply.
- **delete:** No record deletion is documented on this route.
- **publish:** Not applicable to CRM records.

**Day to day**

- Find and update contacts, companies and deals.
- Log lead status and pipeline changes after a call.
- Create tickets and associate them with the right company.

**Route:** Remote HubSpot MCP server. **Setup:** Easy. Connect the HubSpot connector in the AI client and approve access with OAuth. [Remote HubSpot MCP server](https://developers.hubspot.com/docs/build-with-ai/remote-mcp-server).

**Coverage:** Most steps. Record hygiene, enrichment and pipeline updates can run end to end; marketing email and workflows stay in HubSpot.

**Boundary:** With sensitive data turned on, calls, emails, meetings, notes and tasks are blocked through MCP. Marketing email and social tools are not documented on this route.

**Strengths**

- Generally available to all HubSpot accounts.
- Creates and updates core CRM records with the user's own permissions.
- Respects pipeline validation and conditional field rules.

**Limits**

- No record deletion, marketing email or social tools on this route.
- Activity objects are blocked when sensitive data is turned on.

**Official sources**

- [Remote MCP server](https://developers.hubspot.com/docs/build-with-ai/remote-mcp-server)
- [Integrate with the remote MCP server](https://developers.hubspot.com/docs/apps/developer-platform/build-apps/integrate-with-the-remote-hubspot-mcp-server)
- [General availability changelog](https://developers.hubspot.com/changelog/remote-hubspot-mcp-server-is-now-generally-available)

## Salesforce

Salesforce Hosted MCP Servers expose org data, flows, Apex actions and queries to MCP clients through a Salesforce-managed endpoint.

Reviewed: 2026-12-08. Documentation reviewed.

**Read:** Org data and queries the authenticated user can see.

**Write:** Depends on the server enabled and the user's object permissions. Not applicable to CRM records.

**Connection type:** hosted-mcp

**Connection status:** official · generally-available. Hosted MCP Servers announced as generally available on 29 April 2026; some individual servers remain beta or preview.

- **read:** Org data and queries the authenticated user can see.
- **create:** Depends on the server enabled and the user's object permissions.
- **modify:** Depends on the server enabled, flows and Apex actions exposed.
- **delete:** Depends on the server enabled and the user's permissions.
- **publish:** Not applicable to CRM records.

**Day to day**

- Query accounts, opportunities and cases in natural language.
- Run an exposed flow or Apex action after a sales call.
- Prepare pipeline summaries from org data.

**Route:** Salesforce Hosted MCP Servers. **Setup:** Hard. Create an external client app with the MCP OAuth scope, then connect the client to the hosted endpoint. [Salesforce Hosted MCP Servers](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/index.html).

**Coverage:** Depends. Coverage depends on which hosted servers, flows and actions the org exposes.

**Boundary:** Requires an external client app with the MCP scope. Individual servers carry their own GA, beta or preview status.

**Strengths**

- Salesforce-managed endpoint; no self-hosted server.
- Transactions run as the authenticated user.
- Can expose flows and Apex actions, not only records.

**Limits**

- Enterprise Edition and Flex Credits billing apply.
- Setup needs an external client app and admin work.
- Server status varies between GA, beta and preview.

**Official sources**

- [Hosted MCP Servers guide](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/index.html)
- [General availability announcement](https://developer.salesforce.com/blogs/2026/04/salesforce-hosted-mcp-servers-are-now-generally-available)
- [Connect Claude with hosted MCP servers](https://developer.salesforce.com/blogs/2026/05/connect-claude-with-salesforce-hosted-mcp-servers)

## Zoho CRM

Four pre-built Zoho CRM MCP servers cover read-only insights, record operations, module customisation and workflow automation.

Reviewed: 2026-12-08. Documentation reviewed.

**Read:** Records, modules and field schemas, including COQL queries.

**Write:** Records in standard and custom modules through Data Operations. Not applicable to CRM records.

**Connection type:** hosted-mcp

**Connection status:** official · generally-available. Official pre-built servers documented without a beta label.

- **read:** Records, modules and field schemas, including COQL queries.
- **create:** Records in standard and custom modules through Data Operations.
- **modify:** Records, plus modules, fields, layouts and workflow rules on the customisation servers.
- **delete:** Records through Data Operations.
- **publish:** Not applicable to CRM records.

**Day to day**

- Search and update leads, contacts and deals.
- Bulk-correct field values across a module.
- Draft a workflow rule for review.

**Route:** Zoho CRM pre-built MCP servers. **Setup:** Moderate. Enable the pre-built server in Zoho CRM, connect the client and complete OAuth on first use. [Zoho CRM pre-built MCP servers](https://www.zoho.com/crm/developer/docs/mcp/overview.html).

**Coverage:** Most steps. Record operations and configuration are covered; reporting dashboards stay in Zoho CRM.

**Boundary:** The Data Operations server can create, update and delete records; choose the read-only Data Insights server when writes are not needed.

**Strengths**

- Full create, read, update and delete on records.
- Separate read-only server for safer analysis.
- Actions scoped to the user's CRM permissions.

**Limits**

- Consumes API credits.
- No status label on the reviewed page.
- Switching organisations needs a reconnection.

**Official sources**

- [Zoho CRM MCP servers overview](https://www.zoho.com/crm/developer/docs/mcp/overview.html)
- [Claude setup](https://www.zoho.com/crm/developer/docs/mcp/setup/claude.html)

## Attio

Search, read, create and update people, companies, deals, notes, tasks and lists through Attio's hosted MCP server.

Reviewed: 2026-12-08. Documentation reviewed.

**Read:** Records, lists, views, notes, tasks, meetings, calls and emails.

**Write:** Records, notes, tasks, comments, lists and views. Not applicable to CRM records.

**Connection type:** hosted-mcp

**Connection status:** official · generally-available. Official hosted server documented without a beta label.

- **read:** Records, lists, views, notes, tasks, meetings, calls and emails.
- **create:** Records, notes, tasks, comments, lists and views.
- **modify:** Records, list entries, notes, tasks and views; records can be merged.
- **delete:** Tasks, comments and views; no record deletion tool is listed.
- **publish:** Not applicable to CRM records.

**Day to day**

- Log call notes and next steps against a deal.
- Create follow-up tasks for the account owner.
- Clean duplicate companies with a merge.

**Route:** Attio MCP. **Setup:** Easy. Add the hosted endpoint as a remote server and sign in with Attio. [Attio MCP](https://docs.attio.com/mcp/overview).

**Coverage:** Most steps. Daily pipeline, notes and task work is covered; billing and workspace administration stay in Attio.

**Boundary:** Write tools ask for confirmation in most clients; merges and list changes affect shared workspace data.

**Strengths**

- Broad read and write tools across records, notes, tasks and lists.
- OAuth sign-in with no API key.
- Reads meetings, calls and emails for context.

**Limits**

- No record deletion tool.
- SQL access depends on the billing plan.

**Official sources**

- [Attio MCP overview](https://docs.attio.com/mcp/overview)

## Klaviyo

Create and edit campaigns, templates, segments and profiles, schedule sends and read performance through Klaviyo's remote MCP server.

Reviewed: 2026-12-08. Documentation reviewed.

**Read:** Campaigns, flows, templates, profiles, segments, lists and reporting.

**Write:** Campaigns, messages, templates, segments, lists, profiles and flows. Send or schedule a campaign; scheduling requires confirmation.

**Connection type:** hosted-mcp

**Connection status:** official · generally-available. Official remote server; individual tools marked beta are opt-in.

- **read:** Campaigns, flows, templates, profiles, segments, lists and reporting.
- **create:** Campaigns, messages, templates, segments, lists, profiles and flows.
- **modify:** Campaign content and schedule, templates, segments, profiles and flow status.
- **delete:** Campaigns, templates, flows, segments and lists.
- **publish:** Send or schedule a campaign; scheduling requires confirmation.

**Day to day**

- Build a campaign from a brief and attach a template.
- Create a segment for a lifecycle send.
- Review last month's flow and campaign results.

**Route:** Klaviyo MCP server (remote). **Setup:** Easy. Add the remote endpoint and approve OAuth; optional parameters limit tools to read-only or core. [Klaviyo MCP server (remote)](https://developers.klaviyo.com/en/docs/klaviyo_mcp_server).

**Coverage:** End to end. Brief to scheduled campaign can stay in one conversation, with human approval of the send.

**Boundary:** A send tool exists; scheduling asks for confirmation. Use read-only mode for analysis-only connections.

**Strengths**

- Deep write coverage across campaigns, templates, segments and profiles.
- Can schedule and send campaigns.
- Read-only and core-tools modes reduce risk.

**Limits**

- Restricted to Owner, Admin and Manager roles.
- Some flow tools need the beta flag.

**Official sources**

- [Klaviyo MCP server](https://developers.klaviyo.com/en/docs/klaviyo_mcp_server)
- [Available tools](https://developers.klaviyo.com/en/docs/klaviyo_mcp_server_available_tools)
- [Connect to the MCP server](https://developers.klaviyo.com/en/docs/connect_to_the_klaviyo_mcp_server)

## Mailchimp

Draft and edit campaigns, build segments, send tests and schedule campaigns through Mailchimp's hosted MCP server.

Reviewed: 2026-12-08. Documentation reviewed.

**Read:** Campaigns, audiences, members, tags, templates and reports.

**Write:** Campaign drafts and audience segments. Test sends and scheduled sends with lead time; no immediate send in the core catalogue.

**Connection type:** native-app

**Connection status:** official · generally-available. Official hosted server documented without a beta label.

- **read:** Campaigns, audiences, members, tags, templates and reports.
- **create:** Campaign drafts and audience segments.
- **modify:** Draft settings and content from HTML or a template; segments.
- **delete:** Not documented in the core catalogue.
- **publish:** Test sends and scheduled sends with lead time; no immediate send in the core catalogue.

**Day to day**

- Draft a newsletter from approved copy.
- Create a segment for a re-engagement send.
- Send a test and schedule the campaign.

**Route:** Mailchimp MCP server. **Setup:** Easy. Install the Intuit Mailchimp connector or add the hosted endpoint, then grant Read, Write or Send. [Mailchimp MCP server](https://mailchimp.com/developer/mcp).

**Coverage:** Most steps. Draft, test and schedule can be prepared; final checks stay with the user.

**Boundary:** Writes run only after the user confirms a preview. The core catalogue documents scheduling, not immediate sends.

**Strengths**

- Separate Read, Write and Send permissions.
- Preview and confirm before every write.
- Drafts, tests and schedules campaigns.

**Limits**

- No immediate send in the core catalogue.
- Templates are read-only in the core catalogue.

**Official sources**

- [Mailchimp MCP](https://mailchimp.com/developer/mcp)
- [Connect guide](https://mailchimp.com/developer/mcp/guides/connect/)
- [Core tool catalogue](https://mailchimp.com/developer/mcp/available-tools/core-catalog/)

## Braze

Create campaign drafts, segments, templates and content blocks and read Canvas performance through the remote Braze MCP server.

Reviewed: 2026-12-08. Documentation reviewed.

**Read:** Campaigns, Canvases, segments, templates, content blocks and analytics; no user-level personal data.

**Write:** Campaign drafts, segments, email templates, content blocks and media assets. No launch or send; drafts are launched in the dashboard.

**Connection type:** hosted-mcp

**Connection status:** official · generally-available. Official remote server; the earlier local server is deprecated.

- **read:** Campaigns, Canvases, segments, templates, content blocks and analytics; no user-level personal data.
- **create:** Campaign drafts, segments, email templates, content blocks and media assets.
- **modify:** Campaign drafts, segments, templates and content blocks; Canvases are read-only.
- **delete:** Archive campaigns and segments; delete campaign messages and variations.
- **publish:** No launch or send; drafts are launched in the dashboard.

**Day to day**

- Draft a campaign and its segment for review.
- Update an email template or content block.
- Summarise Canvas performance.

**Route:** Braze MCP server (remote). **Setup:** Moderate. An admin approves the MCP client; users sign in with OAuth and the MCP permission. [Braze MCP server (remote)](https://www.braze.com/docs/user_guide/brazeai/mcp_server/).

**Coverage:** Some steps. Drafting and segmentation are covered; launch and Canvas journeys stay in Braze.

**Boundary:** Campaigns are launched from the Braze dashboard, not through MCP. Canvas tools are read-only.

**Strengths**

- Drafts campaigns, segments and templates.
- Admin approval and dashboard permissions bound access.
- Personal data is excluded by design.

**Limits**

- Cannot launch or send.
- Canvas journeys are read-only.
- Not available on free trials.

**Official sources**

- [The Braze MCP server](https://www.braze.com/docs/user_guide/brazeai/mcp_server/)
- [Available API functions](https://www.braze.com/docs/user_guide/brazeai/mcp_server/available_api_functions/)

## Customer.io

Read workspace data and manage automations, segments, one-time sends and templates through Customer.io's MCP server, with live changes behind a separate permission.

Reviewed: 2026-12-08. Documentation reviewed.

**Read:** Workspace data through the API; personal data needs a separate toggle.

**Write:** Draft automations, segments, one-time sends, templates and people. Sends and automation publishing need the live-edit permission.

**Connection type:** hosted-mcp

**Connection status:** official · beta. Official server introduced as a beta feature; documentation updated 4 December 2026.

- **read:** Workspace data through the API; personal data needs a separate toggle.
- **create:** Draft automations, segments, one-time sends, templates and people.
- **modify:** Drafts by default; live items need the live-edit permission.
- **delete:** Drafts; live items are protected by default.
- **publish:** Sends and automation publishing need the live-edit permission.

**Day to day**

- Draft a one-time send and its segment.
- Review an automation before launch.
- Update people attributes in bulk.

**Route:** Customer.io MCP server. **Setup:** Moderate. An admin enables MCP; each user signs in and picks workspaces. [Customer.io MCP server](https://docs.customer.io/ai/mcp/get-started/).

**Coverage:** Depends. Draft work is covered by default; live sends depend on admin settings.

**Boundary:** Turning on live edits lets every MCP connection in the account change live data.

**Strengths**

- Drafts by default, with live changes behind explicit permission.
- Generic API tools reach the full surface.
- Region-aware endpoints for US and EU.

**Limits**

- Introduced as a beta feature.
- Generic API tools need careful prompting.
- Live-edit permission applies account-wide.

**Official sources**

- [Get started with the MCP server](https://docs.customer.io/ai/mcp/get-started/)
- [Claude setup](https://docs.customer.io/ai/mcp/claude/)

## Buffer

Create, schedule, publish, edit and delete posts, manage ideas and templates and read post metrics through Buffer's hosted MCP server.

Reviewed: 2026-12-08. Documentation reviewed.

**Read:** Channels, posts, ideas, templates and aggregated post metrics.

**Write:** Posts, ideas and post templates. Add to queue, share now or schedule a custom time, per channel.

**Connection type:** hosted-mcp

**Connection status:** official · generally-available. Official hosted server documented without a beta label.

- **read:** Channels, posts, ideas, templates and aggregated post metrics.
- **create:** Posts, ideas and post templates.
- **modify:** Posts and post templates.
- **delete:** Posts and post templates; post deletion is permanent.
- **publish:** Add to queue, share now or schedule a custom time, per channel.

**Day to day**

- Turn an approved brief into a week of scheduled posts.
- Reschedule or edit queued posts.
- Report on last month's post metrics.

**Route:** Buffer MCP server. **Setup:** Easy. Add the hosted endpoint and sign in with OAuth. [Buffer MCP server](https://developers.buffer.com/guides/integrations/mcp.html).

**Coverage:** End to end. Plan, schedule, publish and review results for connected channels.

**Boundary:** Posts can publish immediately; most clients ask for approval before write tools run. Metrics refresh once a day.

**Strengths**

- Full post lifecycle including publish and delete.
- Simple OAuth setup.
- Post metrics in the same route.

**Limits**

- One channel per post call.
- Metrics refresh daily; free plan history is limited.

**Official sources**

- [Buffer MCP server](https://developers.buffer.com/guides/integrations/mcp.html)
- [Buffer MCP](https://buffer.com/mcp)

## Hootsuite Perch

Hootsuite's Perch MCP server drafts and schedules posts, uses the content library and reviews post performance.

Reviewed: 2026-12-08. Documentation reviewed.

**Read:** Posts, content library and performance such as impressions and top posts.

**Write:** Drafts, including drafts with a scheduled time. Hootsuite keeps publishing control with the organisation; not confirmed as a direct tool.

**Connection type:** hosted-mcp

**Connection status:** official · generally-available. Official hosted servers listed on Hootsuite's integrations page without a beta label.

- **read:** Posts, content library and performance such as impressions and top posts.
- **create:** Drafts, including drafts with a scheduled time.
- **modify:** Not documented as a tool list on the reviewed page.
- **delete:** Not documented on the reviewed page.
- **publish:** Hootsuite keeps publishing control with the organisation; not confirmed as a direct tool.

**Day to day**

- Draft posts from a content brief.
- Schedule drafts for review.
- Find top posts by impressions.

**Route:** Hootsuite Perch MCP server. **Setup:** Easy. Connect the Perch endpoint in the AI client and sign in with Hootsuite. [Hootsuite Perch MCP server](https://www.hootsuite.com/integrations/mcp).

**Coverage:** Some steps. Drafting and planning are covered; approval and publishing stay in Hootsuite.

**Boundary:** Hootsuite describes a human-in-the-loop publishing model; a direct publish tool is not listed on the reviewed page.

**Strengths**

- Official hosted endpoints across planning, care and listening.
- Drafts with scheduled times.

**Limits**

- No public tool list on the reviewed page.
- Direct publishing not confirmed.

**Official sources**

- [Hootsuite MCP integrations](https://www.hootsuite.com/integrations/mcp)
- [MCP server terms](https://www.hootsuite.com/legal/mcp-server-terms)

## Zoho Social

Zoho Social MCP offers 31 tools to draft, validate, schedule and publish posts and manage media across connected networks.

Reviewed: 2026-12-08. Documentation reviewed.

**Read:** Schedule queue, drafts and media library.

**Write:** Drafts and media uploads. Publish now or schedule across connected networks, with per-network validation.

**Connection type:** hosted-mcp

**Connection status:** official · generally-available. Official Zoho MCP service; no beta label on the reviewed page.

- **read:** Schedule queue, drafts and media library.
- **create:** Drafts and media uploads.
- **modify:** Scheduled timing and drafts.
- **delete:** Not described on the reviewed page.
- **publish:** Publish now or schedule across connected networks, with per-network validation.

**Day to day**

- Validate a post against each network's limits before scheduling.
- Schedule a launch sequence across networks.
- Upload campaign media to the library.

**Route:** Zoho Social MCP. **Setup:** Moderate. Create a server at mcp.zoho.com, choose Zoho Social tools, then connect the client. [Zoho Social MCP](https://www.zoho.com/social/mcp.html).

**Coverage:** Most steps. Draft to scheduled post is covered; reporting is not described on the reviewed page.

**Boundary:** Posts can publish immediately. Delete and insight tools are not described on the reviewed page.

**Strengths**

- Validation against network limits before publishing.
- Publish now or schedule.
- Tools can be selected per server.

**Limits**

- Full tool list hosted off the product page.
- Delete and insights not described.

**Official sources**

- [Zoho Social MCP](https://www.zoho.com/social/mcp.html)
- [Launch announcement](https://www.zoho.com/blog/social/meet-zoho-social-mcp.html)

## Facebook Pages and Instagram

Meta's official MCP servers cover ads, developer tools and WhatsApp Business; none was found for organic Page or Instagram posts.

Reviewed: 2026-12-08. Documentation reviewed.

**Read:** No official MCP route for organic content was found.

**Write:** No official MCP route for organic content was found. No official MCP route for organic content was found.

**Connection type:** none-verified

**Connection status:** unverified · unverified. No official organic publishing MCP found in the reviewed documentation.

- **read:** No official MCP route for organic content was found.
- **create:** No official MCP route for organic content was found.
- **modify:** No official MCP route for organic content was found.
- **delete:** No official MCP route for organic content was found.
- **publish:** No official MCP route for organic content was found.

**Day to day**

- Route organic posts through a scheduling tool with an official MCP.

**Route:** Pages API and Instagram content publishing (custom integration). **Setup:** Hard. Build against the Graph API with app review, or connect through a scheduling tool. [Pages API and Instagram content publishing (custom integration)](https://developers.facebook.com/documentation/mcp).

**Coverage:** Assist only. Use a scheduling tool such as Buffer for organic posting through AI.

**Boundary:** Organic publishing needs a custom API integration or a scheduling tool; no official organic MCP was found on 8 December 2026.

**Strengths**

- Official remote MCP servers exist for ads, developer tools and WhatsApp Business.

**Limits**

- No official MCP for organic Page or Instagram posts was found.

**Official sources**

- [Meta MCP documentation](https://developers.facebook.com/documentation/mcp)

## Intercom

Search conversations, contacts and companies, add internal notes and create or update Help Center articles through Intercom's remote MCP server.

Reviewed: 2026-12-08. Documentation reviewed.

**Read:** Conversations, tickets, contacts, companies and Help Center articles.

**Write:** Internal notes and Help Center articles. Articles can be set to published; customer replies are not supported.

**Connection type:** hosted-mcp

**Connection status:** official · generally-available. Official remote server documented without a beta label.

- **read:** Conversations, tickets, contacts, companies and Help Center articles.
- **create:** Internal notes and Help Center articles.
- **modify:** Help Center articles.
- **delete:** No delete tools are listed.
- **publish:** Articles can be set to published; customer replies are not supported.

**Day to day**

- Summarise open conversations on a topic.
- Add an internal note with suggested next steps.
- Update a Help Center article from a recurring question.

**Route:** Intercom MCP server. **Setup:** Easy. Add the regional endpoint and approve OAuth. [Intercom MCP server](https://developers.intercom.com/docs/guides/mcp).

**Coverage:** Some steps. Triage research and knowledge-base upkeep are covered; replies stay with the team.

**Boundary:** Cannot send customer-visible replies; internal notes only. Contacts and companies are read-only.

**Strengths**

- Searches conversations and tickets with OAuth.
- Writes and publishes Help Center articles.
- Internal notes keep a human in the loop.

**Limits**

- Cannot send customer replies.
- No Australian region support.

**Official sources**

- [Model Context Protocol guide](https://developers.intercom.com/docs/guides/mcp)
- [Intercom MCP server](https://www.intercom.com/integrations/connectors/intercom-mcp-server)

## Hootsuite Nest

Hootsuite's Nest MCP server triages the social inbox, assigns and resolves conversations, adds internal notes and replies with saved responses.

Reviewed: 2026-12-08. Documentation reviewed.

**Read:** Inbox conversations and post comments on supported networks.

**Write:** Internal notes. Replies with saved responses.

**Connection type:** hosted-mcp

**Connection status:** official · generally-available. Official hosted server listed on Hootsuite's integrations page without a beta label.

- **read:** Inbox conversations and post comments on supported networks.
- **create:** Internal notes.
- **modify:** Assignment, tags and resolution status.
- **delete:** Not described on the reviewed page.
- **publish:** Replies with saved responses.

**Day to day**

- Triage overnight inbox messages by topic.
- Assign complaints to the right owner.
- Reply to routine questions with saved responses.

**Route:** Hootsuite Nest MCP server. **Setup:** Easy. Connect the Nest endpoint in the AI client and sign in with Hootsuite. [Hootsuite Nest MCP server](https://www.hootsuite.com/integrations/mcp).

**Coverage:** Most steps. Triage, routing and templated replies are covered; sensitive cases stay with the team.

**Boundary:** Replies use saved responses; free-form reply tools are not described on the reviewed page.

**Strengths**

- Covers the social inbox, not only publishing.
- Assign, tag and resolve conversations.

**Limits**

- Replies limited to saved responses on the reviewed page.
- No public tool list.

**Official sources**

- [Hootsuite MCP integrations](https://www.hootsuite.com/integrations/mcp)
- [MCP server terms](https://www.hootsuite.com/legal/mcp-server-terms)

## Zendesk

No official Zendesk MCP server for Support tickets was found in the reviewed developer documentation; the Support API remains the route.

Reviewed: 2026-12-08. Documentation reviewed.

**Read:** No official MCP route verified.

**Write:** No official MCP route verified. No official MCP route verified.

**Connection type:** custom-api

**Connection status:** unverified · unverified. No official MCP server found in the reviewed developer documentation.

- **read:** No official MCP route verified.
- **create:** No official MCP route verified.
- **modify:** No official MCP route verified.
- **delete:** No official MCP route verified.
- **publish:** No official MCP route verified.

**Day to day**

- Export ticket summaries through a custom integration for review.

**Route:** Zendesk Support API (custom integration). **Setup:** Hard. Build a custom integration against the Support API with OAuth. [Zendesk Support API (custom integration)](https://developer.zendesk.com/api-reference/ticketing/tickets/tickets/).

**Coverage:** Assist only. Ticket work through AI needs a custom integration today.

**Boundary:** Third-party MCP servers exist but are not Zendesk's own. Review their data handling before connecting.

**Strengths**

- Well documented Support API for a custom route.

**Limits**

- No official MCP server verified for Support tickets.

**Official sources**

- [Tickets API reference](https://developer.zendesk.com/api-reference/ticketing/tickets/tickets/)
- [Zendesk developer documentation](https://developer.zendesk.com/)
