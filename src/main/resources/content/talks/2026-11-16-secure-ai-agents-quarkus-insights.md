---
tour: secure-ai-agents
title: "Secure AI agents with Quarkus LangChain4j"
date: 2026-11-16
layout: talk
conference: Quarkus Insights 2026
conferenceUrl: https://quarkus.io/insights/
location: Online
type: podcast
slides: https://docs.google.com/presentation/d/1IFvHxBb4oH3HGsM0jYuw4YUvIzVcFFmQC_NN6BA-wMA/edit?usp=sharing
demo: https://github.com/wjglerum/quarkus-insights-secure-agents
link: /talks/2026-11-16-secure-ai-agents-quarkus-insights/
---

An AI agent that reads tool results can be steered by them: one attendee comment with hidden instructions is enough to make it cancel a talk. In this Quarkus Insights episode we take a conference companion built with Quarkus LangChain4j, MCP and Keycloak, attack it live, and switch on guardrails one by one: input and output guardrails, a hardened system prompt, and guards around every MCP tool call and tool result.

The guardrails are only one layer. Token exchange, step-up authentication and an audit log on the server side make sure the agent can never do more than the user it acts for.
