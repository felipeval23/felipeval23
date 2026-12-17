<img src="./assets/banner.svg" alt="Felipe Burbano, Backend and Integration Engineer" width="100%">

### Hi, I'm Felipe 👋

I'm a Systems Engineer with **10+ years of experience** making systems talk to each other. I have worked on backend and integration projects in banking, insurance, healthcare, telecom, GPS tracking and B2B commerce, with teams in Colombia, the United States, Germany and India.

Most recently I was a **Tier 4 Integration Engineer** on a B2B middleware platform, the person who gets the ticket when an order is lost somewhere between two companies. Today I also build AI voice agents and automations, and I ship my own products.

📍 Pasto, Colombia, open to relocation to Germany and other European countries<br>
🗣️ Spanish (native), English (C1), German (A1, learning)<br>
💼 [linkedin.com/in/felipeburbanov](https://linkedin.com/in/felipeburbanov)

## Experience

| Company | Role | What I did |
|---|---|---|
| **DemandBridge** (USA) | Tier 4 Integration Engineer | Owned complex integration tickets on FlowPoint, a middleware built on Apache ServiceMix and Camel that moves B2B orders over cXML, EDI and AS2 for 50+ customer environments. Built XSLT mappings, a Shopify API integration, and FlowMapper, a Spring Boot ETL platform. |
| **Chordline Health** (USA) | Backend Developer | Extended a Java and JSP healthcare platform with authorization status features and PDF generation. |
| **MAPFRE** (Colombia) | Software Architect | Designed the migration of a legacy JSF monolith to Spring Boot microservices on AWS (ECS Fargate, RDS, S3). |
| **SURA** (Colombia) | Backend Developer | Built features with Spring Boot and AWS, PL/SQL analysis, and CI/CD with Jenkins and Azure DevOps. |
| **CalAmp** (USA) | Backend Developer | Automated Salesforce data processing for GPS tracking. Developed features with Java, AWS CDK and CloudFormation. |
| **Comviva, Tech Mahindra** | Backend Developer | Developed a reactive orchestrator (Spring WebFlux) connecting telecom operators, with a team across India and Latin America. |
| **Bancolombia** (Colombia) | Backend Developer | Built customer onboarding microservices with Spring Boot, RabbitMQ and Aurora PostgreSQL. |
| **Katary, La Salle University** | Backend Tech Lead | Led the backend team of an academic management system (Spring Boot, Angular, Oracle). |
| **SIO** (Colombia) | Full Stack Developer | Migrated a hospital system from Oracle Forms to the web with Vue, Nuxt and Java. |
| **HEDERA** (Berlin, Germany) | Full Stack Developer and DevOps | Built an Android app for energy survey data collection and contributed to the web and training platforms. I still support their infrastructure as a freelancer. |
| **Monos Expertos** (Colombia) | Web Developer | Designed and built client websites with JavaScript, PHP and CMS platforms. |

## Public code

**[order-management-service](https://github.com/felipeval23/order-management-service)**<br>
Order microservice with hexagonal architecture, JWT, an explicit state machine and async events. Includes a concurrency test where 32 threads compete for the same stock without overselling, plus architecture decision records.<br>
`Java 17` `Spring Boot 3` `Flyway` `JUnit 5` `JaCoCo`

**[document-management-service](https://github.com/felipeval23/document-management-service)**<br>
PDF storage API designed to stream uploads of up to 500 MB with only 50 MB of heap, with tag search and presigned downloads.<br>
`Java 17` `Spring Boot 3` `PostgreSQL` `MinIO` `Docker`

## Things I have built

**Products**

- **[Selecta](https://selecta.dating)**, an invitation only dating web app for Latin America with human reviewed profiles. Next.js, React, TypeScript, Supabase.
- **[DevIA](https://github.com/felipeval23/devia-web)**, my AI and automation consultancy for small and medium businesses.

**AI agents and automation**

- **FlowMapper**: an LLM writes the mapping rules once during onboarding, then the platform runs them deterministically, with no model call per file. Java 21, Spring Boot 3, Claude API.
- **Voice agents for restaurants**: the customer talks, the dishes appear on screen, and the order is sent to the restaurant's WhatsApp. ElevenLabs.
- **WhatsApp ordering assistant**: delivery pricing by zone, order confirmation and local printing. n8n, Claude API, Node.js.
- **Carrier onboarding and load matching agent**: inbound voice workflow demo for logistics. HappyRobot, Google Apps Script.
- **Growth agents**: finds relevant conversations, drafts helpful replies and waits for my approval on Telegram before posting. Python, Claude API, GitHub Actions.
- **Job search pipeline**: collects openings, scores the fit and logs the results. n8n, Claude API.

**Web tools**

- **Browser softphone**: outbound calls over WebRTC. Next.js, Twilio.
- **Catalog CMS**: admin panel with users, bulk import and backups that publishes a static site. PHP, SQLite, MySQL.
- **Tax automation**: generates Colombian DIAN reports (Formato 1001).

## Toolbox

| Area | Tools |
|---|---|
| **Backend** | Java, Spring Boot, Spring WebFlux, Python, Node.js |
| **Integration** | Apache Camel, ServiceMix, XSLT, cXML, EDI, AS2, REST, SOAP, RabbitMQ |
| **Cloud and DevOps** | AWS (ECS Fargate, RDS, S3, CDK, CloudFormation), Docker, Jenkins, Azure DevOps, Linux, Nginx |
| **Data** | PostgreSQL, Aurora, Oracle and PL/SQL, MySQL, DynamoDB, Supabase |
| **Frontend** | React, Next.js, TypeScript, Vue, Nuxt |
| **AI** | Claude API, MCP, n8n, ElevenLabs, Twilio |
| **Labs and proofs of concept** | Kafka, Terraform, Kotlin, MongoDB, MuleSoft |

## Education

**Systems Engineering**, Universidad Mariana, Pasto, Colombia

---

Working on an integration, a backend migration or a voice agent? [Write to me on LinkedIn](https://linkedin.com/in/felipeburbanov).
