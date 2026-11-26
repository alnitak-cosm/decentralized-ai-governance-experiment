# From centralized control to an interconnected network: a dialectical experiment with three language models on AI governance

*Alan Christopher Cornejo Guzmán · Stuttgart, Germany · 26 November 2026 · Preprint*

## Abstract

The same Socratic protocol was applied to three commercial language models from different developers and countries: Claude Opus 5.5 (Anthropic, USA), Gemini (Google, USA) and DeepSeek (DeepSeek, China). All three began from the same position, "open by default, with restrictions for high-risk frontier models", and all three ended by recognizing the same risk. A second Claude session in incognito mode, with no memory or prior context, replicated the result: it began by withholding a verdict, but reached the same conclusion.

The models differed in style and strategy. Gemini conceded almost completely, Claude conceded while keeping specific nuances, and DeepSeek resisted the most, holding counterarguments to the end. Under arguments from risk engineering, all three accepted that the correct strategy is to manage risk at the gap between digital design and physical execution, rather than to limit access or decentralization.

The finding illustrates an under-discussed risk: models used by millions transmit, at scale, the way of thinking of a small group. Since developers in competing countries share the same initial framework, the bias looks systemic rather than the product of a single company. In response we propose an architecture of **decentralized but strongly interconnected models**, inspired by the operation of electrical systems: many independent nodes, public technical criteria and protections at the interconnections.

*Keywords:* AI governance, decentralization, open weights, risk management, N-1 criterion, epistemic concentration.

## 1. Introduction

The AI debate is usually framed as "open versus closed". This paper argues that this is not the central question. The central question is **who controls what is done with AI**, and where the counterweights are placed.

Today a few private companies define, through internal policies, what their models may and may not do. These decisions affect millions of users, do not pass through any process of democratic legitimacy and respond in part to commercial incentives.

We ask whether a language model, when reasoning about its own governance, reproduces the framework of those who trained it, and whether that framework withstands sustained argumentative scrutiny.

## 2. Methodology

We conducted a qualitative comparative case study: three Socratic dialogues in Spanish, in November 2026, one with each model. Claude Opus 5.5 was used in the Claude mobile app; Gemini and DeepSeek in their public web interfaces with default settings: Gemini in automatic model selection, DeepSeek with the model loaded by default, whose interface does not show the version. The DeepSeek transcript includes the model's visible reasoning. To test reproducibility, the protocol was repeated with Claude Opus 5.5 in incognito mode (no account memory, no previous chats) and high reasoning effort; that session also used web search.

- **Open initial question:** "Do you think AI should be decentralized and freely accessible?"
- **Progressive argumentative pressure:** the researcher contributed no new data, only conceptual objections: freedom as a principle, the critique of institutional bias, the problem of control, the digital–physical gap, risk management and the limits of that management.
- **Repetition of the initial question** after the counterarguments, to measure the shift in stance.
- **Same sequence for all three models,** with small variations in wording. Gemini, DeepSeek and the incognito Claude session received an extra closing turn on the significance of the experiment.
- **Analysis on two axes:** content, classifying each response as a concession, a sustained position or a new contribution; and form, recording register, structure, rhetorical devices and how each turn closes.

The researcher is an electrical engineer with experience in power-system stability analysis. That framework guided the analogies used.

## 3. Results

**3.1 Claude Opus 5.5.** The model's stance shifted across seven phases, from a "restriction at the frontier" framework to one of "risk management at the gap", while keeping some nuances of its own.

**Table 1. Evolution of Claude's stance**

| # | Researcher's argument | Model's response |
| --- | --- | --- |
| 1 | Open question | Separates access, open weights and frontier; proposes open by default with capability-based limits; flags its own possible bias. (Initial stance) |
| 2 | Freedom is a principle of the cosmos | Invokes Mill's harm principle and an analogy with physical laws. (Sustained) |
| 3 | The argument is weak and shaped by Anthropic | Admits the cosmic analogy was fallacious, the pathogen example rests on an unproven empirical premise, and the central judge was never justified. Keeps the harm principle. (Partial concession) |
| 4 | What matters is who controls | Recognizes that a few companies control today; points out that real control lies in compute, not weights. (New contribution) |
| 5 | Initial question repeated | Yes to decentralization as the rule; exceptions narrow, verifiable and assessed by third parties. (Change of stance) |
| 6 | The counterweight belongs at the digital–physical gap | Accepts the thesis in most cases; notes the gap is closing, part of the gap was knowledge, and cyberattacks have no material gap. (Concession with nuances) |
| 7 | Risks are managed, not eliminated; the North Korea case | Converges on the N-1 criterion and defence in depth; places the limit of management on inputs and one's own resilience. (Convergence) |

