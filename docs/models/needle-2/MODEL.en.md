# Needle 2: Supervised Opponent Modeling and Native Decision Search

*Architecture, mathematics and experimental results*

**Document version** 0.3, English edition, December 3, 2026.

**Builds on** [Needle 0](../needle-0/MODEL.en.md) and
[Needle 1](../needle-1/MODEL.en.md).

**Current status.** The supervised model, native search and offline Arena
adapter are implemented. F1 and F2 were trained as three-member ensembles.
F4-T was trained for tournaments and missed its promotion criteria. F5 has
training pilots, data and pipeline checks, and an experimental self-play
adapter tested against F4T-3. The December checks cover Python and native
action encoding and a data freeze on a synthetic Windows fixture. The effect
of the self-play base on playing strength remains unverified.

[Project overview](../../../README.md) ·
[Needle 3](../needle-3/ARCHITECTURE.en.md) ·
[Needle 4 research](../needle-4/STATUS.en.md)

### Abstract

Needle 2 learns how individual opponents act from causally ordered poker
hands. It combines a public-hand encoder, player memory and exact
private-card combinations to predict actions and sizes. A Bayesian filter
uses those predictions to update ranges. A native search samples legal
continuations and compares the expected utility of the hero's root actions.

On held-out recorded decisions, F2 reduced predictive loss relative to F1.
In controlled poker decisions, it agreed more often with the reference policy
but incurred more regret. F3 and F4-T tested whether better modeling of
responses to bets could close that gap. F5 studies the contribution of a
separate self-play policy while keeping supervised opponent prediction as its
own task.

**Keywords** opponent modeling, player memory, Bayesian range inference,
action sizing, supervised learning, bounded search, decision regret.

## Design and scope

Needle 2 carries forward the typed data contract, player memory and
population-conditioned prediction from Needle 1. It replaces coarse classes
of private hands with exact card combinations and queries the opponent model
on public states reached by the native search. The engine supports two to
nine players. Each experimental result applies to its documented formats,
opponents and decision budget.

In this document, **confirmed** means implemented, tested or measured within
the stated scope. **Probable** marks an interpretation supported by evidence.
**Unverified** marks an unresolved claim or promotion criterion.

## Architecture overview

| Component | Input | Output |
| --- | --- | --- |
| Observation builder | Qualified events available at the decision boundary | Public prefix, economic state and field states |
| Player memory | Earlier hands for the actor, by format family | Slow, fast and recent history representations |
| Behavioral predictor | Public prefix, player history and a private-card combination | Joint action and size probabilities |
| Range filter | Earlier actions, conditional likelihoods and card blockers | Weights over feasible private-card combinations |
| Native decision search | Legal root actions, sampled worlds and continuation policies | Expected utility estimates and search completion diagnostics |
| Poker Arena and Poker Bench | Pinned candidates, opponents, seeds, budgets and scoring rules | Replayable comparisons of predictions and decisions |

### Data contract

Each example has an information boundary. Features come from qualified
observations available before the target decision. Later actions, revealed
cards and settlement can supply labels or audit evidence after that
boundary. Missing fields retain explicit states. Ambiguous player identities
are kept within the scope that the source can support.

The export grades hands and selects grade A by default. Corpus versions
differ in how they qualify observed cash deductions and side pots. Caches,
tokenizers and checkpoints keep their own version and provenance. A qualified
observed deduction describes the hand at that boundary. The rate, cap and
future deductions require separate evidence.

Cash collection also has a sampling problem. A replay feed that
overrepresents showdowns changes the observed fold and sizing distributions.
F4-T was run on tournaments after this problem suspended the full F4 plan.
The F5 data contract qualifies cash sources separately by route and table
capacity, using hand chronology, stack continuity and early endings.
A route's eligibility is established on the corpus being used.

### Behavioral model

Let $x_t$ be the public prefix, $M_j^t$ the history available for player $j$
before time $t$, and $c$ one of the 1,326 unordered two-card combinations.
The network estimates

```math
q_\theta(y_t \mid x_t, M_j^t, c),
\qquad
y_t \in \{\mathrm{fold},\mathrm{check},\mathrm{call},
\mathrm{bet}_1,\ldots,\mathrm{bet}_6,\mathrm{raise}_1,\ldots,\mathrm{raise}_6\}.
```

