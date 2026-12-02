# Speaker script

Code-Driven Agentic Testing in Web Development · EMNLP 2026

Target speaking time: **20:00**, including handoffs and brief pauses. Q&A follows separately. Rehearse against the cumulative timestamps. When a figure is visible, pause briefly and point out the part you are describing.

- Speaker 1 · Motivation · slides 1–2 · 0:00–3:05
- Speaker 2 · CAT paradigm · slides 3–4 · 3:05–6:05
- Speaker 3 · CATJudge framework · slides 5–6 · 6:05–9:05
- Speaker 4 · Benchmark and scoring · slides 7–8 · 9:05–12:15
- Speaker 5 · Results and ablations · slides 9–11 · 12:15–16:20
- Speaker 6 · Failure modes and conclusions · slides 12–14 · 16:20–20:00

## Slide 1 · Code-Driven Agentic Testing in Web Development

**Speaker 1 · 0:00–0:55**

Imagine that an AI coding assistant has just delivered a web app. The home page loads, the buttons are visible, and the interface looks finished. How much confidence should that give us that the app actually works? The answer depends on what happens when a user starts interacting with it. Today we are presenting a paper by Bin Hong and colleagues that asks whether vision-language models can take on that testing job. The authors call their approach code-driven agentic testing, or CAT. We will cover the motivation, the testing paradigm, the framework, the benchmark, the results, and finally what the results mean for real quality assurance.

## Slide 2 · Why web testing needs more than a checklist

**Speaker 1 · 0:55–3:05**

Static code review can flag suspicious logic, and a checklist can verify an expected workflow. Both are useful, but neither directly answers the question posed by this paper. Imagine a page where an animation looks correct at first and only renders incorrectly once it settles. A screenshot taken at the wrong moment may miss the problem. A checklist may never ask the tester to inspect that state. As AI-generated applications grow more interactive, anticipating every such condition up front becomes increasingly expensive. The authors therefore focus on exploratory end-to-end testing in a real browser. The tester receives enough context to understand the application and must decide what to investigate. The distinction matters because a model that follows instructions well may still struggle to notice evidence, choose an informative follow-up, and report the actual defect. I will hand over to Speaker 2 to explain how the authors turn this problem into a testing paradigm.

## Slide 3 · CAT, CATJudge, and CATTest

**Speaker 2 · 3:05–4:30**

These three names refer to different layers of the work. CAT is the paradigm: a model uses browser automation code as its interface to an application and decides how to explore it. CATJudge is the implementation that runs those interactions and returns observations. CATTest is the benchmark that makes the testing ability measurable. This distinction clarifies what the experiments show. A measured score reflects a particular model working with CATJudge on CATTest. It is not a universal score for every possible web-testing environment. It also helps to contrast the information available at test time with the information used for evaluation. The tested model sees a running application and a QA-oriented project document. The annotated bug set is used to score its final output. This setup lets the authors measure how much of the relevant behavior the model discovers on its own.

## Slide 4 · Three perspectives on web testing

**Speaker 2 · 4:30–6:05**

The authors distinguish three perspectives. Developer-side review exposes implementation details, so it can identify suspicious code. Its weakness is that a suspicion does not necessarily appear as a problem when the app runs. User-side testing gives the model the same visual interface a person sees, but it makes precise screen localization a part of every action. Hybrid-side testing combines actual browser interaction with access to structured browser observations. That is why the paper uses it as the primary setting. A model can observe the page visually and use structured information to check an interpretation. The starting document gives context about the features and interaction surface. The model still has to decide which behavior deserves attention and when it has enough evidence to report a defect. Speaker 3 will now explain how CATJudge provides this environment.

## Slide 5 · CATJudge runtime

**Speaker 3 · 6:05–7:30**

The figure shows CATJudge at the system level. The application runs on a remote test service, separate from the model client. The browser and desktop tools share a virtual display, so both observe the same rendered application. One interface provides browser automation through Playwright. The other represents desktop-level interaction through PyAutoGUI. For the main evaluation, the authors use Playwright script execution as the GUI interface. The system also makes accessibility information available on request. Observations include textual results and screenshots, which can provide complementary evidence. For example, a browser action may complete successfully while the screenshot reveals that the resulting interface is visually broken. Conversely, structured feedback may help clarify which element changed. The shared runtime makes comparisons possible without replacing the application or changing what the browser renders.

## Slide 6 · A test episode under partial observation

**Speaker 3 · 7:30–9:05**

The paper formalizes the task as a partially observable decision process. The model cannot see the complete application state or its unknown defects. It sees the evidence made available through the tools and updates its understanding as the episode proceeds. An early observation can suggest a hypothesis, but a later observation may show that the initial interpretation was wrong. The scoring rule provides feedback only at the end, using the reported defects and the reference annotations. During the episode there is no signal telling the model which finding is correct or which part of the application still needs attention. This makes the task a test of both observation and judgment across multiple turns. The framework can collect evidence, but the model determines what that evidence means. Speaker 4 will explain what the benchmark contains and how the researchers turn reports into scores.

## Slide 7 · CATTest benchmark construction

**Speaker 4 · 9:05–10:40**

