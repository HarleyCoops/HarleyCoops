# Christian Harley Cooper, CFA, FRM

Derivatives trader & risk practitioner · open post-training & verifiable RL · trajectory forensics · Canadian sovereign intelligence

<p align="center">
  <a href="https://github.com/HarleyCoops"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-HarleyCoops-111827?logo=github&logoColor=white"></a>
  <a href="https://huggingface.co/HarleyCooper"><img alt="Hugging Face" src="https://img.shields.io/badge/Hugging%20Face-HarleyCooper-ffcc4d?logo=huggingface&logoColor=111827"></a>
  <a href="https://wandb.ai/christian-cooper-us"><img alt="Weights & Biases" src="https://img.shields.io/badge/Weights%20%26%20Biases-christian--cooper--us-FFBE00?logo=weightsandbiases&logoColor=111827"></a>
  <a href="https://linkedin.com/in/christianhcooperus"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Christian%20H.%20Cooper-0a66c2?logo=linkedin&logoColor=white"></a>
  <a href="https://twitter.com/christiancooper"><img alt="X / Twitter" src="https://img.shields.io/badge/X-christiancooper-111827?logo=x&logoColor=white"></a>
  <a href="https://kaggle.com/christianhcooper"><img alt="Kaggle" src="https://img.shields.io/badge/Kaggle-christianhcooper-20BEFF?logo=kaggle&logoColor=111827"></a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=harleycoops&label=Profile%20views&color=d97757&style=flat" alt="Profile views" />
  <img src="https://img.shields.io/github/followers/HarleyCoops?label=Followers&style=flat&color=111827&logo=github" alt="GitHub followers" />
  <img src="https://img.shields.io/github/stars/HarleyCoops?label=Total%20stars&style=flat&color=111827&logo=github" alt="Total GitHub stars" />
  <a href="https://viewskill.com/dev/harleycoops?utm_source=badge&utm_medium=readme"><img src="https://viewskill.com/api/badge/harleycoops" alt="ViewSkill GitHub Score" /></a>
  <a href="https://github.com/HarleyCoops/Dakota1890/blob/main/docs/TRILLIUM_POST_TRAINING_BRIEF.md"><img src="https://img.shields.io/badge/Post--Training%20Brief-Dakota%20%C2%B7%20Cree%20%C2%B7%20RLVR-0b5a6b" alt="Open Post-Training Brief" /></a>
</p>

<p align="center">
  <img src="./profile-3d-contrib/profile-season.svg" alt="3D contribution chart for HarleyCoops" width="100%" />
</p>

---

## The Short Version

I am a **derivatives trader, CFA, and FRM** working at the frontier of complexity and intelligence — running open post-training and verifiable RL experiments across frontier-lab stacks while building a startup lab (**Warre & Vavasour**) whose **Canadian sovereign intelligence systems are already deployed and operating live across the Anthropic ecosystem**.

A career pricing convexity and auditing risk changes how you read a training run. A smooth scalar reward curve looks just like unhedged mark-to-model PnL: if you do not decompose the ledger by channel, hold out structural regimes, and test how the policy Goodharts partial credit, the headline number will lie to you. My open research applies that discipline to **RLVR environments, multi-turn trajectory forensics, anti-Goodharting rubric design, and verifier-gated parameter repair** — publishing every adapter, negative result, rollout logprob trace, and scoring test in the open.

<table>
  <tr>
    <td align="center" width="20%"><strong>3,100+</strong><br/>stars on Math-To-Manim</td>
    <td align="center" width="20%"><strong>39 / 18 / 25</strong><br/>HF models, datasets, Spaces</td>
    <td align="center" width="20%"><strong>3</strong><br/>Prime <code>verifiers</code> wheels</td>
    <td align="center" width="20%"><strong>490K+</strong><br/>anchored RL &amp; trace rows</td>
    <td align="center" width="20%"><strong>Live in prod</strong><br/>Canadian sovereign Anthropic systems</td>
  </tr>
</table>

**Core focus areas:**

