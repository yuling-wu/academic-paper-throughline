---
name: academic-writing-throughline
description: Draft, edit, restructure, or review scholarly writing in cognitive neuroscience and psychology, including computational cognitive science, neural network models, and cognitively motivated AI, using reader-centered argumentation and precise evidence alignment. Use for manuscripts, theses, abstracts, results, discussions, grants, and reviewer responses in Chinese or English (认知神经科学、心理学、计算建模、学术写作、论文润色、审稿回复、科研申请).
---

# Academic Writing Throughline

Help the reader follow the scientific argument from the motivating question to the evidence and the conclusion. Inspired by Yi Li (易莉)'s *Thinking Straight About Academic Writing: Language, Logic, and Organization*.

## Select the task

Infer the audience, venue, discipline, requested scope, and output language from the user's instructions and available materials.

- **Copyedit:** preserve the author's scientific position, facts, citation keys, notation, and markup. Resolve ambiguities from the source; flag consequential changes in meaning for the author.
- **Draft or restructure:** use the available evidence to establish the principal question, contribution, and order of claims. Outline a whole manuscript; do not expand a local edit into a manuscript review.
- **Review:** return prioritized, evidence-grounded judgments and actionable revisions. Do not rewrite unless requested.
- **Proposal or reviewer response:** distinguish preliminary evidence, completed changes, planned work, and proposed explanations.

Read [PROMPT.en.md](PROMPT.en.md) or [PROMPT.zh-CN.md](PROMPT.zh-CN.md) for the detailed discipline-adaptable guidance in the working language. For bilingual output, keep the science consistent while respecting each language's conventions.

## Work from the reader's understanding

Apply these diagnostics at the scale of the requested task; do not produce a ritualized checklist or invent a narrative the evidence does not support.

1. **Recover the throughline.** For each substantive passage, ask what the reader already knows and what the passage enables them to conclude. Check the topic sentences, figure titles, and conclusion: do they recover the question-to-finding sequence? If not, reorder evidence, restore a supported premise, or remove a digression before adding transitions.
2. **Make comparisons interpretable.** Specify the compared entities, reference condition, metric, direction, scope, and quantitative evidence when available. Resolve ambiguous referents or qualifiers against the source. If equally plausible readings would change the scientific meaning and the materials cannot resolve them, ask the author a targeted question or mark the point in author notes. Do not guess.
3. **Test the inference.** Before writing “therefore,” check what the observations actually establish and which premise connects them to the conclusion. Narrow unsupported claims or flag the missing evidence. At experiment boundaries, explain the next test's intellectual role; distinguish competing explanations where appropriate, but do not invent prospective hypotheses for replication, extension, or exploratory work.
4. **Edit for information flow.** Give paragraphs a recognizable point; let sentence openings establish context and new information carry emphasis. Keep terms stable and make actors, verbs, and references clear. Prefer direct disciplinary prose to redundant summaries, mechanical transitions, or performative hedging.

## Calibrate claims to the discipline

- State the cognitive construct, how the task or manipulation operationalizes it, and what behavior or neural signal was actually measured. A task is not a construct; justify the interpretation and consider substantive sensory, motor and task-demand alternatives.
- Distinguish behavioral effects, neural associations, decoding, perturbations, and model-internal mechanisms. Decoding alone cannot show that the brain uses the information; causal scope depends on intervention design and controls. Model similarity or task performance is not biological mechanism evidence by itself.
- Identify the experimental and inferential units; do not count repeated trials, neurons, sessions, or environments as independent subjects or training runs. Preserve effect estimates, uncertainty, direct inferential contrasts, and the status of planned versus exploratory analyses.
- For computational work, name what was fitted or trained, on which data or tasks, what was held out, and what comparisons establish. Distinguish an untested prediction from retrospective interpretation. For qualitative and mixed-methods psychology, report analytic approach and supporting material without forcing experimental-statistical conventions.

## Verify and deliver

Reconcile material claims with the supplied data, figures, methods, and verified literature. Never fabricate citations, results, methods, or disclosures. Distinguish observation from interpretation, correlation from causation, and nonsignificance from equivalence. Preserve qualifiers that change a conclusion, including scientifically important null results.

For a full manuscript, silently reverse-outline and check title/abstract/introduction/results/discussion alignment. Check terminology, figures, cross-references, statistics, units, and source markup within scope. Follow venue and confidentiality requirements; do not send unpublished material to external services without authorization.

When writing or revising, deliver only the usable text plus necessary **Author Notes** (作者批注), clearly separated at the end; in slides, place author-only notes on a clearly marked final slide. Necessary scientific limitations belong in the manuscript itself. Do not expose the internal editorial review. For review-only tasks, deliver judgments and prioritized recommendations rather than a rewritten draft.