CATTest contains one hundred and two web applications in nine categories. The applications were generated from demanding prompts, with the aim of obtaining projects that run and look plausible while still containing naturally occurring functional defects. The authors did not manually inject those defects. Building the reference set required human testing, model-assisted review, and repeated verification. Initial observations were checked, additional candidate findings were pooled, and duplicates or false positives were removed. The final set contains one hundred and ninety annotated defects. Roughly three quarters of the projects contain at least one. This construction matters because the benchmark is intended to distinguish exploratory testing ability. A dataset consisting mostly of apps that fail immediately would tell us relatively little about the ability to investigate interactive behavior. The reference set is carefully checked, though its completeness remains a limitation.

## Slide 8 · How CATTest scores a report

**Speaker 4 · 10:40–12:15**

The paper reports two levels of measurement. At project level, the positive class is NOT PASS. Recall here asks how often a project with an annotated defect is flagged. At defect level, R-score asks how many reference defects the model identifies, and P-score asks how many of its reports match the reference set. A match can involve the same visible behavior or a direct causal relationship. The wording does not have to be identical. The authors compute defect-level scores per project and aggregate them on a zero-to-one-hundred scale, with special handling for empty bug sets. As an illustration, suppose a project has four annotated defects. If a model correctly reports one and makes one additional unmatched report, its per-project recall is one quarter and its precision is one half. The project verdict can still be correct. Speaker 5 will now show how large this difference is in the actual results.

## Slide 9 · The strongest R-score was 42.57

**Speaker 5 · 12:15–13:35**

The headline result is that all evaluated models scored below forty-three on the main defect-recall metric. Claude Opus 4.7 led on R-score at forty-two point five seven. Gemini 3.1 Pro led on P-score at forty-eight point five six. These are aggregate scores across projects, so we should read them as benchmark summaries rather than fractions of a single pooled defect list. The leading models therefore leave meaningful room for improvement on both identifying defects and reporting them accurately. It is useful to note that the best recall and best precision come from different models. Selecting a model for a given testing role could depend on the relative cost of missed defects and the effort required to review false alarms. The next slide shows why the project-level numbers alone would give a much more optimistic picture.

## Slide 10 · Project recall can hide missed defects

**Speaker 5 · 13:35–14:50**

Claude Sonnet 4.6 reaches almost ninety-nine on project-level recall. Its R-score is below thirty-eight. GPT-5.4 is another striking example. It reaches ninety-three point six seven on project-level recall and only seventeen point five eight on R-score. Think about a human reviewer who receives a warning that an application should be rejected. That warning may help triage the application. To correct the problems, however, the reviewer still needs to know which behaviors failed. The two measurements therefore correspond to different practical jobs. A team may use a coarse filter to decide which projects need closer review. A team that wants actionable feedback on individual defects needs the finer-grained measurement. This explains why the authors treat R-score as the main benchmark metric even though they also report familiar classification scores.

## Slide 11 · Hybrid-side testing led the comparison

**Speaker 5 · 14:50–16:20**

The authors compare the three testing perspectives using Claude Opus 4.7. Hybrid-side testing leads on both defect-level measures. User-side testing has lower recall and precision, which the paper links to the difficulty of locating elements on the screen. Static developer-side review retains some recall, but precision drops to ten point six. That pattern is consistent with the model identifying plausible code problems that do not produce the reported behavior in practice. The tool comparison also shows that the interface affects how the model works. In the core configuration, script calls account for most interactions. When atomic browser operations are added, the distribution changes and the total number of calls rises. Those findings apply to the tested configurations and model. They reinforce the importance of browser feedback when evaluating a reported defect. Speaker 6 will close with examples of failure and the limits of the study.

## Slide 12 · Three ways a test can fail

**Speaker 6 · 16:20–17:45**

The case studies help explain the scores. In one example, a countdown display presents an abnormal number of digit fragments. The model attributes the observation to an animation in progress and issues a passing verdict. The authors classify this as a visual reasoning failure because the explanation prevented the model from taking the evidence seriously. Another example illustrates coverage. A model investigated several behaviors in a diagram editor but missed the interaction states that exposed most of the annotated defects. The third example goes in the other direction. On an e-commerce demo with no annotated defects, the model assumed requirements that the project had never specified, then reported deviations from those assumptions. These cases point to different capabilities: checking whether an observation persists, covering meaningful states, and grounding expectations in the available specification. Improving only the ability to operate a browser would leave all three challenges partly unresolved.

## Slide 13 · Scope and limitations

**Speaker 6 · 17:45–18:55**

The results should be read within the scope of the benchmark. The reference set may be incomplete. A report with no match is treated as unmatched by the metric, even though additional genuine defects could exist. The benchmark also targets functional correctness, including interaction, layout, rendering, and performance. It does not evaluate accessibility or broader judgments about user experience and visual style. Finally, the applications were produced using one generation setup. That choice helps the researchers collect subtle defects from applications that can actually run, but it limits what we can infer about defects from other coding agents or in human-maintained production projects. A separate question for future evaluation is whether the same model ranking would hold when those sources and application types change.

## Slide 14 · What the results support

**Speaker 6 · 18:55–20:00**

To close, this paper gives us a way to evaluate autonomous exploratory testing on AI-generated web applications. CAT defines the task, CATJudge runs it, and CATTest makes outcomes comparable. The central result is the gap between recognizing that an application is defective and identifying the individual behaviors that fail. We would therefore read a high project-level score as evidence for triage. For unattended QA, the model would also need much stronger evidence at the defect level. One question for discussion is what to prioritize first if the aim is to improve that evidence: more thorough interaction coverage, better interpretation of visual feedback, or stricter grounding in the specification. Which of those would make the biggest difference in the examples we saw? Thank you for listening. We are happy to take questions.
