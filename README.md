# Alejandro González López

**Full-stack developer · TypeScript, PostgreSQL, applied AI & real-time systems**

Galicia, Spain · Open to remote roles in Europe and selected freelance projects

[Español](README.es.md) · [Portfolio](https://www.aglwences.dev/) · [LinkedIn](https://www.linkedin.com/in/alejandrogonzlopez/) · [Email](mailto:agonzlopez.11@gmail.com) · [Freelance work](https://alewences.es/)

I build software for the people who run a business. I work directly with the team, design the customer journey and write the React, API and database code behind it. I’m particularly interested in what happens when two people book the last slot, a payment is retried or an AI assistant gets a detail wrong.

## Featured project · Velvet

**[Two tattoo studios, one appointment system](case-studies/velvet.md)** · Next.js, TypeScript, Drizzle, PostgreSQL

At Velvet, a custom piece starts with a conversation and a quote. At El Camino, a group of pilgrims may choose different designs for the same visit. I built separate websites and a shared staff panel to handle both workflows.

The hardest part was keeping a group together. I made the database recheck capacity when the group confirms. If the last slot has gone, the entire booking rolls back. If the booking succeeded but the browser lost the response, the customer can recover the original appointments.

[Engineering decisions](case-studies/velvet.md) · [Velvet Tattoo Studio](https://velvetatto.com/) · [El Camino Tattoo](https://elcaminotattoo.es/) · [Velvet Academy](https://velvettattooacademy.es/)

## AI in my products

| Project | What I built | Where the software checks the result |
| --- | --- | --- |
| [Studio assistant](case-studies/velvet.md#assistant) · in development | Structured replies using AI SDK and Zod | Check quoted prices and times against studio rules. Route custom quotes to staff. |
| [Salon scheduling](case-studies/scheduling.md) · local pilot | Turn a transcribed request into an appointment draft | Match the service and time to the request, then check staff, chairs and washbasins for each phase. |
| [Rastro](case-studies/rastro.md) · local prototype | Extract supplier offers in a Node.js worker and keep the evidence in SQLite | Compare complete orders and pause when a paid API call may have succeeded without a recorded response. |
| [AudioNow](https://github.com/aleglope/production-systems-case-studies/blob/main/projects/audionow.md) · live sessions | Stream translated audio with NestJS, LiveKit, WebRTC and Palabra | Manage one translation client per room and language, detect stalled streams and reconnect. |

## Code you can inspect

- **[La Parrilla de Champi](https://laparrilladechampi.es/)** · Bilingual restaurant website. See [reservation tests](https://github.com/aleglope/La-Parrilla-de-champi/blob/main/__tests__/actions/reservas.test.ts), [placing 3D scans on a shelf](https://github.com/aleglope/La-Parrilla-de-champi/blob/main/lib/experience3d/meat-scan-placement.ts) and [keeping the viewer usable if AR fails](https://github.com/aleglope/La-Parrilla-de-champi/blob/main/__tests__/experience3d/meat-scan-dialog.test.tsx).
- **[Rural Hacker Museum](https://rural-hacker-museum.vercel.app/)** · A React Three Fiber gallery with LiDAR scans and AI-generated characters. Explore the [model registry](https://github.com/aleglope/RuralHackerMuseum/blob/master/src/core/models/ModelRegistry.ts) and [camera framing on small screens](https://github.com/aleglope/RuralHackerMuseum/blob/master/src/components/museum/CameraManager.tsx).

## Backend & integrations

For events, I worked on [registration and payments](https://github.com/aleglope/production-systems-case-studies/blob/main/projects/online-registration.md), keeping a stable payment attempt across Redsys retries and queuing writes to FileMaker. For [PrintFlow](https://github.com/aleglope/production-systems-case-studies/blob/main/projects/printflow.md), I connected a web kiosk to an Electron print client with locally prepared badges for offline use.

[Eight professional case studies](https://github.com/aleglope/production-systems-case-studies) cover my role, implementation and delivery stage for each system, including prototypes and technical mentorship. Client source code stays private where required.

## How I use AI to develop software

I use Codex and Claude Code to explore a codebase, compare approaches and implement small changes in parallel. I give each agent the relevant code, constraints and acceptance criteria. I review the diff and test the failure cases. For AudioNow, I used separate reviews for session leaks and database migrations.

In one Velvet regression test, I query appointments **without a studio filter** to verify that PostgreSQL still isolates each studio’s data.

[Engineering workflow](https://github.com/aleglope/production-systems-case-studies/blob/main/METHODOLOGY.md) · [Testing and validation](https://github.com/aleglope/production-systems-case-studies/blob/main/TESTING.md)

<details>
<summary>More projects and experiments</summary>

- [combivideo](case-studies/combivideo.md) · The same manifest and seed reproduce a particular edit across playback and export.
- [Beirocor](https://beirocor.es/) · Bilingual site for a local trades business, with project galleries and local SEO.
- [Groove In Club](https://github.com/aleglope/grooveInclub) · Next.js site for music events in Galicia.
- [VirusInvaders](https://github.com/aleglope/VirusInvaders) · Unity, C#, ScriptableObjects and custom HLSL shaders.
- **Billing** · Subscription and payment reconciliation in development with a Mollie adapter, including recovery after a lost provider response.
- **Music IA and Wentwit** · Experiments with resumable generation jobs and human approval before social publishing.

</details>

<details>
<summary>Technologies and tools by area</summary>

I work primarily with TypeScript, React, Next.js, Node.js and PostgreSQL. These tools span professional projects, prototypes and training.

I started with Python scripts and later studied AWS DevOps at CNTG in Galicia.

**Languages**

<img src="https://skillicons.dev/icons?i=ts,js,python,java,cs,cpp" height="48" alt="TypeScript, JavaScript, Python, Java, C sharp and C plus plus" />

**Frontend and 3D**

<img src="https://skillicons.dev/icons?i=react,nextjs,angular,threejs,tailwind,html,css" height="48" alt="React, Next.js, Angular, Three.js, Tailwind, HTML and CSS" />

**Backend and data**

<img src="https://skillicons.dev/icons?i=nodejs,nestjs,postgres,supabase,prisma,redis,mysql,graphql" height="48" alt="Node.js, NestJS, PostgreSQL, Supabase, Prisma, Redis, MySQL and GraphQL" />

**Infrastructure and testing**

<img src="https://skillicons.dev/icons?i=aws,docker,kubernetes,terraform,vercel,githubactions,git,jest,vitest,electron" height="48" alt="AWS, Docker, Kubernetes, Terraform, Vercel, GitHub Actions, Git, Jest, Vitest and Electron" />

**Games and design**

<img src="https://skillicons.dev/icons?i=unity,unreal,blender,figma" height="48" alt="Unity, Unreal Engine, Blender and Figma" />

</details>

<img src="https://raw.githubusercontent.com/aleglope/aleglope/output/snake.svg" alt="Animated GitHub contribution snake" />
