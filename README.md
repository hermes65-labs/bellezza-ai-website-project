**English** | [Deutsch](README.de.md)

# Bellezza – AI-assisted WordPress development and deployment

**Project status:** AI-assisted website implementation and technical deployment in October–November 2026; current production operation confirmed by the client (as of 17 December 2026).

**Website:** [bellezzakosmetik-in.de](https://bellezzakosmetik-in.de/)

## Project overview

Bellezza is a practical project implementing a WordPress website with AI agents. The focus was on the structured development of content, imagery, design and functionality, as well as the traceable migration of a local development installation to an external target system. This portfolio documents the workflow, technologies used and project direction – not the development of a web application I programmed myself.

## My role and working with AI

I defined requirements and objectives, evaluated the results and provided the necessary approvals. A coordinating AI agent and specialist agents for software development, WordPress, design, marketing and IT independently carried out the operational work.

My personal contribution therefore consisted of defining tasks, evaluating design and functionality, prioritising adjustments and deciding on subsequent steps. Technical implementation and checks performed by the agents are transparently identified as such here. I claim neither to have personally written the code used nor to have carried out all technical work myself.

## Workflow and technical scope

The WordPress development instance ran on an **ODROID C4 on the local network**. Migration to the external **STRATO WordPress installation** used an authorised **HTTPS-REST-API**.

The documented migration scope included:

- pages and posts, including Gutenberg content, media and alt text;
- navigation, headers and footers, templates and template parts;
- self-hosted fonts and relevant website and theme configuration;
- adapting internal URLs and referenced WordPress IDs to the target system.

An important task was **URL and ID mapping**: plausible links alone are insufficient if navigation entries or content blocks still reference IDs from the development installation. The transferred resources were therefore read back after writing and compared with the intended target state.

A **server-side PHP snippet** was used for individual meta descriptions because of a documented plugin incompatibility. This also required accounting for the posts index, which WordPress handles separately. This implementation was part of the agent-assisted technical work; the repository does not contain the snippet.

## Infrastructure and communication paths

![Bellezza – infrastructure and agent-assisted development and deployment process](assets/bellezza-infrastructure.en.png)

Bellezza – AI-assisted development and deployment process. Development period: October–November 2026; website live in production as confirmed by the client.

## Quality assurance and outcome

Backups and inventories were created before major transfers. Read-back checks verified content, mappings and settings. The project reports also document HTTP checks of media and frontend checks of navigation, images and presentation on desktop and mobile devices, including horizontal overflow.

The website is **live and operating in production**, as confirmed by the client. On **17 December 2026 at 12:15 CET**, it was publicly accessible with **HTTP 200**; the HTTP-to-HTTPS redirect, TLS certificate chain and hostname were successfully checked. The historical exclusion from indexing during migration does not describe the current operational status. This snapshot does not guarantee continuous availability, full functionality, search engine indexing or legal compliance.

## Technologies and lessons learned

**WordPress · Gutenberg · REST-API · HTTPS · PHP · self-hosted web fonts · ODROID C4 · STRATO**

The project illustrates how important clear requirements, specialised responsibilities and verifiable acceptance checks are in AI-assisted work. Complete migration inventories, consistent mapping and distinguishing API success from the presentation actually checked were particularly important.

## Project documentation

This repository serves exclusively as project documentation.
