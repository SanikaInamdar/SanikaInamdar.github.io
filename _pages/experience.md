---
layout: page
title: experience
permalink: /experience/
description: professional experience in cloud backend engineering, distributed systems and applied AI
nav: true
nav_order: 1
---

<!-- Style: no "I". Start each point with an action verb, and name the technology and the result.
     To add work, put a "- **Short title.** Verb-led description." line under the right #### heading. -->

<link rel="stylesheet" href="/assets/css/sections.css">

<div class="jump">
<a class="main" href="#espressif">Espressif Systems</a> <a href="#rainmaker">ESP RainMaker</a> <a href="#private-agents">ESP Private Agents</a> <a href="#zerocode-ai">ESP ZeroCode AI</a> <a href="#team">Collaboration</a>
</div>
<div class="jump">
<a class="main" href="#mastercard">Mastercard</a> <a class="main" href="#azodha">Azodha</a>
</div>

<div class="place"><h2 id="espressif">Espressif Systems</h2><span>Jun 2024 – present</span></div>

**Software Engineer (T2), Cloud Backend Engineering** · Pune, India<br>
*Promoted from Associate Software Engineer (T1) to Software Engineer (T2) in July 2026*

Backend engineer on three cloud products for Espressif, the maker of the ESP32 family of chips. Responsible for features from design through rollout, across serverless architecture, data modeling, cost and reliability.

<div class="card-box" markdown="1">

<h3 id="rainmaker">ESP RainMaker</h3>

