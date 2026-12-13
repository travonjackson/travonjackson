# Travon Jackson

Technical Architect at Salesforce, based in Dallas, Texas.

I help teams design AI agents that work safely with their Salesforce data. Most of my time goes to Agentforce, Salesforce hosted MCP servers, Headless 360, and connecting agents built in open source frameworks like CrewAI back to Salesforce, with each person signing in as themselves.

## What I'm working on

* **Agents from anywhere, grounded in Salesforce.** Connecting CrewAI, LangGraph, and other frameworks to Salesforce through the Model Context Protocol.
* **Patterns security teams can say yes to.** Per user sign in, read only by default, and tests that prove the agent can't write.
* **Headless Salesforce.** Agents and apps that use the platform's data, permissions, and automation without the browser.

## Projects

| Project | What it does |
| --- | --- |
| [salesforce-mcp-agent](https://github.com/travonjackson/salesforce-mcp-agent) | Connect CrewAI or any agent framework to Salesforce hosted MCP servers, with permission sets, a setup script, a production checklist, and every gotcha I hit along the way |
| [crewai-salesforce-mcp](https://github.com/travonjackson/crewai-salesforce-mcp) | A read only CrewAI AMP agent that answers questions from live Salesforce data |

## Resources I use and recommend

**Salesforce agent skills**

[forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) is Salesforce's open library of agent skills and plugins. It works with Agentforce Vibes, Claude Code, Codex, Cursor, and any tool that supports skills: `npx skills add forcedotcom/sf-skills`.

* Plugins
  * [Salesforce Development](https://github.com/forcedotcom/sf-skills/tree/main/plugins/builder/salesforce-development): build, test, and deploy on the platform from your coding agent ([docs](https://developer.salesforce.com/docs/platform/salesforce-skills-plugins/guide/salesforce-development-overview.html))
  * [Agent Development Life Cycle](https://github.com/forcedotcom/sf-skills/tree/main/plugins/builder/agentforce-adlc): build, deploy, test, and optimize Agentforce agents
* Skills I reach for most
  * [agentforce-generate](https://github.com/forcedotcom/sf-skills/tree/main/skills/agentforce-generate), [agentforce-test](https://github.com/forcedotcom/sf-skills/tree/main/skills/agentforce-test), and [agentforce-observe](https://github.com/forcedotcom/sf-skills/tree/main/skills/agentforce-observe): author, test, and monitor Agentforce agents
  * [experience-app-mcp-generate](https://github.com/forcedotcom/sf-skills/tree/main/skills/experience-app-mcp-generate) and [platform-mcp-tool-widget-coordinate](https://github.com/forcedotcom/sf-skills/tree/main/skills/platform-mcp-tool-widget-coordinate): build custom hosted MCP servers and rich widgets for their tool results
  * [integration-connectivity-connected-app-configure](https://github.com/forcedotcom/sf-skills/tree/main/skills/integration-connectivity-connected-app-configure): OAuth, Connected Apps, and External Client Apps
  * [platform-permission-set-generate](https://github.com/forcedotcom/sf-skills/tree/main/skills/platform-permission-set-generate): permission sets with object and field level security
  * [platform-tracing-agentforce-configure](https://github.com/forcedotcom/sf-skills/tree/main/skills/platform-tracing-agentforce-configure): send Agentforce trace spans to Data Cloud
* Packages on npm
  * [@salesforce/afv-skills](https://www.npmjs.com/package/@salesforce/afv-skills): the skills library as a package
  * [@salesforce/ui-bundle-template-app-react-sample-b2e](https://www.npmjs.com/package/@salesforce/ui-bundle-template-app-react-sample-b2e) and [@salesforce/ui-bundle-template-app-react-sample-b2x](https://www.npmjs.com/package/@salesforce/ui-bundle-template-app-react-sample-b2x): sample React apps on Salesforce, for employees and for external users

**Building agents on Salesforce**

* [Agent Script Recipes](https://github.com/trailheadapps/agent-script-recipes): short, readable Agentforce Agent Script examples
* [Agentforce Developer Guide](https://developer.salesforce.com/docs/einstein/genai/guide/get-started-agents.html)

**MCP and headless**

* [Salesforce Hosted MCP Servers](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/hosted-mcp-servers-overview.html): turn on an MCP server in Setup and connect any MCP client
* [Headless 360 MCP Server](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/headless-360-mcp.html): the discover, describe, dispatch pattern
* [Trailhead: Salesforce MCP Server, Connect AI Agents to Salesforce](https://trailhead.salesforce.com/content/learn/modules/salesforce-mcp-server)
* [How Agents Will Work with Salesforce, and What It Will Cost](https://www.salesforce.com/news/stories/agents-pricing-packaging-update/)

**Open source agents**

* [CrewAI](https://github.com/crewAIInc/crewAI)
* [Model Context Protocol](https://github.com/modelcontextprotocol/modelcontextprotocol)

## Connect

Find me on [LinkedIn](https://www.linkedin.com/in/travjack/).

<sub>Projects and opinions here are my own and aren't official Salesforce products or positions.</sub>
