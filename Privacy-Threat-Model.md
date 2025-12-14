Privacy Threat Model

A comprehensive privacy threat model is essential because Wi-Fi measurements often correlate with location traces, which can reveal personal patterns. Unlike generic sensor data, mobility-linked information is uniquely sensitive and can be exploited even in coarse form.

Identifiability of Mobility Patterns

Research has shown that a small number of spatiotemporal points can uniquely identify most individuals in a dataset. On a college campus, patterns in class locations, dormitory residence, work-study schedules, and daily habits make re-identification even easier. Repeated location clusters around a single building, especially at late-night hours, may reveal a person’s residence hall.

Location-Based Inference Risks

Beyond identifying who someone is, network data could reveal where they go and when. A pattern showing recurrent visits to health-related facilities, for example, may imply medical or counseling activities. Visits to academic support services could inadvertently expose personal struggles. These are not simply theoretical risks; they represent genuine ethical concerns that shape system design.

Membership and Participation Disclosure

Even if exact locations are hidden, an attacker might attempt to determine whether a specific student participated in the sensing program. Without protections, upload timing or measurement density could betray this information. LDP helps mitigate this by adding structured uncertainty.

Potential for Function Creep

Data collected for network performance could, if mishandled, be repurposed for behavioral monitoring—for instance, tracking study habits, attendance, or residence-hall activity patterns. Ethical system design must therefore strictly constrain data usage and prevent unintended secondary applications.

These risks demonstrate that simple anonymization is insufficient and reinforce the need for mathematical privacy guarantees.
