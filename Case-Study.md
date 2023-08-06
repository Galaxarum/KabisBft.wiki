## Scenario

In this scenario, an art exposition's physical security involves four parties working together. **ArtEstate**, a specialized real estate company, is responsible for the exhibition buildings. To protect the valuable artworks, ArtEstate hires **SafeSense**, an alarm systems company, and **SafeCorp**, a private security firm. Additionally, the exhibitions are insured through **Ensure**, an insurance company.
The SafeSense alarm system comprises interconnected sensors that monitor the buildings for any suspicious activity, triggering an alarm if potential intruders are detected. SafeCorp's role is to conduct regular patrolling of the exhibition buildings during the night, ensuring there are no signs of intrusion and responding promptly when an alarm is raised. SafeCorp's agents scan RFIDs at access gates to track their activities.

The insurance coverage and premium are determined through a mutual agreement among all parties involved: ArtEstate, SafeSense, SafeCorp, and Ensure. For instance, Ensure may offer ArtEstate a lower premium if SafeCorp commits to more frequent patrolling and guarantees swift intervention after SafeSense triggers an alarm.
To ensure compliance and accountability, an event system receives data from the alarm system and agents, tracking activities and responses. If, for example, a SafeCorp agent arrives late at the scene after an alarm has been triggered, Ensure might be entitled to partial compensation from SafeCorp for the coverage of a theft event. Conversely, if a SafeCorp agent finds a door open without any corresponding alarm from SafeSense, SafeSense might be held liable.

This scenario illustrates a common situation where different parties collaborate while managing conflicting interests. Similar scenarios can be found in various domains, such as supply chains and IoT environmental monitoring. In these cases, the effective functioning of the system relies on trust, cooperation, and a clear understanding of each party's responsibilities and obligations. Implementing a robust event system can help maintain compliance and foster a sense of accountability among the involved entities.

## Properties and constraints

The system's structure involves distinct roles, with SafeSense collecting and distributing events from sensors, SafeCorp receiving events from agents' portable devices, Ensure verifying policy violations through queries, and ArtEstate aggregating events in a dashboard to monitor exposition building security. However, to establish accountability for any violations of the responsibility agreement, the event system must exhibit the following critical properties:

1. **Tamper-proof:** Ensuring that none of the parties can alter the event history is paramount. For example, SafeCorp should not have the ability to add events retrospectively to conceal an unchecked entrance, violating the security agreement.

2. **Non-repudiation:** Each party must be held accountable for the events it generates. For instance, SafeSense cannot deny triggering a false alarm. This prevents any entity from disowning its actions or events.

3. **No third-party authority:** The system should not depend on a centralized third-party with ultimate authority over event generation. In the art exposition context, stakeholders should not rely on blindly trusting the event distribution service provider.

4. **Consistency:** All parties must adhere to a unified event order. For instance, Ensure should not claim a refund from SafeCorp by citing a gate check before an alarm without any subsequent intervention, while SafeCorp claims the agent checked the gate after the alarm and found no breach.

## Setup 

The setup is very simple, SafeSense produces both alarms and false alarms. SafeCorp consumes these messages and responds with the confirmation of the intervention after the alarm. ArtEstate and Ensure both consume these messages from the two producers. All the consumers can and should be implemented with consumer groups for better performance and resiliency.

![image](https://github.com/Galaxarum/KabisBft/assets/75120767/ed091cda-1696-4177-b558-8979abb03755)

## Code

The code for this project can be found inside this repo at these locations:
* Receivers' `docker-compose`: [here](https://github.com/Galaxarum/KabisBft/tree/main/src/main/java/kabis/art_exhibition)
* Senders' `docker-compose`: [here](https://github.com/Galaxarum/KabisBft/blob/main/docker/art_exhibition/runner/art-exhibition-compose-receivers.yaml)
* Java code: [here](https://github.com/Galaxarum/KabisBft/blob/main/docker/art_exhibition/runner/art-exhibition-compose-senders.yaml)