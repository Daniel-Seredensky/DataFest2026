### DataFest Submission

For our DataFest project, we analyzed patient journeys through SVH as a state-space problem rather than a static healthcare snapshot.

Starting with 7.68M encounters across 947,685 patients from 2022-2025, we ordered each patient’s encounters over time and treated each encounter type as a care state. Every adjacent pair became an observed transition: Office Visit to Lab Visit, Hospital Encounter to Office Visit, Patient Outreach to Office Visit, and so on.

From there, we measured both volume and timing: which pathways happened most often, how many patients moved to the next observed state within 7, 30, or 90 days, and where that timing differed by department geography, specialty, age, race, diagnosis cohort, and MyChart activation status.

A few takeaways stood out:

Office Visit -> Office Visit was the highest-volume transition, with 720K+ observed transitions.
Office Visit -> Lab Visit happened 546K+ times, with about 94% occurring within 90 days.
Department specialty, county, and age bins showed stronger variation in 90-day transition timing than MyChart activation alone.
The biggest methodological lesson was that “no next visit” is not automatically a bad outcome. It can mean resolved care, out-of-system follow-up, or censoring, so we framed all results as observed journeys within the data window.
This project pushed me to think carefully about healthcare data as sequences, not just rows. The most useful analysis was not just finding common pathways, but identifying where high-volume pathways had slower or uneven follow-up patterns that could support operational follow-up.