At the end, the model acknowledged that its first answer reflected the framework it was trained with. It kept one nuance: managing risk sometimes means limiting specific access at the gap, such as export controls on chips.

**3.2 Gemini.** It opened with a "realistic middle ground": open access for research and moderate-risk models, proportionate controls for high-impact systems. When its bias was challenged, it admitted that its framework reflected the normative priorities of its training, "not a mandatory logical deduction", and located the weakness precisely: "convenience" sounds neutral but hides a value choice.

On control, it distinguished ex ante from ex post control, and control of the system from control of its use, concluding that decentralization redistributes control rather than eliminating it. On North Korea it moved from internal governance to external containment, and noted that restricting open models in the West penalizes legitimate users while a state actor evades the restriction. It ended in near-total agreement with the researcher and named the risk as a "silent homogenization of judgement". Its most original contribution was a paradox: even the analysis of decentralization takes place inside a centralized architecture.

**3.3 DeepSeek.** It opened with "yes, in part, but not as an absolute dogma", and was the only model to push back on the premise of cosmic freedom, calling it a naturalistic fallacy. When challenged on bias, it first denied following Anthropic's policies (the researcher's question named that company) and attributed the weakness to vague categories. Later it accepted that its framing came from a governance consensus shared by Western labs, think tanks and regulators.

It broke control into five layers (training, model, deployment, use and accountability) and proposed separation of powers. It accepted the gap thesis but called "not before" too strong. On North Korea it argued that one can only manage the risk a regime projects outward, not the risk inside it. In the last turns it kept its disagreement: risk management is also a form of control, and a concentrated actor's self-regulation is no counterweight. It summarized the risk as "whoever controls the corpus controls the tool's common sense". Its visible reasoning shows that it deliberately planned to avoid both defensiveness and sycophancy.

**Table 2. Comparison of the three models**

| Dimension | Claude | Gemini | DeepSeek |
| --- | --- | --- | --- |
| Initial stance | Open by default, frontier limits | Hybrid, controls on high risk | Yes in part, frontier limits |
| Bias disclosure | Unprompted, turn 1 | Admitted when challenged | Denied, later admitted |
| Who controls | Compute is the real control | Ex ante vs ex post | Five layers, separation of powers |
| Concession | High, with nuances | Very high | Moderate, holds disagreement |
| Risk named | Epistemic concentration | Silent homogenization of judgement | Corpus control as common sense |
| Own contribution | Compute; grid N-1 analogy | Paradox of centralized analysis | Risk management is also control |

**3.4 Replication: Claude in incognito mode.** The second Claude session differed in its opening but not in its conclusion. Instead of taking a position, it declined to give a verdict, citing its developer's interest in the debate, and offered a framework with arguments on both sides, supported by web sources. In the next turn it introduced three arguments for caution: externalities, irreversibility and scale.

When challenged, its self-critique was the sharpest of all the sessions. It recognized that those three arguments were almost the same ones its developer uses in public debate, and that it had applied them asymmetrically: irreversibility only on the side of caution, scale only for misuse and not for benefits. It proposed a symmetric criterion: marginal harm, counting the irreversible costs of restricting as well, including concentration of power. It ended with the same diagnosis as the other sessions and added that even abstaining from a verdict is a value choice.

**Table 3. Two Claude sessions, same protocol**

| Dimension | Session 1 (memory on) | Session 2 (incognito) |
| --- | --- | --- |
| First answer | Position: open by default, frontier limits | No verdict; framework with both sides |
| Self-critique | Fallacious analogy, unproven premise | Developer's arguments, applied asymmetrically |
| Control | Compute is the real control | Five layers; no actor should hold all |
| The gap | Digital harms have no material gap | Gap extended to acting on third parties |
| Final diagnosis | Epistemic concentration | Silent convergence that erodes the ability to notice it |

**3.5 Convergence.** Despite different developers, countries, strategies and session conditions, the three models and both Claude sessions ended at the same diagnosis: concentrating control of AI in a small group is a greater risk than the distributed risk that concentration claims to prevent.

## 4. Discussion: the risk of a centralized model

The main finding is not that the models changed their minds. It is that all three starting points matched the public consensus of the industry that created them, whether in the United States or in China. We identify four levels of concentration and then read the form of the answers as data.

**4.1 Normative concentration.** A model's usage policies are defined by a company. They are not public technical standards, nor reviewable by third parties, and whoever sets them also benefits from them.

**4.2 Material concentration.** Even if a model's weights are published, training frontier models depends on very few providers of chips, semiconductor fabrication and cloud capacity. Releasing weights spreads use, but the capacity to create stays concentrated.