[ESP RainMaker](https://rainmaker.espressif.com) is an end-to-end IoT cloud platform that connects ESP32 devices to the cloud and to phone apps.

<div class="tags"><span>Go</span><span>AWS Lambda</span><span>API Gateway</span><span>DynamoDB</span><span>Cognito</span><span>CloudFormation</span><span>SES</span><span>SNS</span><span>S3</span></div>

#### Feature development

- **Multi-language messaging.** Designed and delivered language-specific templates for eight email and SMS types, with fallback rules, Cognito trigger integration and automatic migration of existing templates during upgrades.
- **Push notifications.** Added priority levels for Android and iOS, sound and rich content on iOS, device-generated alerts, and APIs to reset custom templates.
- **Administration APIs.** Built APIs for user–device mapping, license details, and deployment-wide control of log level and retention without redeployment.
- **Public user profiles.** Delivered a new service end to end, including its data model, Lambda function and APIs.

#### Database design

- **Device-ownership history.** Redesigned the DynamoDB data model around a precomputed aggregate table, supporting nine query combinations and reducing database cost by approximately 30–35%. Maintained consistency through atomic counters, a one-time backfill and DynamoDB Streams.
- **Partial batch updates.** Developed a reusable Go helper that updates only the specified fields across many records in parallel, using bounded goroutines.

#### Scale and concurrency

- **Shared device-group counts.** Resolved a race condition between a synchronous API and its asynchronous worker by passing a snapshot of ownership state into the job and de-duplicating multi-owner updates.
- **Bulk device registration.** Moved validation of 50,000-device files from the API into a batch job to remove a request timeout.
- **Long-running jobs.** Built checkpoint-and-resume Lambda jobs for operations that span every user or group in a deployment.

#### Security

- **Protected configuration changes.** Introduced single-use email verification codes, with expiry and attempt limits, for high-impact settings such as data encryption and single sign-on enforcement.
- **Verified contact details.** Enforced verification of email and phone changes at the identity-provider level.

#### Cost optimization

- **Identity cost.** Co-developed the migration of Cognito user pools to a lower pricing tier, for a projected saving of about 63% at 100,000 monthly active users. Implemented it as a run-once, fail-safe CloudFormation custom resource.

#### Proofs of concept and tooling

- **Cloud cost forecasting.** Developed a per-feature AWS cost model from a Python proof of concept into a React and TypeScript application with scenario presets and growth forecasts. Validation against AWS billing rules identified a pricing-formula error of about 10,000×.
- **Admin command-line tool.** Improved device certificate and QR code generation for manufacturing, and contributed two related changes to the open-source [ESP-IDF](https://github.com/espressif/esp-idf) framework.

#### DevOps and releases

- **CI/CD.** Contributed linting, unit-test and coverage stages to the backend's GitLab CI pipeline, and set up build and deployment pipelines for five documentation and web repositories.
- **China region.** Supported the production deployment for China, covering configuration, storage and dashboards.

</div>

<div class="card-box" markdown="1">

<h3 id="private-agents">ESP Private Agents</h3>

[ESP Private Agents](https://www.espressif.com/en/news/ESP_Private_Agents) is a platform to build, host and run private, multimodal AI agents for connected devices.

<div class="tags"><span>Python</span><span>TypeScript</span><span>React</span><span>AWS Lambda</span><span>Step Functions</span><span>Amazon Bedrock</span><span>OpenSearch Serverless</span><span>DynamoDB</span><span>CDK</span><span>MCP</span><span>Jenkins</span></div>

#### Feature development

- **Knowledge base service (RAG).** Evaluated five architectures and rebuilt an embedded document-search feature as a standalone serverless service with 29 Lambda functions and five Step Functions workflows. AI agents, desktop assistants, code editors and a command-line tool access it through the Model Context Protocol (MCP).
- **Knowledge base management.** Delivered APIs and dashboard features for updating sources, configuring document chunking and retrieval, and tracking status.
- **Public agents.** Built an embeddable chat for agents that owners choose to make public, with safeguards for tools that require a personal login.

#### Architecture and scale

- **Workflow orchestration.** Designed idempotent, resumable Step Functions workflows so that jobs lasting hours run reliably within Lambda's 15-minute limit.
- **Reliable resource deletion.** Rebuilt deletion as a multi-phase workflow that completes only after the cloud provider confirms release.
- **API latency.** Used traffic analysis to move the service to a regional API, after finding that 90–100% of calls originated in the same region.

#### Database design

- **Conversation storage.** Redesigned the DynamoDB conversation table and removed an unnecessary index. Reduced writes per conversation by about 66% through batching, and reads to reopen a chat from three to one.

#### Security and identity

- **Access control.** Implemented separate administrator and end-user authentication, a PKCE-based command-line login, and access settings for each knowledge base.
- **OIDC integration.** Extending the product suite to support any standards-based (OIDC) login provider.

#### Cost optimization

- **Scale-to-zero infrastructure.** Provisioned vector storage on demand and removed it when unused, saving about $173 per month for each idle account.

#### Proofs of concept

- **Real-time voice.** Prototyped a voice agent over WebRTC, and designed a pooled relay with 400 slots and per-user limits.
- **Agent runtime and guardrails.** Evaluated a managed AWS agent runtime in a private network and prototyped content guardrails with Amazon Bedrock.

#### Deployment and reliability

- **Deployment readiness gate.** Extended CloudFormation's one-hour limit to 12 hours for slow database index builds, using Step Functions. The solution was adopted by another product team.
- **Unified product deployment.** Built a single CDK and Jenkins pipeline for the multi-product platform, on a foundation designed by the team lead. Reduced deployment inputs by about 40%, with four AWS accounts deployed or migrated in one week.
- **Account cleanup automation.** Enhanced a shared tool that removes cloud resources safely and prevents orphaned infrastructure costs.

</div>

<div class="card-box" markdown="1">

<h3 id="zerocode-ai">ESP ZeroCode AI</h3>

[ESP ZeroCode AI](https://developer.espressif.com/blog/2026/11/introducing-esp-zerocode-ai/) is a browser-based studio for building ESP32 products with AI agents. Joined in August 2026 to lead a production-readiness review ahead of a large event.

<div class="tags"><span>TypeScript</span><span>AWS Lambda</span><span>S3</span><span>CloudWatch</span><span>Terraform</span></div>

#### Scale and reliability

- **Capacity.** Increased concurrency headroom fivefold on a live application serving about 96,000 Lambda calls per week, and derived CloudWatch alarms from live account quotas.
- **Concurrent writes.** Introduced compare-and-set writes with retries, reducing failures from 12 to zero in a test with 24 simultaneous writers.
- **Observability.** Implemented structured, per-request logging to measure errors and slow operations.

#### Performance

- **Publishing.** Parallelized the generation of product summaries to shorten publishing time.
- **Data transfer.** Optimized operations to fetch individual files instead of complete firmware builds.

#### Feature development

- **Build notifications.** Delivered in-app, desktop and email notifications for builds awaiting user input.
- **Community media.** Added photo and video comments, with privacy controls for media deletion and location data.

#### Cost optimization

- **Spending controls.** Enabled credit limits per user and per product, and added monthly budget alerts.

</div>

<div class="card-box" markdown="1">

<h3 id="team">Collaboration and leadership</h3>

- **Code review.** Contributed about 250 review comments across 55 merge requests by November 2026.
- **API standards.** Initiated API design guidelines for the platform and presented them to the engineering team.
- **Cross-functional work.** Collaborated with QA, dashboard, mobile, firmware and identity teams, and led a weekly sync with colleagues in China on cost forecasting.
- **Customer support.** Investigated 30–40 customer issues and developer queries in 2025, and supported customer deployments.
- **Documentation and outreach.** Authored deployment and authentication guides, produced product demos, and volunteered at the Smart Home Expo.

</div>

<div class="place"><h2 id="mastercard">Mastercard</h2><span>May – Jul 2023</span></div>

**Software Engineer Intern, Mastercard Payment Gateway Services** · Pune, India

Worked on an internal regression-monitoring platform used by about 45 engineering teams across six countries. Received a full-time return offer.

<div class="tags"><span>Node.js</span><span>KeystoneJS</span><span>MongoDB</span><span>Jenkins</span><span>JMeter</span></div>

#### Backend

- **Release-health reporting.** Resolved a state-persistence defect across releases and added failure-duration metrics to the dashboard, eliminating manual inspection of Jenkins logs.

#### CI/CD and observability

- **Failure attribution.** Automated the mapping of test failures to responsible teams, using ownership metadata from JMeter CI builds and extended REST APIs.

<div class="place"><h2 id="azodha">Azodha</h2><span>Dec 2022 – Mar 2023</span></div>

**Web Developer Intern** · US-based startup

Led the migration of a multi-product web platform from React to Next.js 13, authoring about 98% of the frontend codebase. Received a full-time return offer.

<div class="tags"><span>Next.js 13</span><span>React 18</span><span>Tailwind CSS</span><span>Node.js</span><span>MongoDB</span></div>

#### Frontend

- **Next.js migration.** Migrated the platform to server-side rendering and static site generation.
- **Content delivery.** Rendered Notion-authored content through a headless CMS. Adopted Incremental Static Regeneration after evaluating four rendering strategies, publishing updates in about ten seconds without redeployment.
- **Codebase consolidation.** Unified two product portals using nested dynamic routing and shared layouts, reducing duplicated page code by about 50%.
- **User interface.** Developed search and category filters, carousels and embedded media, including complex state management.
- **SEO and analytics.** Improved search engine optimization by 30% and integrated sitemaps, structured metadata and analytics.

#### Backend

- **Data models and APIs.** Developed MongoDB schema models and CRUD APIs in Node.js.