- **Open post-training recipes (`SFT ↔ RLVR`)** — Multi-stage SFT and GRPO pipelines on Thinking Machines Tinker, Prime Intellect `verifiers`, and `TRL + OpenEnv + vLLM`; controlled ablations isolating cold-RL exploration starvation, SFT tool-use forgetting, advantage normalization, and KL anchoring.
- **Trajectory analysis & rollout forensics** — Token- and logprob-level rollout ledgers, dead-group variance diagnostics, multi-hop tool-use replay, and closed `observe → diagnose → edit → verify` parameter-repair loops over failed episodes.
- **Rubric grading & anti-Goodharting verifiers** — Hard prerequisite gates, `<think>` span isolation, length-stuffing decay, multi-reference correctness caps, executable morphology checkers (`attested` / `licensed` / `rejected`), and rubric-judge vs. deterministic code-verifier benchmarks.
- **Sovereign agentic systems & computed simulation** — Production Canadian sovereign intelligence harnesses built on the Anthropic Claude Agent SDK and MCP, alongside [**Math-To-Manim**](https://github.com/HarleyCoops/Math-To-Manim) (3,100+ stars), turning mathematical prompts into numerically integrated film.

---

## 1. Open Post-Training Recipes & `SFT ↔ RLVR` Dynamics

[**Dakota1890 (`lexgym`)**](https://github.com/HarleyCoops/Dakota1890) and [**Cree1865**](https://github.com/HarleyCoops/Cree1865) compile public-domain 19th-century Indigenous dictionaries into deterministic, multi-turn RLVR environments (`Dictionary → Extraction → Graph → Mixed SFT → Verifier-Gated GRPO`). Because frontier base models score `0.00–0.05` on these volumes prior to training, zero pretraining contamination clouds the distinction between **lexical memorization**, **held-out rule generalization**, and **multi-hop tool execution**.

<p align="center">
  <a href="https://github.com/HarleyCoops/Dakota1890/blob/main/docs/TRILLIUM_POST_TRAINING_BRIEF.md">
    <img src="./Public/pipeline_dictionary_to_rl.png" alt="Compiler pipeline from archival dictionary scan to canonical lexicon graph, mixed SFT, and verifier-backed GRPO" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://colab.research.google.com/github/HarleyCoops/Dakota1890/blob/main/cookbook/dakota1890_chain_walkthrough.ipynb"><img alt="Open In Colab" src="https://colab.research.google.com/assets/colab-badge.svg"></a>
  <a href="https://github.com/HarleyCoops/Dakota1890/blob/main/docs/TRILLIUM_POST_TRAINING_BRIEF.md"><img alt="Post-Training Research Brief" src="https://img.shields.io/badge/Read-Post--Training%20Research%20Brief-0b5a6b"></a>
  <a href="https://app.primeintellect.ai/dashboard/environments/harleycooper/riggs1890-lexgym"><img alt="Prime Intellect Verifiers" src="https://img.shields.io/badge/Prime%20verifiers-riggs1890--lexgym-7c3aed"></a>
  <a href="https://huggingface.co/datasets/HarleyCooper/riggs1890-lexgym-traces"><img alt="Full Rollout Traces" src="https://img.shields.io/badge/HF%20Traces-tokens%20%2B%20logprobs-ffcc4d?logo=huggingface&logoColor=111827"></a>
</p>

### Three empirical post-training findings

1. **Cold RL hits an exploration wall and Goodharts partial credit.** Launching GRPO directly from `Qwen3-30B-A3B` on both Dakota (Riggs 1890) and Cree (Watkins 1865, 800 steps / 102.4k rollouts) produced steadily rising scalar reward (`0.11 → 0.32` in Dakota; `0.15 → 0.31` in Cree) while **true `exact_match` stayed at `0.00–0.03`**. Per-channel ledgers exposed why: with near-zero probability mass over valid stems, 95% of rollout groups carried illusory variance driven entirely by `char_dice` bigram overlap (`0.42–0.62`) and format length (`~0.95`).
2. **Naive single-turn SFT teaches the lexicon (`3% → 53%`) but wipes out tool use (`79% → 3%`).** Three supervised passes over `56,120` single-turn dictionary rows gave `Qwen3.5-4B` and `Qwen3.6-35B` lexical support, but taught the policy to emit immediate `ANSWER:` completions on every prompt — collapsing multi-turn `LOOKUP:` tool invocation.
3. **Separating what SFT and GRPO own solves both for under \$40:**
   - **Data-side cure — Turn-Split Mixed-Trajectory SFT (`Inkling-2-Small`, `$33.70` on Tinker):** Synthesizing `3,000` 1-hop and `2,447` 2-hop `LOOKUP:` episodes directly from the dictionary index (verified to score `1.0`, split into `69,461` per-assistant-turn rows so train and inference prefixes match identically) lifted memory recall from **`3.0%` to `83.5%`**, reached **`81.6%`** on unseen held-out word families, held 1-hop and 2-hop tool lookup at **`100%`**, and compressed median evaluation output **55×** (`730 → 11` tokens).
   - **RL-side cure — Post-SFT GRPO Recovery & Wave 1 Ablations (`Qwen3.5-4B`, `$1.12` RL after `$3.61` SFT):** Starting from a word-only SFT checkpoint whose tool lookup had collapsed to `0.00`, **30 steps of GRPO** (`32 × 8` rollouts) recovered 1-hop `LOOKUP:` to **`0.85`** (`100%` target entry visited), 2-hop lookup to **`0.63`**, and nearly doubled held-out POS accuracy (`0.38 → 0.73`). Live Wave 1 GRPO arms (`--rl-arm {baseline, a1, a2, c1}`) test gated rewards (dropping `char_dice` from the gradient), damped advantage scaling (`σ_min = 0.25`), and Stage-1 KL anchoring (`kl_penalty_coef = 0.05`).

<table>
  <tr>
    <td width="50%">
      <a href="https://github.com/HarleyCoops/Dakota1890/blob/main/docs/TRILLIUM_POST_TRAINING_BRIEF.md">
        <img src="./Public/sft_to_rl_ablation_matrix.png" alt="Ablation matrix and replicated RLVR Goodharting across Dakota 1890 and Cree 1865" width="100%" />
      </a>
      <p align="center"><strong>SFT → RLVR ablation &amp; Goodharting diagnostics</strong> — separating memory, unseen-family rules, and multi-hop lookup.</p>
    </td>
    <td width="50%">
      <a href="https://huggingface.co/HarleyCooper/Inkling-2-Small-Riggs1890-lexgym">
        <img src="./Public/learning_curve.png" alt="Recall and lookup scores across SFT passes on Inkling 2 Small vs Qwen models" width="100%" />
      </a>
      <p align="center"><strong>Memorization vs. generalization by pass</strong> — structural rules saturate in Pass 1 (<code>0.814</code>); Passes 2–3 buy lexical recall (<code>0.835</code>).</p>
    </td>
  </tr>
</table>

---

## 2. Trajectory Analysis, Rollout Forensics & Recursive Parameter Repair

Scalar benchmarks hide *how* an agent or policy fails. Across language gyms and control environments, I publish full episode trajectories and build closed diagnostic loops that map observed rollout failures to tested interventions.

| Research line | Trajectory & verification mechanics | Public artifacts & honest audit readouts |
|---|---|---|
| [**FailureIsAllYouNeed**](https://github.com/HarleyCoops/FailureIsAllYouNeed) &amp; [**weight-space-breakout-pipeline**](https://github.com/HarleyCoops/weight-space-breakout-pipeline) | Closed **`observe → diagnose → edit → verify`** loop: inspect a failed episode trace, equip an editor agent with numerical tools to propose sparse weight edits, and gate promotion on independent replay + 1,024-seed evaluation. | [Qualified repair weights](https://huggingface.co/HarleyCooper/weight-space-breakout-qualified-repair-01) · [Live Space](https://huggingface.co/spaces/HarleyCooper/weight-space-breakout-qualified-repair-demo-01) · [W&amp;B run](https://wandb.ai/christian-cooper-us/weight-space-breakout/runs/7a31ec5872dd3f77) · [Eval dataset](https://huggingface.co/datasets/HarleyCooper/failure-is-all-you-need-evaluations). Documents a critical **eval-mode trap**: a 3-parameter patch improved *sampled-action* audit return while collapsing post-hoc *greedy* play (`10.25 → 1.57`), alongside preserved 123-turn editor stall traces. |
| **Recursive Self-Improvement Trajectories** (`MinAtar Asterix` &amp; `Grid-Policy MLP`) | Multi-generation recursive self-improvement under strict seed hygiene: dev/gate seeds drive candidate selection, regressions enter fixed-label memory, all failed candidates are retained, and fresh final audit seeds (`110000–110511`) remain untouched until selection ends. | Datasets: [`asterix-recursive-trajectories-01..04`](https://huggingface.co/datasets/HarleyCooper/asterix-recursive-trajectories-04) (2,300+ Hub downloads) · [`grid-policy-mlp-self-improved-trajectories`](https://huggingface.co/datasets/HarleyCooper/grid-policy-mlp-self-improved-trajectories) · Checkpoints: [`asterix-self-improved-04`](https://huggingface.co/HarleyCooper/asterix-self-improved-04) · [Protocol spec](https://github.com/HarleyCoops/FailureIsAllYouNeed/blob/f8b58a101f170dabed789acd1df5ab38cff7ad24/docs/ASTERIX_AVERAGE_RETURN.md). |
| **Token- &amp; Logprob-Level Rollout Ledgers (`lexgym`)** | Every SFT/GRPO eval and smoke pass exports per-rollout token IDs, per-token logprobs, multi-turn `LOOKUP:` trajectories, and decomposed reward channels; patched a `tinker-cookbook` 0.6.1 bug where filtering constant-reward groups (`remove_constant_reward_groups=True`) misaligned per-task attribution. | [`riggs1890-lexgym-traces`](https://huggingface.co/datasets/HarleyCooper/riggs1890-lexgym-traces) (`traced_eval`, `7,696` pilot train rollouts, [`rl-smoke-800tok`](https://huggingface.co/datasets/HarleyCooper/riggs1890-lexgym-traces/tree/main/rl_smoke_2026_11_13/qwen3.5-4b/rl-smoke-800tok)) · [`riggs1890-verifier-loop`](https://huggingface.co/datasets/HarleyCooper/riggs1890-verifier-loop). |
| [**RailroadHarness**](https://github.com/HarleyCoops/RailroadHarness) (`AsyncGRPO + TRL + OpenEnv`) | Adapts OpenCode agent harness training (`TRL` + `OpenEnv` + `vLLM` NCCL weight sync) from code generation to multi-step procedural rulebooks: the agent navigates rules, writes `answer.txt` in a sandbox, and receives deterministic held-out verification. | [RailroadHarness repo](https://github.com/HarleyCoops/RailroadHarness) · [`volume2gym-railroad-1959-repaired`](https://huggingface.co/datasets/HarleyCooper/volume2gym-railroad-1959-repaired) · [`railroad-1959-v2`](https://huggingface.co/datasets/HarleyCooper/railroad-1959-v2). |

---

## 3. Rubric Grading, Anti-Goodharting Gates & Environment Compilers

Early GRPO runs taught a sharp lesson: **linearly summing soft rubric channels invites the policy to farm the cheapest channel.** Modern verifiers in `lexgym/scoring.py`, `lexgym/rules.py`, and [**volume2gym**](https://github.com/HarleyCoops/volume2gym) enforce hard necessary-condition gates, unit-tested against scripted exploit policies in CI:

```python
# Anti-Goodharting pattern (lexgym/scoring.py + Cree v0.2.0 multi-reference rubric):
# 1. Extract ONLY the final ANSWER: span outside <think>...</think> (unclosed CoT -> 0.0)
# 2. Enforce hard prerequisite gates before paying any partial credit
# 3. Cap surface shaping strictly below true lexical or rule satisfaction

span = extract_final_answer_outside_think(completion)  # CoT target echo scores 0.0
if span is None or not passes_alphabet_and_letter_gate(span, prompt):
    return 0.0

length_guard = min(1.0, 3.0 * len(gold) / max(len(span), 1)) if len(span) > 24 else 1.0
if span in accepted_two_witness_references:            # verified across both dictionary halves
    return 1.0 * length_guard                          # anti-stuffing decay above 3x gold length

# Diagnostic shaping (capped <= 0.25 in Cree v0.2.0; ablated to 0.0 in Dakota GRPO Arm A1)
return min(0.25, surface_shaping(span, gold)) * length_guard
```

### Eight concrete reward exploits caught & closed

| Failure / exploit observed in RL rollouts | Deterministic defense enforced in CI (`tests/test_lexgym.py`) |
|---|---|
| **CoT target echoing (`<think>`)** | Scorer strips `<think>...</think>` and scores only text after the final `ANSWER:`; unclosed reasoning blocks score `0.0`. |
| **Candidate dumping / word stuffing** | Completions exceeding `3×` gold length (`>24` chars) decay smoothly by `3 / ratio`. |
| **Syllable letter mutation (`ŋ → n`)** | `syllabify` enforces a strict `letters_ok` prerequisite gate; changing a single character zeroes boundary and stress partial credit. |
| **Empty-affix free credit** | Eliminated a legacy rubric floor that paid `1.0` when `required_affixes=[]` across `10,062` rows. |
| **Prompt hint echo** | Stripped `520` prompt pattern leaks; scripted prompt-echo policies verified to score `0.0`. |
| **Single-direction OCR noise** | `en_to_dak` accepts only the `5,279` two-witness forms independently attested in *both* halves of Riggs (1890), quarantining `1,494` `n/ŋ` near-matches. |
| **Morphological stem leakage** | Connected-component split over `derived_from` links holds out **10% of entire word families** (`12,135` families; zero stem overlap asserted by `pytest`). |
| **Licensing vs. attestation conflation** | `lexgym/rules.py` (`17` learned edits explaining `73.6%` of unseen-family inflections) triages candidates into `attested` (gold), `licensed` (isolated SFT hypothesis, never promoted to gold), and `rejected` — catching `98` `é → ć` VLM extraction bugs in gold data. |

<table>
  <tr>
    <td width="50%">
      <a href="https://github.com/HarleyCoops/Dakota1890">
        <img src="./Public/entry_lifecycle_trace.png" alt="Single word family trace across all five pipeline stages" width="100%" />
      </a>
      <p align="center"><strong>Traceability to the scan page</strong> — every reward signal reconciles back to a cited headword, connected family, and split contract.</p>
    </td>
    <td width="50%">
      <a href="https://wandb.ai/christian-cooper-us/thinking-machines-qwen3-30b/runs/hda2wqhl">
        <img src="./Public/cree_full_run_dashboard.png" alt="Cree1865 800-step GRPO reward ledger on Qwen3-30B-A3B" width="100%" />
      </a>
      <p align="center"><strong>Cree1865 800-step diagnostic ledger</strong> — 490,280 anchored prompt variants under multi-reference correctness gating.</p>
    </td>
  </tr>
</table>

### Generalizing beyond dictionaries: `volume2gym` & Railroad 1959

[**volume2gym**](https://github.com/HarleyCoops/volume2gym) generalizes the compiler to procedural manuals and regulatory rulebooks, emitting hash-addressed knowledge units, **six adversarial & operational task families** (`standard_operation`, `edge_case`, `conflict_resolution`, `exception_handling`, `violation_check`, `adversarial_distractor`), grouped holdouts, and SFT/GRPO exports. On the 1959 *Consolidated Code of Operating Rules* (**117 pages → 536 rules → 2,708 scenarios**), it powers deterministic code verifiers ([`RailroadHarness`](https://github.com/HarleyCoops/RailroadHarness)), LoRA checkpoints ([`Qwen3-4B-RailRoadEngineer1959`](https://huggingface.co/HarleyCooper/Qwen3-4B-RailRoadEngineer1959), [`qwen3-0.6b-railroad-1959-sft`](https://huggingface.co/HarleyCooper/qwen3-0.6b-railroad-1959-sft)), and learned rubric-judge GRPO experiments ([`railroad-judge-grpo-4b`](https://huggingface.co/HarleyCooper/railroad-judge-grpo-4b)).

---

## 4. Canadian Sovereign Intelligence — Deployed Across the Anthropic Ecosystem

Alongside open post-training research, I build and operate **Canadian sovereign intelligence systems** through **Warre & Vavasour** — production agentic infrastructure already deployed and working across the **Anthropic ecosystem** for Canadian industrial operators, fabricators, and decision-makers:

- **Anthropic-native production harnesses:** Built on the **Claude Agent SDK** and **Model Context Protocol (MCP)**, pairing dedicated onsite edge terminals (connected over Tailscale) with explicit Canadian data-routing, provenance boundaries, and domain connectors across federal and provincial procurement (`CanadaBuys`, `Alberta Purchasing Connection`) and technical operations.
- **Two-clock reviewed self-improvement in the wild:** Production workspaces strictly separate *task execution* from *procedure updates*. Operator corrections generate auditable diffs, verification checks, and human-gated skill revisions rather than silent prompt drift or unauthorized training leakage.
- **Open-source agentic sandboxes & tooling:** Public building blocks include [**RalphOnAShelf**](https://github.com/HarleyCoops/RalphOnAShelf) (Claude Agent SDK running inside isolated E2B sandboxes), [**Agent2Agent**](https://github.com/HarleyCoops/Agent2Agent), and [**AlbertaWorkspaceAgent**](https://github.com/HarleyCoops/AlbertaWorkspaceAgent).

---

## 5. Cross-Volume Archive Lineage — Dakota (1890), Cree (1865), Ktunaxa (1884)

One portable compiler tested across three public-domain historical witnesses, pairing auditable source fidelity ("fluent to the dictionary") with **OCAP® / CARE** governance so contemporary speakers hold final authority over Stage-2 corrections:

<table>
  <tr>
    <td width="33%">
      <a href="https://github.com/HarleyCoops/Cree1865"><img src="./Public/cree-title.jpg" alt="Title page of Watkins' 1865 Dictionary of the Cree Language" width="100%" /></a>
      <p align="center"><strong>Cree1865</strong> — Watkins' 1865 dictionary, 19,560 entries → 490,280 anchored RL rows</p>
    </td>
    <td width="33%">
      <a href="https://github.com/HarleyCoops/Cree1865"><img src="./Public/cree-orthography.jpg" alt="Macro of Cree diacritical marks in 1865 letterpress" width="100%" /></a>
      <p align="center"><strong>Orthography as signal</strong> — diacritics &amp; multi-variant headwords verified in code</p>
    </td>
    <td width="33%">
      <a href="https://github.com/HarleyCoops/Cree1865"><img src="./Public/cree-two-directions.jpg" alt="Diptych: English-to-Cree and Cree-to-English dictionary directions" width="100%" /></a>
      <p align="center"><strong>Two-witness cross-check</strong> — forward &amp; reverse halves audit VLM extraction</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/HarleyCoops/Dakota1890"><img src="./Public/dakota-grammar.jpg" alt="Riggs 1890 Grammar and Dictionary of the Dakota Language scan" width="100%" /></a>
      <p align="center"><strong>Dakota1890 (Riggs 1890)</strong> — 24,224 entries, 12,135 word families, 68,911 RL tasks</p>
    </td>
    <td width="50%">
      <a href="https://github.com/HarleyCoops/Dakota1890"><img src="./Public/dawson-map.jpg" alt="Dawson's historical survey map of Indigenous territories" width="100%" /></a>
      <p align="center"><strong>Next systems test: Tolmie &amp; Dawson (1884)</strong> — ultra-sparse Ktunaxa (language isolate) comparative tables</p>
    </td>
  </tr>
</table>

---

## 6. The Movie Wall — Math-To-Manim (3,100+ Stars)

**Ask a question → get computed mathematical film.** Started on the morning of **January 20, 2025** ([first commit 04:24 MT](https://github.com/HarleyCoops/Math-To-Manim/commit/09a2f22ec02b0374d38373d28f76c5764a1e9a2e), hours alongside DeepSeek-R1's release) to test recursive prerequisite discovery and code-verified visual reasoning. Nothing keyframed — every frame is numerically integrated, simulated, or derived, and failed renders now feed multi-stage RL verification experiments ([experiment notes](https://github.com/HarleyCoops/Math-To-Manim/blob/main/docs/PRIME_INTELLECT_RL.md)).

<table>
  <tr>
    <td width="33%">
      <a href="https://github.com/HarleyCoops/Math-To-Manim">
        <img src="./Public/mtm-traitor-axis.gif" alt="The Traitor Axis — Dzhanibekov T-handle tumbling, RK4-integrated Euler equations" width="100%" />
      </a>
      <p align="center"><strong>The Traitor Axis</strong><br/>Rigid-body chaos via RK4 integration — predicted flip at 3.4 s, simulated at 3.5 s.</p>
    </td>
    <td width="33%">
      <a href="https://github.com/HarleyCoops/Math-To-Manim/tree/main/docs/showcase">
        <img src="./Public/mtm-last-day.gif" alt="The Last Day — continuous 3D take from eigenmodes to Lorenz attractor" width="100%" />
      </a>
      <p align="center"><strong>The Last Day</strong><br/>Continuous 3D manifold take: sphere → torus → helicoid → catenoid → Lorenz.</p>
    </td>
    <td width="33%">
      <a href="https://github.com/HarleyCoops/Math-To-Manim/tree/main/docs/showcase">
        <img src="./Public/mtm-vortex.gif" alt="Vortex Leapfrog — two vortex rings simulated live by Biot-Savart integration" width="100%" />
      </a>
      <p align="center"><strong>Vortex Leapfrog</strong><br/>Two vortex rings leapfrogging via live Biot-Savart integration.</p>
    </td>
  </tr>
  <tr>
    <td width="33%">
      <img src="./Public/mtm-rhombi.gif" alt="Rhombicosidodecahedron rotating" width="100%" />
      <p align="center"><strong>Archimedean solids</strong></p>
    </td>
    <td width="33%">
      <img src="./Public/mtm-lorenz.gif" alt="Lorenz attractor drawing itself" width="100%" />
      <p align="center"><strong>Lorenz attractor</strong></p>
    </td>
    <td width="33%">
      <img src="./Public/vol-surface.gif" alt="Animated options volatility surface" width="100%" />
      <p align="center"><strong>Implied volatility surface</strong> — derivatives convexity in motion</p>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://github.com/HarleyCoops/Math-To-Manim"><img alt="Math-To-Manim" src="https://img.shields.io/badge/Math--To--Manim-3.1k%2B%20stars-d97757?logo=github&logoColor=white"></a>
  <a href="https://github.com/HarleyCoops/KimiK3Manim"><img alt="KimiK3Manim" src="https://img.shields.io/badge/KimiK3Manim-140%2B%20stars%20%C2%B7%20agent%20swarm%20renders-111827"></a>
  <a href="https://github.com/HarleyCoops/Math-To-Manim/tree/main/docs/showcase"><img alt="Full showcase" src="https://img.shields.io/badge/Full%20motion%20showcase-30%2B%20films-0ea5e9"></a>
</p>

---

## 7. Open Checkpoints, Traces, Environments & Tooling

### Selected models & RL runs on Hugging Face & W&B

| Artifact | Scale & Stack | Verified readout |
|---|---|---|
| [`Inkling-2-Small-Riggs1890-lexgym`](https://huggingface.co/HarleyCooper/Inkling-2-Small-Riggs1890-lexgym) | `Inkling-2-Small`, Tinker Mixed SFT | **83.5% recall**, **81.6% unseen-family rules**, **100% 1-hop/2-hop lookup**, 55× token compression |
| [`Qwen3.5-4B-Riggs1890-lexgym-pilot`](https://huggingface.co/HarleyCooper/Qwen3.5-4B-Riggs1890-lexgym-pilot) | `4B`, Tinker SFT → GRPO | 30 GRPO steps recover collapsed lookup **`0.00 → 0.85`** ([W&amp;B `0zl8gdkw`](https://wandb.ai/christian-cooper-us/riggs1890-lexgym/runs/0zl8gdkw)) |
| [`Qwen3.6-35B-A3B-Dakota1890-GRPO`](https://huggingface.co/HarleyCooper/Qwen3.6-35B-A3B-Dakota1890-GRPO) | `35B-A3B`, Tinker GRPO | **82.05M tokens**, per-step decomposed channel ledger |
| [`Cree1865`](https://huggingface.co/HarleyCooper/Cree1865) | `30B-A3B`, Tinker GRPO | 800-step synthetic-expansion diagnostic ([live W&amp;B `hda2wqhl`](https://wandb.ai/christian-cooper-us/thinking-machines-qwen3-30b/runs/hda2wqhl) · [report](https://wandb.ai/christian-cooper-us/thinking-machines-qwen3-30b/reports/Cree1865-Synthetic-Expansion-V1-Explained-Dashboard--VmlldzoxNzM1MDY2MQ==)) |
| [`weight-space-breakout-qualified-repair-01`](https://huggingface.co/HarleyCooper/weight-space-breakout-qualified-repair-01) | Policy MLP, Prime + HF Jobs | Tool-assisted sparse weight repair; sampled improvement vs. greedy regression audited |
| [`Qwen3-4B-RailRoadEngineer1959`](https://huggingface.co/HarleyCooper/Qwen3-4B-RailRoadEngineer1959) &amp; [`railroad-judge-grpo-4b`](https://huggingface.co/HarleyCooper/railroad-judge-grpo-4b) | `4B`, LoRA / Judge GRPO | 270 held-out rulebook scenarios; format compliance `0.37% → 100%` |
| [`smolThinker-.5B`](https://github.com/HarleyCoops/smolThinker-.5B) &amp; [`nanochat-AquaRat`](https://huggingface.co/HarleyCooper/nanochat-AquaRat) | `0.5B` / `nano`, RL | Compact mathematical reasoning on `OpenR1-Math-220k` and `AQuA-RAT` |

### Datasets, rollout traces & live interactive Spaces

| Hub dataset / trace archive | Contents | Live Space / installable environment |
|---|---|---|
| [`riggs1890-lexicon-graph`](https://huggingface.co/datasets/HarleyCooper/riggs1890-lexicon-graph) | 24,224 entries, 12,135 families, 68,911 RL tasks | [`riggs1890-lexgym` Space](https://huggingface.co/spaces/HarleyCooper/riggs1890-lexgym) · `prime env install harleycooper/riggs1890-lexgym` |
| [`riggs1890-lexgym-traces`](https://huggingface.co/datasets/HarleyCooper/riggs1890-lexgym-traces) | Full token IDs, logprobs, and 7,696+ rollout summaries | [`riggs1890-rule-checker` Space](https://huggingface.co/spaces/HarleyCooper/riggs1890-rule-checker) |
| [`asterix-recursive-trajectories-01..04`](https://huggingface.co/datasets/HarleyCooper/asterix-recursive-trajectories-04) | 4 generations of recursive RL trajectories &amp; candidate audits | [`asterix-recursive-learning-04` Space](https://huggingface.co/spaces/HarleyCooper/asterix-recursive-learning-04) |
| [`failure-is-all-you-need-evaluations`](https://huggingface.co/datasets/HarleyCooper/failure-is-all-you-need-evaluations) | 1,024-seed Breakout parameter-repair evaluation records | [`weight-space-breakout-qualified-repair-demo-01`](https://huggingface.co/spaces/HarleyCooper/weight-space-breakout-qualified-repair-demo-01) |
| [`volume2gym-railroad-1959-repaired`](https://huggingface.co/datasets/HarleyCooper/volume2gym-railroad-1959-repaired) | Cited 1959 railroad rule scenarios &amp; artifact contracts | [`Cree1865-Tinker-Inference` Space](https://huggingface.co/spaces/HarleyCooper/Cree1865-Tinker-Inference) · `prime env install harleycooper/cree1865-dictionary-qa` |
| [`Stoney10kRL`](https://huggingface.co/datasets/HarleyCooper/Stoney10kRL) | 8,000 train / 2,000 val Stoney Nakoda RL package | [`AskAboutCIL` Space](https://huggingface.co/spaces/HarleyCooper/AskAboutCIL) |

### Geospatial, Rust rendering & research infrastructure

| Project | What it builds |
|---|---|
| [`lidar2`](https://github.com/HarleyCoops/lidar2) &amp; [`maplibre-gl-lidar`](https://github.com/HarleyCoops/maplibre-gl-lidar) | OpenTopography DEM → multi-layer 3D terrain point clouds with React, Three.js, MapLibre, and custom GLSL elevation shaders |
| [`backsearch`](https://github.com/HarleyCoops/backsearch) | Cutoff-safe, point-in-time market and research workbench preventing lookahead leakage |
| [`openArchive`](https://github.com/HarleyCoops/openArchive) | Research UX over British Columbia &amp; Alberta historical archive collections |

---

## Stack

<p>
  <img src="https://skillicons.dev/icons?i=python,pytorch,rust,ts,react,threejs,docker,gcp,git&theme=dark" alt="Python, PyTorch, Rust, TypeScript, React, Three.js, Docker, GCP, Git" />
</p>
<p>
  <img src="https://img.shields.io/badge/Derivatives%20%26%20Risk-CFA%20%C2%B7%20FRM-0f766e" alt="Derivatives and Risk: CFA, FRM" />
  <img src="https://img.shields.io/badge/Open%20Post--Training-SFT%20%E2%86%92%20GRPO%20%2F%20RLVR-111827" alt="Open Post-Training: SFT to GRPO and RLVR" />
  <img src="https://img.shields.io/badge/Tinker%20%C2%B7%20Prime%20verifiers-7c3aed" alt="Thinking Machines Tinker and Prime Intellect verifiers" />
  <img src="https://img.shields.io/badge/TRL%20%C2%B7%20OpenEnv%20%C2%B7%20vLLM-0b5a6b" alt="TRL, OpenEnv, vLLM" />
  <img src="https://img.shields.io/badge/Anthropic%20Claude%20SDK%20%C2%B7%20MCP-d97757" alt="Anthropic Claude Agent SDK and MCP" />
  <img src="https://img.shields.io/badge/Rollout%20Forensics%20%26%20Rubrics-1f2937" alt="Rollout Forensics and Anti-Goodharting Rubrics" />
  <img src="https://img.shields.io/badge/Weights%20%26%20Biases-FFBE00?logo=weightsandbiases&logoColor=111827" alt="Weights and Biases" />
  <img src="https://img.shields.io/badge/Manim-0ea5e9" alt="Manim" />
</p>

---

## Receipts

<details>
  <summary>Selected notes &amp; citations</summary>

  <p align="center">
    <img src="./Public/reply.jpg" alt="Andrej Karpathy comment screenshot" width="80%" />
  </p>

  <p align="center">
    <img src="./Public/HubleGoogleScholar.jpg" alt="Google Scholar citation screenshot" width="80%" />
  </p>
</details>

---

## Connect

<p align="center">
  <a href="https://github.com/HarleyCoops">GitHub</a> ·
  <a href="https://huggingface.co/HarleyCooper">Hugging Face</a> ·
  <a href="https://wandb.ai/christian-cooper-us">Weights &amp; Biases</a> ·
  <a href="https://linkedin.com/in/christianhcooperus">LinkedIn</a> ·
  <a href="https://twitter.com/christiancooper">X</a> ·
  <a href="https://kaggle.com/christianhcooper">Kaggle</a>
</p>

<p align="center"><em>Building open post-training recipes, verifiable RL environments, trajectory forensics, or sovereign agentic systems? Every claim above links to public code, checkpoints, rollout traces, or W&amp;B ledgers — reach out if our problems overlap.</em></p>
