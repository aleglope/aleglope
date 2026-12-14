# Can I fit in another haircut?

[Profile](../README.md) · [Español](scheduling.es.md)

**Salon scheduling · Local pilot · TypeScript, Next.js and PostgreSQL**

A stylist can sometimes cut someone else’s hair while colour develops. The original client may still occupy a chair, and the stylist must be back in time for the next step. A calendar that marks the stylist busy for the entire appointment hides useful time. A calendar that simply treats the wait as free risks a conflict.

## The five minutes a calendar can miss

I built a tablet agenda and a scheduling engine that splits each service into phases. Each phase has a duration, resources and rules about whether the stylist can step away. This synthetic example comes from my tests.

| Time | Colour appointment | Second client |
| --- | --- | --- |
| 09:00–09:25 | Stylist applies colour | Waiting |
| 09:25–09:55 | Colour develops, first chair occupied | Haircut in a second chair |
| 09:55–10:00 | Colour still developing | Clean up |
| 10:00 | Stylist returns | Finished |

**09:25 works. 09:30 is too late.** A quarter-hour grid misses the only start that fits. I generate candidates at relevant resource boundaries, adjusting for when the new service needs each resource. A washbasin needed twenty minutes into the service changes the possible start time by twenty minutes.

For selected test days I also run a slower search that tries every minute. It uses the same scheduling rules but generates candidates independently. I check that each suggested slot is feasible and that the first and last valid starts of every window are present. This catches omissions that a test of a few hand-picked times might miss.

## Where the language model fits

A dictated request like *“Move tomorrow’s cut to ten”* can leave the appointment or time ambiguous. The model proposes a draft. The application checks that the service and professional exist, the details are supported by the request and the time makes sense in the local calendar. Where several interpretations remain, the assistant asks for clarification.

The model cannot rewrite service durations, remove mandatory checks or replace the selected client. Staff review the proposal and the scheduling engine decides whether it fits.

## What I verified

On 14 December 2026, 74 selected local tests passed across availability, interpretation, scheduling scenarios and evaluation. Cases include split shifts, occupied equipment, ambiguous clock changes and unsupported details from the model. The examples are synthetic. Calibration with the salon and acceptance on the target tablet remain separate steps.