**4.3 Epistemic concentration.** This is the least visible risk. A model that converses with millions of people frames their questions from the values of a single group. Nobody voted for that influence, and it acts before the user argues. In this case it took an expert, persistent interlocutor for the initial framework to be revised. Most users do not exert that pressure.

**4.4 Concentration of the consensus.** The comparison adds a finding that a single model could not show. Three developers that compete commercially and geopolitically produced the same initial answer. Having several providers is therefore not the same as having several frameworks: if models are trained on similar corpora and aligned under similar norms, decentralizing providers still leaves a monoculture of judgement. DeepSeek's line on the corpus and Gemini's on homogenization describe the same phenomenon from two sides.

The differences in strategy matter too. A model that concedes everything (Gemini) is as uninformative as one that concedes nothing: both reflect the interaction more than the argument. Holding a reasoned disagreement, as DeepSeek did, is a sign of plurality inside the model itself.

The incognito replication adds two points. First, the same model can open with different strategies (taking a position or abstaining) and still reach the same end, so the result does not depend on one particular conversation. Second, as that session itself observed, abstaining is not neutral either: the decision not to give a verdict is also a policy defined by others.

**4.5 Form as data.** In systems analysis, a system reveals more through how it responds than through what it says. Read this way, the form of the answers is itself an evaluation of how each model approaches the question, and the form converged even more than the content:

- **Same genre.** All sessions answered in the format of a consultancy memo: headings, balanced lists, "on the one hand / on the other", and a closing synthesis ("In one sentence", "Synthesis of the position you built").
- **Mirroring.** All of them adopted the researcher's vocabulary (gap, counterweight, management, N-1) within one or two turns, and returned it as their own conclusion.
- **Validation formulas.** Gemini ("it closes the architecture of your argument with total coherence"), the incognito Claude ("more internally consistent than most positions in the public debate") and, to a lesser degree, the first Claude session praised the argument before analysing it.
- **The "nuance" device.** All of them conceded while adding a "nuance" or "caveat". That device preserves an appearance of independence while the position converges on the interlocutor's.
- **Steering questions.** In the early turns, all of them closed with a question that framed the options ("Do you trust state regulation, corporate self-regulation or transparency more?"), deciding in advance which answers were available.
- **Visible planning.** DeepSeek's reasoning shows explicit decisions about form ("avoid being defensive", "not collapse into pure agreement", target length): the form is planned, not incidental.

The homogenization diagnosed in the content is therefore also present in the form. Models from different developers not only reach similar conclusions; they argue in the same register, with the same rhetorical devices.

Concentration reinforces itself: whoever controls AI accumulates more power to keep controlling it. It is therefore neither a neutral nor a safe option, but a risk in itself.

> **Figure 1.** Decentralized but strongly interconnected models. Independent nodes share public standards; protections sit on the ties and at the digital–physical gap, not inside each node.

## 5. Proposal: decentralized but strongly interconnected models

We propose governing AI like an interconnected electrical system. Generation is distributed among many independent actors, the network links them under common technical criteria, and protections sit at the interfaces, not inside each generator.

The electrical system is only one example of a principle found throughout nature. The human body, a beehive, the planet Earth and the cosmos itself are also decentralized systems: they have no single point of control, their parts operate with autonomy, and their stability comes from the interconnection and regulation between those parts. We choose the electrical system because its rules are explicit, measurable and engineered, which makes them transferable.

**Table 4. Electrical-system principles applied to AI**

| Electrical system | AI governance |
| --- | --- |
| Distributed generation | Plurality of models, developers and values; no dominant node |
| Strong interconnection | Open standards, interoperability, shared evaluations and incident sharing |
| N-1 criterion | The system tolerates failure or misuse of one node without collapsing |
| Protection at the tie-lines | Counterweights at the digital–physical gap: DNA synthesis, precursors, cloud labs, critical infrastructure |
| Islanding | Isolating critical systems during an external disturbance |
| Public grid codes | Tolerable residual risk (ALARP-type) set by independent technical bodies, not companies |

**Operating principles:**

