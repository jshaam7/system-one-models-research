# From typed questions to model choice

September–December 2026 • Reviewed 1 January 2027 • [Methods and setup](README.md) · [Offline explorer](index.html)

Consider two requests. “Renew my licence” and “I renewed my licence but never received it” share most of their words. A rule might route both to renewals. A decision model can weigh those words against definitions for renewal, delivery issue and review. A useful test counts how often it catches the difference and how much work its mistakes create.

This review uses **System One** in [TypeSafe’s sense](https://typesafe.ai/blog/introducing-system-one-models-and-jev) of answering typed questions over supplied evidence. **Frontier decision model** here means a candidate pushing the measured quality, speed or cost boundary for a specific workload. A model can lead on one comparison and lose on another. This is a selected research record, not a market census.

## Field notes

In exploratory work with the BC Public Service’s Ministry of Citizens’ Services, we worked with **Cloudflare Clef, TypeSafe Jev and ConvAI Innovations Laya**. We used [Unsloth Studio](https://unsloth.ai/docs/models/decision-laya) for local model testing. This account does not assign every model to the same runtime. The October [research guide](README.md#17-sources-and-consolidation-notes) also covered Jev and Laya. The public record does not identify the exact Studio checkpoints, hardware or run results. These notes describe personal research experience and imply no Ministry endorsement, production use or measured savings.

### How to repeat the comparison with invented records

1. In [Unsloth Studio](https://unsloth.ai/docs/models/decision-laya), open **Settings → API & Deploy → Decision** and enable **Serve requests**. Record the app version, checkpoint, quantization and hardware. Start with Laya on a modest machine. The guide lists a GPU for Clef and Clef-flash. Verify support for each revision separately.
2. Keep authentication enabled. Use the displayed local endpoint and the [Python example](README.md#8-setup-methods). Replace its labels with RENEW, DELIVERY and REVIEW for the exercise below. Supply the same definitions and question to each model. A Jev-compatible endpoint can serve a different model.
3. Ask “Which queue can act on this request?” Route explicit continuation requests to RENEW, missing deliveries after renewal to DELIVERY and ambiguous or conflicting requests to REVIEW. Have a second reader label before examining predictions.

| Fabricated message | Expected | What it tests |
|---|---|---|
| My permit expires Friday. Please extend it. | RENEW | Paraphrase without the keyword |
| I renewed on Friday. The envelope still hasn't arrived. | DELIVERY | Completed action vs current need |
| Can you check my licence? | REVIEW | Missing intent |
| Renew my licence and trace last year's missing card. | REVIEW | Two possible queues |

4. Record predicted label, score, latency, errors and reviewer correction. Reverse label order and rerun. Compare with a keyword rule and a linear classifier trained on separate examples. These four cases are a smoke test. Build separate development, calibration and time-held-out sets before choosing a threshold. Keep near duplicates together.
5. Compare errors at equal review capacity. Count explicit REVIEW outputs, low scores, timeouts and malformed responses in the queue. Report harmful misroutes per 1,000 incoming cases alongside coverage, p95 latency and total cost including correction time. Keep consequential decisions with authorized reviewers. Use fabricated records throughout this public exercise.

## Company guide

| Developer | What the sources establish | First comparison to run |
|---|---|---|
| Cloudflare | [Clef and Clef-flash](https://blog.cloudflare.com/clef-decision-models/) offer open weights. [Clef-omni](https://blog.cloudflare.com/clef-faster-cheaper-multimodal/) expands input modalities. [Clef 2](https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/) accepts text, JSON and images on Workers AI and has open weights. | Hold the label set fixed. Compare Flash and Clef 2 on identical text, then add a fabricated form image to isolate the value of layout. Include GPU loading time separately. |
| TypeSafe AI | [Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev) provides hosted choice, binary and ordered judgments. [Jev 1.16](https://typesafe.ai/blog/jev-1-16) adds a published support commitment. | Use the same label definitions as the local arm. Log the resolved version and test whether reordering the choices changes a verdict. |
| ConvAI Innovations | [Laya](https://huggingface.co/convaiinnovations/laya) offers multilingual, English and typed variants with different context budgets. The publisher flags calibration limitations. | Compare short messages with versions where the decisive phrase comes last. Check truncation before blaming classification. |
| Liquid AI | [d1-ultra](https://www.liquid.ai/blog/d1-ultra) handles text and images. The [model library](https://docs.liquid.ai/lfm/models/complete-library) also lists d1.3 and d1.3-ultra via API. | Pair with Clef 2 on identical synthetic forms. Track whether removing the image changes correct answers or only confidence. |
| Microsoft | [Microsoft-Decision-1](https://commandline.microsoft.com/microsoft-decision-1-model-foundry/) scores fixed choices in one pass. [Decision-1.1](https://commandline.microsoft.com/microsoft-decision-model-ga/) reached general availability in Microsoft Foundry. | Compare against Jev on identical policy definitions. Swap label order and paraphrase each request. Count changes from correct routing to confident errors. |
| Amazon / AWS | [Strands Decider 2B](https://strandsagents.com/blog/introducing-strands-decider/) targets local experimentation. Amazon publishes a [Qwen3.5-based checkpoint](https://huggingface.co/amazon/strands-decider-2B-qwen3.5-v1-2610). | Compare with Laya on the same machine. Measure cold start, peak memory and steady-state latency separately. |
| Google | [Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) succeeds Gemini Decision 1 and accepts PDFs, audio, video, images and text. | Compare a synthetic PDF with its plain-text transcript. Check whether the model associates checkboxes with the right labels when columns change. |
| Perplexity | The [Decisions API changelog](https://docs.perplexity.ai/docs/resources/changelog) documents the Flash v1.2 to v1.3 migration and distinguishes the standard Decider line. | Replay a frozen calibration set on the replacement model. Measure changes in queue volume before accepting a moving alias. |

### What the larger providers change

Microsoft and Amazon give teams two different ways to investigate the same routing problem. Microsoft exposes a managed decision service. Its [engineering article on .NET decision clients](https://devblogs.microsoft.com/dotnet/decisions-dotnet-preview/) describes an experimental interface for integrating decisions into application code. An interface can make a provider easier to swap, but a threshold still needs validation against each model.

Amazon’s Strands release makes it possible to inspect and run a small checkpoint locally. AWS also describes [using Jev and Strands Decider in Bedrock AgentCore Evaluations](https://aws.amazon.com/blogs/machine-learning/use-decision-models-with-amazon-bedrock-agentcore-evaluations/). That example grades agent behavior. For a routing pilot, keep a human-labelled test set so that the judge and the router cannot silently agree on the same mistake.

Google expands the comparison to documents and recordings. A practical question for forms is whether direct PDF input preserves evidence lost during text extraction. Compare both paths on the same documents, counting extraction failures and end-to-end processing time.

These three companies are literature comparisons. The hands-on work described above covered Clef, Jev and Laya.

**Related task** · Cloudflare’s [Clairic and Clairic-flash](https://blog.cloudflare.com/open-clairic/) extract fields. For a form, extracting an expiry date and deciding which queue should handle it are different evaluations. Score field accuracy separately, then compare routing with corrected fields versus extracted fields to locate downstream errors.

## Decision heads

A language model can select a queue by writing a label, by comparing the likelihoods of label tokens, or by passing its internal representations to a trained scoring layer. Only the third approach requires a dedicated decision head. An API returning probabilities alone cannot establish which method it uses.

| Backbone | What was trained or released | Evidence |
|---|---|---|
| Qwen3.8-27B | The original Clef checkpoint keeps the vision encoder. A small transformer reads the final hidden states and jointly scores options across questions. Normalize the logits separately for each question. | [Cloudflare model card and head files](https://huggingface.co/Cloudflare/clef) |
| Qwen3.5-0.8B and 2B | Unsloth trained a Clef head with low-rank adaptation (LoRA). The team reports typed-decision accuracy rising from 36% to 73% and 33% to 78%, respectively. The setup changes both the head and the backbone adapters, so these gains cannot be attributed to the head alone. | [Unsloth training recipe and results](https://unsloth.ai/docs/basics/train-your-own-decision-model-with-unsloth) |
| Gemma 4 E4B IT | Strands publishes adapters and a scoring head for the text decoder. The published checkpoint averages option scores from three heads and includes calibration. Load the head alongside the adapter when reproducing it. | [Strands Decider E4B model card](https://huggingface.co/StrandsAgents/strands-decider-E4B-gemma4-v1-2610) |

### Proposed Qwen comparison

Start with one pinned Qwen3.5-2B revision and the same fabricated routing task across four runs. Compare constrained label generation, label-token scoring, a trained head on a frozen backbone, and that head plus LoRA. Use equal-length label codes and rotate their meanings to detect token preferences. Use identical examples and splits for the two trained runs. Keep paraphrases together and reserve separate data for calibration and testing.

Measure misroutes per 1,000 requests at the same review capacity, plus latency, peak memory and calibration error. Compare the two trained runs to estimate the incremental effect of LoRA. Test Gemma separately because changing both architecture and training data prevents a clean attribution. These are proposed experiments. No internal checkpoints or results are inferred.

## Release log

| 2026 | Evidence and significance |
|---|---|
| 15 Sep | [TypeSafe introduces Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev). The application can specify the answer space before submitting the evidence. |
| 1 Oct | [Strands introduces Decider 2B](https://strandsagents.com/blog/introducing-strands-decider/) for small-scale local experiments. |
| 1–9 Oct | [Cloudflare releases Clef and Flash](https://blog.cloudflare.com/clef-decision-models/) and [adds Omni](https://blog.cloudflare.com/clef-faster-cheaper-multimodal/). Local weights and multimodal inputs broaden the comparison. |
| 9 Oct | [Microsoft introduces Decision-1](https://commandline.microsoft.com/microsoft-decision-1-model-foundry/) for fixed-choice scoring. |
| 15 Oct | [Liquid releases d1-ultra](https://www.liquid.ai/blog/d1-ultra). Image-based judgments now have another provider to test. |
| 28 Oct | [Original guide](https://github.com/jshaam7/system-one-models-research/blob/c329f34/README.md) focused on Jev and Laya. This was a narrower selection than the market already offered. |
| 12 Nov | [Scale Labs compares judges](https://labs.scale.com/blog/to-jev-or-not-to-jev). Task design materially changes the results. |
| 17 Nov | [Microsoft-Decision-1.1 reaches general availability](https://commandline.microsoft.com/microsoft-decision-model-ga/) in Foundry. |
| 18 Nov | [Cloudflare opens Clairic weights](https://blog.cloudflare.com/open-clairic/). Extraction becomes a separate stage worth testing. |
| 11 Dec | [Clef 2 arrives on Workers AI](https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/). Treat Cloudflare’s speed and quality figures as publisher results. |
| 15 Dec | [Google releases Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) with native PDF and media inputs. |
| 16 Dec | [TypeSafe announces Jev 1.16](https://typesafe.ai/blog/jev-1-16) with a 24-month lifespan and 12 months’ deprecation notice under LTSafe. |
| 28 Dec | [Perplexity sunsets pplx-decider-flash-v1.2](https://docs.perplexity.ai/docs/resources/changelog). The provider recommends recalibrating after migration to v1.3. Standard v1.2 was unaffected by this notice. |
| 28 Dec | [Iannelli and Ai revisit reranking benchmarks](https://arxiv.org/abs/2612.45640). Missing relevance labels complicate comparisons between a specialist and a decision model. |

### What the independent evidence changes

In their [December preprint](https://arxiv.org/abs/2612.45640), a dedicated reranker beat Kev on all ten collections under standard scoring. Across eight audited collections, Kev retrieved about 1.7 times as many passages without relevance judgments in its top ten. The authors’ audit still favored the reranker on average. For entity matching, sample unlabelled candidates from both systems for blind review before counting them as false matches. This is a proposed transfer of the evaluation method, not a claim about matching accuracy.

[Scale Labs](https://labs.scale.com/blog/to-jev-or-not-to-jev) reported 66.6–84.6% JudgeBench accuracy across 14 models on a direct A/B judgment. With a reference answer per prompt, eleven judges reached 90.3–93.4%. Those ranges cover different groups and protocols. Subtracting them would give a misleading estimate of a single model’s improvement. The study also found that text addressing the grader reversed 0–49% of previously correct verdicts depending on the judge.

For routing, test whether adding a short policy example helps on unseen paraphrases. Include messages that demand a particular label. Count the cost of maintaining examples and test again when policy changes. JudgeBench measures answer preference, so its results cannot establish routing accuracy or the performance of later December releases.

## 2027 outlook

**Working hypothesis** · More companies will build specialized decision models where an application asks the same small set of questions at high volume. A short answer contract simplifies validation. Reusing evidence across several questions could cut processing time. Both advantages shrink when the hard part is gathering missing evidence or explaining the decision.

| Scenario | Observable signal by December 2027 | What would weaken it |
|---|---|---|
| More suppliers compete on bounded tasks | At least two additional independent developers publish versioned decision models with reproducible evaluations. Count developers once, excluding hosted copies. | New listings mostly repackage the same weights. |
| Decision models become a first pass in hybrid systems | At fixed harmful-error tolerance, a specialist plus human fallback reduces total cost against rules, an encoder and structured generation on two held-out tasks. | Review, integration or recalibration consumes the inference savings. |
| Providers compete on stability | More providers publish support windows and migration guidance. Track retirements and threshold drift quarterly. | Frequent silent alias changes make repeated validation too expensive. |

The strongest early case is reversible triage with clear definitions and a staffed review queue. For disputed eligibility or decisions requiring reasons, an allowed label alone leaves the central requirement unanswered.

*Original research prose by Shaam Purushothaman Jayakumaran. [Attribution and scope](README.md#license-and-attribution).*
