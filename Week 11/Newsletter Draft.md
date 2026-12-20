---
type: newsletter-issue
project_week: 11
status: draft
reviewed_by:
---

# Who Is Checking the Decisions AI Makes?

*Week 11 | December 14–20, 2026*

**New evidence from AI laboratories, proposed workplace protections and a lawsuit filed in Rhode Island put the quality of human oversight under scrutiny.**

Imagine asking an AI assistant to analyze a spreadsheet. It returns a convincing report, complete with charts and recommendations. What you might not see is that it quietly excluded some of the records because it considered them irrelevant. The calculations could be perfectly correct and the conclusion still misleading.

That distinction becomes especially important when AI is used to develop other AI systems. This week, OpenAI published an investigation into how well its own researchers understood decisions made by their coding agents. At the same time, European officials proposed protections for workers managed by algorithms, and four American states took their concerns about advanced AI development to federal court.

These developments arrive as companies are investing in more powerful hardware and incorporating AI into more of their daily operations. The question is no longer simply whether people have the final say. It is whether they have enough information to exercise it.

## Headlines

- **[OpenAI examines oversight inside its own laboratory](https://openai.com/index/human-oversight-of-ai-research/):** Researchers struggled to identify some important choices made by their coding agents.
- **[Micron announces a $25 billion New York investment](https://investors.micron.com/news/press-release/2026/Micron-to-Invest-25-Billion-in-Marcy-New-York-for-its-First-U-S--Advanced-Packaging-Site-for-High-Bandwidth-Memory/default.aspx):** The proposed facility would expand domestic production capabilities for specialized memory.
- **[Europe proposes new workplace protections](https://employment-social-affairs.ec.europa.eu/news/commission-proposes-quality-jobs-act-strengthen-workers-rights-and-give-businesses-clearer-rules-2026-12-15_en):** Workers would gain stronger rights to challenge consequential automated decisions.

## Technical

### Frontier models: When an experiment changes without its researcher noticing

An [internal study released by OpenAI on December 18](https://openai.com/index/human-oversight-of-ai-research/) examined how Codex, its coding agent, participates in research. Between April and November, the number of experimental design choices attributed to Codex increased sixteenfold, while usage traffic increased eightfold, excluding bulk automated workflows.

The company also tested 94 researchers on choices made during their recent agent sessions. For decisions rated most important, participants answered 51% of the questions they attempted correctly. Randomly selecting among the three possible answers would yield approximately 33%.

This was a retrospective exercise within one company. It does not prove that agents have caused researchers to lose expertise, nor does it measure the effectiveness of every layer of review. OpenAI notes that particularly consequential research results undergo further scrutiny.

Nevertheless, the findings point to a weakness in relying on final-output review alone. A researcher can inspect a graph without knowing whether an agent changed the assumptions behind it. An accountant could face a similar problem reviewing a reconciliation, or a software engineer examining a successful test that no longer checks the original requirement.

One practical response would be to require agents to maintain a record of consequential decisions, including changes to assumptions and the evidence supporting them. Reviewers could then focus their attention on choices that affect the validity of the work instead of attempting to reconstruct an entire session.

### Hardware: The memory behind the AI boom

Processors get much of the attention in discussions about AI infrastructure, but they also need a rapid supply of data. High-bandwidth memory, or HBM, helps meet that demand by placing stacked memory chips close to computing hardware.

On December 17, [Micron announced plans](https://investors.micron.com/news/press-release/2026/Micron-to-Invest-25-Billion-in-Marcy-New-York-for-its-First-U-S--Advanced-Packaging-Site-for-High-Bandwidth-Memory/default.aspx) for a $25 billion advanced packaging facility in Marcy, New York. Production at the new site is targeted for 2031, with an interim operation in leased facilities planned for 2028.

The company anticipates roughly 18,000 jobs associated with the project at full build-out, including 3,000 direct positions. These are projections, not current vacancies or guaranteed employment.

The announcement illustrates how the AI supply chain extends beyond chip design. Manufacturing, specialized assembly and the workforce needed to support those operations are investments with timelines measured in years rather than software release cycles.

## Jobs

### Companies are adopting AI at very different speeds

[OpenAI's December 15 enterprise report](https://openai.com/index/enterprise-ai-in-2027/) finds a growing divide among its business customers. In May, companies in the highest usage decile generated 4.9 times as many output tokens per active user as the middle group. By November, the ratio was 8.1.

Tokens are small units of text or other model output. They measure activity, not the value of a completed assignment. The figures describe eligible OpenAI enterprise customers and should not be interpreted as a comparison of productivity across the entire economy.

For businesses planning their 2027 technology budgets, this is a useful distinction. A department that generates ten times more AI output may still have the same approval bottlenecks or customer response times. Measuring the cost and quality of finished work offers a more useful basis for deciding which deployments to expand.

### Europe wants a person behind consequential employment decisions

The European Commission introduced its [Quality Jobs Act proposal on December 15](https://employment-social-affairs.ec.europa.eu/news/commission-proposes-quality-jobs-act-strengthen-workers-rights-and-give-businesses-clearer-rules-2026-12-15_en). It estimates that intensive software-based management affects approximately 48 million workers in the EU.

Under the proposed directive, dismissal and serious disciplinary decisions could not be left to algorithms. Employees could seek explanations and human reconsideration of important automated decisions. The proposal also addresses privacy and communication outside working hours.

These provisions are not yet law. But they offer employers a concrete design question: if a system flags an employee for poor performance, can a manager examine the underlying evidence, correct an error and reach a different conclusion?

## Broader social impact

### Americans are worried about where the jobs will go

[Pew Research Center's December 18 year-end review](https://www.pewresearch.org/short-reads/2026/12/18/what-we-learned-about-ai-in-2026/) revisited a June survey in which 71% of US adults expected AI to reduce employment over the next twenty years, compared with 64% in 2024.

Those numbers measure expectations rather than actual job losses. They also help explain why an organization's decision to introduce AI can become a question of trust, even when its stated goal is to assist employees. Communicating which tasks will change, what training will be available and how performance will be evaluated can matter as much as explaining the technology itself.

## China and open weights

### DeepSeek makes its Flash model more capable without raising API prices

[DeepSeek updated V4.1 Flash on December 14](https://api-docs.deepseek.com/updates/?release=releasing-the-full-suite-of-application-apis), reporting improvements in coding and computer-use evaluations. The company says the update was trained using both Nvidia and Ascend hardware and retains existing API pricing.

[Cloudflare's release notes](https://developers.cloudflare.com/changelog/post/2026-12-14-deepseek-v4.1-flash-1214-workers-ai/) list a Terminal-Bench 4.1 score of 61.1, compared with 39.2 for the previous checkpoint. These reported results are not independent validation.

The update can also make independent tool requests concurrently, potentially reducing waiting time. For developers, the important test will be whether those improvements translate into reliable completion of their own workflows. Hosted availability does not establish that new downloadable model weights have been released.

## Regulation and politics

### Rhode Island becomes a venue for the frontier AI safety debate

On December 16, [Axios reported](https://www.axios.com/2026/12/16/state-lawsuit-openai-anthropic-ai?stream=top) that four states brought a federal case in Rhode Island seeking restrictions on advanced AI development and independent safety supervision.

The requested intervention would reach into development itself, rather than focusing exclusively on products already available to consumers. The allegations are disputed, and the requested restrictions are not a court ruling.

The distinction matters because testing a finished product and examining how it was developed are different forms of oversight. The latter raises difficult questions about access to proprietary research, the qualifications of outside reviewers and the evidence needed to justify a pause.

## The takeaway

A useful goal for 2027 is to make important AI-assisted decisions easier to inspect and challenge. That means recording assumptions, giving reviewers access to evidence and ensuring they have the authority to intervene. Without those conditions, assigning a person to approve the final result may provide less protection than it appears to.

<!--
EDITORIAL ONLY: remove before publication.
Week overview: [Week 11](Week%2011.md).
Research: [Monday](Sources/2026-12-14-mon.md), [Wednesday](Sources/2026-12-16-wed.md), [Friday](Sources/2026-12-18-fri.md).
Week 10 draft reviewed for overlap. Selected seven distinct stories. Primary pages reopened for OpenAI oversight and enterprise reports, Micron, European Commission, Pew, DeepSeek and Cloudflare. Reuters and AP lawsuit pages could not be reopened; accessible dated Axios reporting used instead, with claims limited to the filing and requested relief. Reuters and AP search records corroborate the four-state count but are not relied on as standalone evidence. No independent replication claimed. Final editorial review and external link check required.
-->