Typed embeddings encode events and field states. The current-hand encoder
reads the board and action prefix. A separate history encoder summarizes
up to 256 previous hands, including a 32-hand recent window. Fast and slow
components operate on player-hand representations, and Time2Vec and an
unknown-age indicator encode temporal information. FiLM conditions the
representation on context. The population view supplies a comparison and
fallback when individual evidence is sparse.

The 1,326 private combinations are composed from embeddings for the 52
cards. F2 adds card features that relate the private combination to the
public board and player statistics alongside the history representation.
Its trained configuration used width 128, four attention heads, two layers,
feedforward width 512 and dropout 0.1.

Bet and raise size classes use chips added divided by the pot before the
action. The search projects representative amounts onto legal actions. A
derived legal mask for recorded decisions is applied to the output. The
native simulator has its own betting rules and legal amounts.

### Range inference and hidden cards

Let $w_t(c)$ be the range before an observation and $C_{t+1}$ the combinations
still compatible with the visible cards. One action update has the form

```math
w_{t+1}(c) =
\frac{\mathbf{1}[c \in C_{t+1}]\,w_t(c)\,L_t(c)}
{\sum_{d \in C_{t+1}} w_t(d)\,L_t(d)},
\qquad
L_t(c) = \sum_{y \in Y(a_t)} q_\theta(y \mid x_t,M_j^t,c).
```

Here $Y(a_t)$ contains the outcome for a known action and size, or all size
classes for an observed bet or raise with an unknown amount. Public-card
blockers also apply when a street reveals new cards. During supervised
training, the current network recomputes prefix beliefs in a stage detached
from the gradient.

The supervised objective can use shown cards where the training
configuration allows them and marginalize the hidden combination elsewhere.
Showdowns are a selected sample. The correctness of inferred ranges for
folded hands remains **unverified**.

## Training and uncertainty

A frozen, qualified export is split chronologically into training,
validation, calibration and test. Numerical scales are fitted on training
data. Past-hand tokens are stored once and referenced by causal examples.
Chronological separation checks for overlapping hands. Generalization to
unseen players requires an evaluation that holds out player identities.

The full F2 export contained 113,849 hands. The training split contained
79,810 hands and 852,330 decisions. Three independent members each ran
7,485 optimizer steps with 32 hands per step and AdamW at a learning rate of
0.0003. These figures describe the November 13 run.

Checkpoints preserve optimizer state, random state, training progress and
compatibility receipts. The ensemble can use temperature scaling and
dispersion calibration on its reserved split. Prediction calibration,
ensemble disagreement and Monte Carlo sampling error measure different
things. A strategic value guarantee would require separate evidence about
the continuation policy and opponent model.

## Decision engine

### Native search

The C++ worker samples compatible opponent cards and advances legal public
states. Each continuation actor receives that actor's sampled cards and
the public history available at that node. The worker tracks contributions,
showdowns and side pots. The basic utility is expected chips. ICM is
available when its required tournament inputs are qualified, with an
explicit fallback when they are absent.

For each root action $a$, the search estimates the expected utility of that
action under the specified ranges and continuation policies:

```math
\widehat Q(a) = \frac{1}{N_a}\sum_{i=1}^{N_a} u(Z_i(a)).
```

Here $Z_i(a)$ is the terminal result of a sampled continuation. The menu,
raise caps, continuation policy and completed sample count define the
scope of the estimate. A typical bounded menu uses pot fractions 0.25, 0.5,
0.85, 1.25 and 2, plus all-in. The default search evaluates fixed
continuation policies under that abstraction. Solving for equilibrium or
optimizing the hero's full future policy would be separate tasks.

### Search budgets and personalization

Public-node predictions can be cached across sampled worlds. A search
that reaches its budget records its completion status and actual sample
count. Experimental native paths reduce the cost of inference and
callbacks, with parity checks on pinned inputs and complete searches.
Runtime gains depend on the candidate, scenario and hardware.

