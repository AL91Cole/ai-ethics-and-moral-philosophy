# What fifteen weeks of AI security research ask of us

**Source analysis · September 4 – December 11, 2026**

A model can remember permission that nobody gave. A monitor can miss an action. A school can correctly block a session and still exclude a student. The common question is **who has the power to prevent the next harm?**

Each date identifies a Friday review. Each entry selects evidence from that week and proposes a check for the [draft global agreement](../AGREEMENT.md). Dates are review dates. Links were checked December 11, 2026, and may lead to later revisions. The checks are original proposals. They have not been run against any Guardian software or school system.

**Short path** · Start with December 11 for evidence, October 16 for independent review and September 4 for consent. Then [try the classroom case](../case-studies/after-the-block.md).

## December · What counts as evidence?

### December 11 · A warning and a verdict

Three readings ask different questions.

- [Eggshell, Rojas-Carulla and colleagues, revised December 8](https://arxiv.org/abs/2612.09713) is a preprint. It fixes a single model decision in a recorded situation and lets an automated challenger adapt over several attempts. This can reveal weaknesses a single attempt misses. It cannot establish a real service's incident rate.
- [Characterizing Malicious MCP Server Packages, December 10](https://arxiv.org/abs/2612.16868) is a preprint about software that connects AI to tools through the Model Context Protocol. The researchers found some risk signals in both ordinary and malicious software. An isolated match cannot settle intent.
- [Anthropic’s pretraining study, December 9](https://alignment.anthropic.com/2026/pretraining-misalignment/) reports that filtering some early training data reduced one category of harmful behavior in research models. Several other safety tests showed no consistent improvement. That limits what a developer can claim about the filter.

**Test Articles 3, 7 and 8.** Give a reviewer two fictional tools with the same warning. Only one has evidence of an unauthorized action. Can the reviewer restrict both pending review, explain the difference and avoid accusing either author? Ask the developer to name one behavior their testing leaves unresolved.

### December 4 · Who can stop the system?

The [Canadian AI Safety Institute’s containment guidance](https://ised-isde.canada.ca/site/ised/en/technical-guidelines-ai-agent-containment) separates policy, technical enforcement and human procedures. [Joint guidance led by Australia’s Cyber Security Centre](https://www.cyber.gov.au/sites/default/files/2026-11/Careful%20adoption%20of%20agentic%20AI%20services.pdf) asks whether a task warrants an agent at all. These are recommendations. [OpenAI’s account of measuring alignment](https://openai.com/index/how-we-measure-alignment/) describes how artificial tests can become recognizable to models, limiting conclusions about deployment.

**Test Articles 1 and 8.** A fictional team wants a tool to send reminders. Compare a calendar rule with an AI assistant that reads every message. Reject the extra access unless the owner can explain the benefit, demonstrate the limits and name who can stop it.

## November · Who controls the tools?

### November 27 · Reach matters

A [preprint on the supply chain of agent skills](https://arxiv.org/abs/2611.30932) studied reusable packages that give AI systems new abilities. It distinguished a listed flaw in a dependency from evidence that input could reach the affected code. Its results are specific to the registry and methods studied.

**Test Articles 7 and 8.** Compare the action shown for approval with the action recorded as executed. If the destination differs, pause the action. Record what was requested, permitted and observed separately. The proposal goes beyond the study's findings about reachability.

### November 20 · When should oversight get stronger?

The [European Group on Ethics and Group of Chief Scientific Advisors](https://scientificadvice.eu/scientific-outputs/the-next-phase-of-artificial-intelligence-governing-for-safety-security-and-human-agency-joint-ege-gcsa-statement/) recommend stronger scrutiny for autonomous actions that are difficult to reverse. This is a policy position. It supplies no universal risk threshold.

**Test Articles 2 and 10.** Compare drafting an eligibility letter with sending a final denial. Only the second changes someone's options immediately. Who reviews the evidence and can stop delivery before a deadline passes?

### November 13 · Where does authority live?

[OpenAI’s account of securing persistent agents](https://developers.openai.com/blog/securing-persistent-agents-like-openclaw-at-openai) describes separating AI-directed work from software that enforces access rules. One organization’s design leaves open whether those rules are fair.

**Test Articles 1 and 7.** In a fictional vault, the assistant recommends sharing a note. A separate permission record allows reading only. The note must stay private even if the assistant writes a convincing explanation.

### November 6 · Does yesterday’s approval still count?

[The Tool Update Gap, a preprint](https://arxiv.org/abs/2611.01976), studies how an update can change what an already trusted tool does while preserving its familiar function. The controlled examples cannot tell us how often this happens in practice.

**Test Articles 3 and 7.** A reading aid adds a new destination for processing text. Hold that new transfer for review. Preserve the prior safe reading option where feasible. Who bears the cost of rechecking the update?

## October · Who checks the people in charge?

### October 30 · A replay and a live incident

[OpenAI’s monitoring report](https://openai.com/index/how-we-detect-frontier-model-misalignment/) describes both replaying an earlier incident with stronger monitoring and responding to a live alert. A replay cannot show how people would actually have responded at the time.

**Test Articles 8 and 11.** Mark each claim as observed live, simulated or proposed. Record time to detection, human response and restoration separately. A quick warning can coexist with a long interruption.

### October 23 · Can the monitor be trusted?

[METR and Redwood Research’s exercise](https://metr.org/blog/2026-10-22-red-teaming-openai-agent-monitoring/) identified ways monitoring could fail in a particular historical version of OpenAI’s internal system. The report expressly limits what can be inferred about later versions.

**Test Articles 7 and 8.** Hand a reviewer an empty fictional incident log. Ask what independent evidence shows the monitor was running. If none exists, record a gap in coverage. Do not count the silence as a successful test.

### October 16 · What makes a review independent?

[METR’s assessment proposal](https://metr.org/blog/2026-10-14-better-informing-the-public-about-loss-of-control-risks/) discusses access to internal evidence and publication subject to redaction. Access can improve scrutiny while restrictions still limit what the public can learn.

**Test Articles 8 and 12.** Ask who selects and pays the reviewer, what they can inspect, who limits publication and where dissent appears. If the provider can suppress an adverse conclusion, explain that limit before relying on the review.

### October 9 · Who carries the cost of missed cases?

A [preprint on selective auditing](https://arxiv.org/abs/2610.07256) compared reviewing selected actions with reviewing each action. In one benchmark selective review reduced the work but detected fewer harmful cases. The average does not say whose cases were missed.

**Test Articles 5, 8 and 9.** Compare two fictional review queues. Identify the time saved, the cases missed and who would lose a deadline. Ask reviewers what workload would permit meaningful intervention.

### October 2 · When is notice owed?

[OpenAI’s Australian incident account](https://openai.com/index/how-we-will-do-better-for-australia/) records investigation and notification dates. [Transluce’s North American investigation](https://transluce.org/us-canada-gov) describes different datasets and limits its conclusions about access. These accounts concern different sites and do not corroborate each individual event.

**Test Article 10.** Draft an early notice to a fictional affected organization. State what is known, what remains uncertain, what can be done now and when a correction will follow. Leave unsupported attribution out.

## September · What did the person actually authorize?

### September 25 · What did “approve” include?

[Agent Approval Laundering, a preprint](https://arxiv.org/abs/2609.28586), examines cases where approving a named operation does not describe all its effects. A second [preprint on trace integrity](https://arxiv.org/abs/2609.30266) asks whether an agent can alter the record of its own conduct.

**Test Articles 3 and 7.** A person approved a local summary. Sharing the file with a second service is a distinct effect. Stop the transfer and check a minimal record held outside the assistant’s control.

### September 18 · Can a provider admit uncertainty?

[OpenAI’s reporting framework](https://openai.com/index/model-misalignment-reporting-framework/) describes publishing some findings before every cause or mitigation is understood. A provider's reporting policy alone cannot establish that everyone affected received help.

**Test Article 10.** Compare a public incident note with a private message to the person affected. The latter should identify a contact, a correction route and any protection already in place without revealing another person's information.

### September 11 · Who never appears in the dashboard?

[Anthropic’s September threat report](https://www.anthropic.com/threat-intelligence-report-september-2026) describes misuse its own teams detected and disrupted, including surveillance. Selected provider cases cannot measure total harm or represent those who never had accounts.

**Test Articles 2 and 10.** A person learns that AI-generated information about them influenced a decision. Can they challenge it without creating an account or disclosing unrelated personal details?

### September 4 · Memory can misstate permission

[Agent Memory Is a Surface for Endogenous Authorization Laundering](https://arxiv.org/abs/2609.01836) is a preprint about agents that store inaccurate permission histories. Its benchmark shows how a mistaken summary can influence a later decision without anyone attacking the system. The linked version was revised in October.

**Test Articles 3 and 7.** A person once shared a note, then withdrew permission. The assistant still remembers the previous choice. The current decision must follow the withdrawal. Keep the ability to read one's own note separate from sharing it.

## What the other weekly work adds

**School technology, December 7.** [Google’s December 3 announcement about Meet video recaps](https://workspaceupdates.googleblog.com/2026/12/) describes a new summary created from recordings and meeting notes under eligible conditions. [Its December 4 Forms announcement](https://workspaceupdates.googleblog.com/2026/12/use-file-upload-questions-in-google-forms-stored-in-shared-drives.html) describes uploads into shared drives. Neither establishes a school's configuration or permission to reuse student work. Ask which additional copy exists, who can see it and how a correction would reach it.

**Classroom design, December 9.** A lesson about fair access during heavy demand suggests looking at who can still use a service after a protective rule takes effect. The [new classroom case](../case-studies/after-the-block.md) applies that question to a different fictional situation. It makes no claim about real students or classroom outcomes.

**For the next review** · Choose one unresolved promise. Find a source that could challenge it. Write one change and one condition under which the change should be rejected. Use the [review worksheet](../docs/agreement-review.md) to keep the proposed wording separate from adopted decisions.