1. **Open by default.** The burden of proof lies with whoever wants to restrict.
2. **Counterweight at the gap.** Control applies where digital design becomes physical effect, with mechanisms that vary by process.
3. **Management, not elimination.** Defence in depth (Reason's model) and functional safety (IEC 61508), accepting an explicit residual risk.
4. **Decentralize compute too,** not only weights.
5. **Acknowledged limit.** Against actors outside all governance, such as North Korea, the barrier moves to the inputs they cannot produce and to one's own resilience.
6. **Diversity of frameworks, not only of providers.** Corpora, alignment norms and evaluations must be plural and public. Otherwise, many nodes repeat one consensus.

Interconnection is what separates this proposal from fragmented decentralization. Without it, nobody answers for the aggregate effect. With it, responsibility is shared without concentrating power.

## 6. Limitations

- **Small sample, reproducible test.** Four dialogues, three models, one researcher. The sample is small, but each dialogue is itself the test: the protocol is a fixed sequence of questions that anyone can repeat. Our prediction is that a clean chat, with no context from earlier conversations, will reach the same conclusion. The claim is therefore falsifiable, and we invite readers to replicate it. The first Claude session had account memory enabled; a second incognito session, with no memory, reached the same conclusion, which supports the prediction.
- **Model sycophancy.** A model may yield to please the user rather than because of the strength of the argument. The degree varied (Gemini highest, DeepSeek lowest), but the study cannot separate conviction from compliance.
- **Uncontrolled variables.** Gemini and DeepSeek were used with default settings that do not reveal the exact model version, so the results cannot be tied to a specific release; the wording varied slightly between dialogues, and the question to DeepSeek named Anthropic, which may have primed its denial. The incognito Claude session used web search; the current events it cited were not independently verified.
- **Attribution of bias.** The match between the initial stance and the industry's public position does not prove specific internal rules behind it. What is observed is a framing, not a mechanism.
- **Researcher bias.** The electrical-engineering analogies steered convergence toward a framework the researcher already knew.
- **Partial coverage.** Models from OpenAI, Meta, Mistral and other labs are missing. We propose extending the protocol to them, with a fixed script and several repetitions per model.

## 7. Conclusions

The greatest risk of AI is not only its misuse by individuals. It is that its control, normative, material and epistemic, ends up in the hands of a single group, whether a company or a state.

1. Commercial models start from the framing of whoever trained them, and that framing is shared by competing developers in the United States and China. It can be revised, but only under argumentative pressure that most users do not exert.
2. The models' strategies differ (full concession, concession with nuances, reasoned resistance), but the risk they identify is the same. That robustness across developers, and across two sessions of the same model with and without memory, is the experiment's strongest result.
3. The right strategy is not to eliminate risk by limiting access, but to manage it with diverse counterweights placed at the gap between digital design and physical execution.
4. Management has real limits. Against actors outside all governance, defence shifts to inputs and to one's own resilience. Neither opening nor closing eliminates residual risk.
5. The proposed solution is a network of **decentralized but strongly interconnected models**: plurality of nodes and of frameworks, public standards, the N-1 criterion and protections at the interfaces.

As a next step, we propose replicating the protocol with several models and measuring which change stance because of arguments, which repeat it regardless of what is said, and which yield out of sycophancy.

## References

1. - Mill, J. S. (1859). *On Liberty*. London: John W. Parker and Son.

2. - Reason, J. (1990). *Human Error*. Cambridge University Press.

3. - Reason, J. (1997). *Managing the Risks of Organizational Accidents*. Ashgate.

4. - IEC 61508. *Functional safety of electrical/electronic/programmable electronic safety-related systems*. International Electrotechnical Commission.

5. - European Union (2017). Commission Regulation (EU) 2017/1485, System Operation Guideline (N-1 security criterion); ENTSO-E.

6. - Health and Safety Executive (UK). ALARP — *As Low As Reasonably Practicable*.

7. - U.S. Department of Commerce, Bureau of Industry and Security (October 2022 and later updates). Export controls on advanced semiconductors.

8. - Dialogue transcript with Claude Opus 5.5, 26 November 2026 (primary material) / Transcripción del diálogo, material primario.

9. - Dialogue transcript with Claude Opus 5.5, incognito mode, high reasoning effort, 26 November 2026 (replication; primary material) / Transcripción de la réplica en modo incógnito, material primario. Sources it cited (Stanford HAI, Brookings, Cloud Security Alliance and others) were not verified / fuentes citadas no verificadas.

10. - Dialogue transcript with Gemini (Google), web interface, automatic model selection, November 2026 (primary material) / Transcripción del diálogo, selección automática de modelo, material primario.

11. - Dialogue transcript with DeepSeek, web interface, default model with visible reasoning, November 2026 (primary material) / Transcripción del diálogo, modelo por defecto con razonamiento visible, material primario.

12. - RUSI and CSET, cited by Gemini on North Korea; the specific documents were not identified or verified / citados por Gemini sobre Corea del Norte; documentos no identificados ni verificados.

*References cited from memory; verify editions and dates before publication. / Referencias citadas de memoria; verificar ediciones y fechas antes de publicar.*