The decision layer uses a population comparison and an evidence-dependent
weight for individualized continuations. If the required error calibration
is unavailable, the corresponding personalization weight is zero. The
guard controls when the decision can depart from the population policy.
A bound on exploitability would require a separate evaluation.

## Validation with Poker Arena and Poker Bench

The evaluations distinguish predictive log loss on held-out human
decisions, regret on controlled positions, paired match results and
responses to exploiter policies. They also record the share of searches
that complete at the declared budget. Lower log loss measures better
prediction. Lower regret measures better choices against the declared
reference. Both are needed to understand a model used for decisions.

### Results by version

| Version | What ran | What the evidence supports |
| --- | --- | --- |
| B1, November 9 | One member, one epoch, historical v3 data and tokenizer v1 | Higher controlled regret and lower chance-adjusted cash winnings than Needle 0 in that paired pilot |
| F1, November 10 | First full three-member ensemble | Higher cash scores than B1 in paired heads-up and six-player panels. Exact regret against Needle 0 was 4.83 bb higher, with a 95% interval of [2.66, 7.16]. Match superiority over Needle 0 remained unverified |
| F2, November 13 to 14 | Full three-member ensemble with board features and player statistics | Better held-out prediction and higher agreement with the reference policy. Exact regret rose versus F1 and Needle 0. Six-player cash exposed a search-budget limit |
| F3, November 14 to 15 | Decision-layer changes on F2 plus a separate partial retraining pilot | The decision layer missed the combined adaptation and non-harm criteria. The retraining pilot missed its calibration and individual sizing-response criteria |
| F4-T, November 15 | Tournament-specific training and evaluation against matched controls | Slightly better tournament prediction. The four targeted defects were not jointly resolved, and the promotion rule failed |
| F5, November 16 to 24 | Training pilots, preparation and compatibility checks, and a controlled adapter on F4T-3 | Measured engineering and prediction results within their declared scopes. Full training, strategic promotion and the contribution of self-play remain unverified |
| F5, December 3 | Windows fixtures for native encoding and the synthetic data freeze | All 18 search comparisons matched the Python tokenizer. The sealed cache passed all 14 file checks after reopening |

### Historical B1 results

The first public version reported these paired differences for B1 minus
Needle 0, using programmed opponents. The intervals are individual 95%
intervals. The four contrasts passed the campaign's Holm correction.

| Measurement | Difference | 95% interval |
| --- | ---: | ---: |
| Heads-up cash, chance-adjusted winnings | −336.45 bb/100 | [−526.88, −164.87] |
| Six-player cash, chance-adjusted winnings | −642.83 bb/100 | [−1088.40, −247.92] |
| Controlled river regret | +5.92 bb/decision | [+3.67, +8.48] |
| Controlled adaptation regret | +6.32 bb/decision | [+3.35, +9.98] |

Higher regret is worse. The short adaptive best-response comparison was
inconclusive. Later versions used different training configurations and
were evaluated in their own campaigns.

### F2 prediction and decision results

| Measurement | Result |
| --- | --- |
| Held-out human decisions, F2 versus F1 | Log loss lower by 0.031 nat per decision, 95% interval [0.029, 0.033] for the improvement |
| Postflop board sensitivity, F2 | 0.080 nat on the registered marginal test, 95% interval [0.077, 0.083], above the 0.05 threshold |
| Agreement with the controlled reference | +0.075 versus Needle 0 and +0.056 versus F1 |
| Exact regret on controlled scenarios | +8.7 bb versus Needle 0 and +3.9 bb versus F1, where higher is worse |
| Six-player cash at the campaign's 10-second decision limit | 5 of 36 sessions verified and 31 failed. The paired comparison was inconclusive |

**Confirmed.** A separate head-to-head cash comparison with Needle 0 was
inconclusive. A diagnostic on controlled positions attributed most of the
measured F2 regret to inaccurate beliefs about opponent responses. The
bench used programmed opponents. Playing strength against humans,
profitability and resistance to strong independent exploiters remain
**unverified**.

### Tournament prediction and the F5 experiment

