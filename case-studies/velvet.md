# Velvet · Two tattoo studios, one appointment system

[Profile](../README.md) · [Español](velvet.es.md) · [Velvet Tattoo Studio](https://velvetatto.com/) · [El Camino Tattoo](https://elcaminotattoo.es/) · [Velvet Academy](https://velvettattooacademy.es/)

**Client work · Product design, full-stack engineering and rollout · December 2026**

Three friends finish the Camino de Santiago and want to get tattooed together. Each chooses a different design. The studio has two workstations available. Can all three finish in time, and what happens if someone else takes a slot while the group is deciding?

That question shaped my work on El Camino. The same team also runs Velvet, where a custom request often needs an artist’s review and a quote before anyone can promise an appointment.

## What I built

I worked with the owner and reception staff to translate how they take enquiries, price work and organise appointments into two public websites and a shared staff panel. I designed the customer journeys, prototyped galleries and forms, and implemented the interfaces, server operations and database rules. The team supplied the studio policies and content.

| Customer journey | Decision in the software |
| --- | --- |
| [Velvet](https://velvetatto.com/) · Custom work | Keep the request, quote, acceptance and confirmed appointment distinct. Staff can tell what the customer has agreed to. |
| [El Camino](https://elcaminotattoo.es/) · Individual and group visits | Collect a choice for each person. Plan eligible designs together and route exceptions to staff for review. |
| [Academy](https://velvettattooacademy.es/) · Training | Let visitors review the programme and send an enquiry through a separately deployed site. |

![Concept sketches of the gallery, individual choices in a group and the reception queue](assets/velvet-wireframes.svg)

These are redrawn wireframes. On the public sites I focused on browsing artwork, inspecting it on touchscreens and moving from a piece to a request. In the staff panel the most important information is what needs attention next.

## What happens when two bookings compete?

I modelled each member’s duration and the available artists and workstations. With two stations, a third person can start when the first station is free, even if the second appointment is still in progress. The group reviews that schedule before committing.

The browser’s availability result can go stale. At confirmation the server checks the submitted choices and PostgreSQL takes transaction-scoped locks, recalculates the itinerary and compares it with the one the group saw.

| Failure | Behaviour I tested |
| --- | --- |
| Another booking takes a required slot | Roll back the entire group and offer another time. Nobody is left with a partial booking. |
| The browser loses the response after the commit | Recover the original result. Replaying the same request preserves the appointments and times. |
| A staff member changes availability | Check existing commitments and reject an outdated revision of the schedule. |

## Keeping the studios separate

I used **Next.js, React and TypeScript** in a pnpm/Turborepo workspace. The three studio apps share domain code and a server-only data layer built with **Drizzle and PostgreSQL**. The academy has its own deployment and enquiry flow.

Server operations check the staff member’s permissions. PostgreSQL row-level security scopes records to the studio, and composite foreign keys prevent a child record from referencing another studio’s parent. One regression test runs a query with no studio filter under the application role. It should see only its own appointments, and zero rows outside the scoped transaction.

I also carried approved campaign information from web enquiries into the panel. Discarding that information must leave the customer free to submit a request.

## Delivering a personalised keepsake

I proposed a PDF keepsake for pilgrims after their visit. Each participant can receive their own copy. The keepsake uses a separate selection of data from the private consent documents.

I separated **accepted by the email provider** from **delivered**. A background job prepares the file in private storage and sends a temporary link. Signed webhook events update the panel when the provider reports delivery or a bounce. Duplicate events are safe to replay. If an event arrives before the provider reference has been saved, the handler asks for a retry.

I rolled out delivery with a single controlled booking and checked the inbox, the PDF and the status in the panel before opening the queue. A delivery event alone cannot tell us whether the recipient read the document.

## Assistant

**In development.** I built a conversational layer using the AI SDK and Zod. The model returns a structured proposal including intent, language, supporting references, appointment details and a suggested reply. Application code checks prices and times against the studio’s rules and the customer’s message.

For example, a well-formed response can still quote an unsupported price. The application discards that reply and uses approved wording or hands the conversation to a person. Staff handle custom tattoo quotes. I test these decisions offline with simulated model responses and keep live model evaluation separate.

## Verification

On 14 December 2026, 92 selected database and integration tests passed locally across seven files, including group bookings, isolation, scheduling, attribution and delivery events. A separate local run passed 289 tests for the assistant core, including deterministic scenarios and simulated responses.

The three public websites were reachable. The staff panel and certificate rollout have deployment records. The checks above cover selected behaviour. They do not measure live model accuracy, sales or acceptance of every workflow. Client records and application code remain private.