F4-T improved tournament log loss by about 0.004 nat per decision in its
paired evaluation. It tracked about 63% of the observed between-player
difference in bet sizes, up from 46% for F2 and below the 70% criterion.
The measured individual response to changes in an opponent's bet size
remained weak. The subsequent F5 P1 ablation found a gain from past bet-size
features against its matched control at both seeds. Both runs with those
features still fell short of the earlier absolute 70% criterion.

The F5 self-play experiment separates a supervised opponent model from a
policy learned in simulation. Its first adapter uses F4T-3 as the reference
and tests the simulation policy at the hero's first flop decision when
there is no bet to call, within the declared domain. Out-of-domain requests
fall back to the reference with a typed reason. The corrected adapter
reproduced 1,152 reference distributions over 192 distinct pairs of groups and views
on a development control. That establishes replay identity for the control.
The paired effect of the substitution on play remains **unverified**.

An experimental heads-up base learned preflop against a uniform postflop
continuation. Its stability runs describe training mechanics in that
environment. A qualified postflop continuation, a complete timed bench and
a paired estimate of the self-play contribution remain open.

### F5 encoding and data freeze on December 3

The Windows validation used six fixed cases at big blinds of 6, 60 and
600 chips. Across four execution paths and 792 decisions with player memory
at two or three seats, the maximum total variation distance between action
distributions was zero. The available bet sizes differed by up to 0.08334
big blinds. In a separate check, native search agreed with the Python
tokenizer in all 18 combinations of case and blind size.

The freeze test built a `logamount-v2` cache from a synthetic fixture
with 1,758 decisions in its training split. After the cache was sealed and
reopened, all 14 files matched their recorded SHA-256 digests. Qualification
on the production database remains open. Measuring any change in playing
strength still requires a paired comparison with and without the self-play
base.

## Risks and open decisions

| Question | Evidence still needed |
| --- | --- |
| How well do ranges describe folded hands? | Known-card tests with representative action and reveal mechanisms |
| Will individual response estimates transfer across players and formats? | Held-out player and format evaluations with enough support at each bet size |
| Do fast paths improve useful search at a fixed budget? | Paired complete-decision coverage, parity and regret under a declared budget |
| Does the F5 base improve decisions? | A qualified base and a paired comparison with the same supervised network, with and without the base |
| Is strategic strength established outside the internal benchmark? | Complete, independently reproducible matches and exploitability tests in declared domains |

## Changes in version 0.2

The November 9 public account centered on the B1 pilot. This revision adds
the trained F1 and F2 ensembles, the F3 and F4-T promotion outcomes, and the
scope of the current F5 work. It records training, replay identity,
prediction quality and decision quality at the level each experiment
actually measured.

## References

- Southey et al., [Bayes' Bluff: Opponent Modelling in Poker](https://arxiv.org/abs/1207.1411), UAI 2005.
- Dempster, Laird and Rubin, [Maximum Likelihood from Incomplete Data via the EM Algorithm](https://doi.org/10.1111/j.2517-6161.1977.tb01600.x), 1977.
- Perez et al., [FiLM: Visual Reasoning with a General Conditioning Layer](https://arxiv.org/abs/1709.07871), AAAI 2018.
- Kazemi et al., [Time2Vec: Learning a Vector Representation of Time](https://arxiv.org/abs/1907.05321), 2019.
- Lakshminarayanan, Pritzel and Blundell, [Simple and Scalable Predictive Uncertainty Estimation using Deep Ensembles](https://arxiv.org/abs/1612.01474), NeurIPS 2017.
- Burch et al., [AIVAT: A New Variance Reduction Technique for Agent Evaluation in Imperfect Information Games](https://arxiv.org/abs/1612.06915), 2017.

## Sources and publication scope

The measurements summarize the versioned B1 and F1 Arena and Poker Bench
reports of November 9 to 10, the F2 training and paired prediction reports of
November 13 to 14, the F3 and F4-T reports of November 14 to 15, and the F5 pilot,
pipeline and adapter records reviewed through November 24, 2026. The December 3
update draws on the Windows parity and synthetic data-freeze checks.
Independent reproduction of these internal aggregates remains open.

Needle 2 is used for offline research, analysis and simulation. Its
decision records carry `automation: false`. Code, weights, player identities,
individual hand records, raw captures and private configuration remain in
the private research workspace.
