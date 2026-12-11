# STAT 252 — last-minute voice handoff, December 11, 2026

Read this alongside START-HERE.md, ERROR-LOG.md and FORMULA-MAP.md in this directory. This update supersedes the earlier plan to attempt the whole mock: the learner has now attempted part of it. The final is reported at 1 pm December 11, Edmonton time; at approximately 12:36 they reported little time remaining. Check time remaining, keep it brief, and allow travel time. Do not assume all work has been completed or independently graded.

## Current request and teaching style
Learner wants live verbal, high-level review: give realistic exam scenarios ONE AT A TIME; ask them to identify the appropriate test, relevant numerator/denominator or t degrees of freedom, hypotheses, and how to get the solution. Let them respond before revealing answers. Explain why the wording determines the method, in simple conversational language; don't restart the syllabus. Focus on complex question wording and differentiating nested model selection, interaction, individual coefficients, main effects, overall tests, mean CIs and PIs, plus a quick refresher of Topics 1–3. No lengthy lectures. Strict but fair grading, with carry-forward credit. Avoid overclaiming mastery.

## Practice final, partially attempted
Official sources already in repository: [questions](../Final/Stat_252-Practice_Final-Questions.pdf), [solutions](../Final/Stat_252-Practice_Final-Solutions.pdf), [extra review questions](../Final/Stat_252-Extra_Final_Review-Questions.pdf), [extra review solutions](../Final/Stat_252-Extra_Final_Review-Solutions-1.pdf). All were read this session except not every practice question was attempted. The learner specifically authorized comparing the submitted work to official solutions. Avoid spoiling other unanswered questions unless needed and requested. Seven submitted photos were provided; the Q1b and Q3a photos are too blurred for reliable assessment. No defensible total grade was given.

- Q1a Bonferroni correct: m=6, family alpha .06, individual alpha .01, df28, t*=2.763, ME ≈51.878.
- Q1b contrast image blurred; official contrast alcohol minus average other three: estimate -67.6667, SE 15.3305, t=-4.4139, df28, reject .01. Official solution has a sign typo in its t calculation. Do not assume the learner made a specific mistake.
- Q2a regression F test and decision correct, F≈60.809 df(1,6), p=.000234.
- Q2b r=+.954 correct; explicit p-value .000234 was not visible in that part.
- Q2c positive one-sided slope test t≈7.783 and p=.000117 correctly computed from rounded coefficients. Association rather than causal claim for observational data.
- Q2d important mistake: fitted y=202.436 correct, but for 95% mean CI use x*=60 in (x*−xbar)^2, t*=2.447 df6, and model SE 9.148. Official interval (193.50,211.37). Their written formula appeared to use fitted y instead of x*, used 1.943 and omitted model SE; grant credit for correct fit. Distinguish mean CI from PI.
- Q3a image blurred; official overall F=5.477, df(5,36), reject .01; do not assume their answer wrong.
- Q3b pair conclusions apparently correct, but order means alloy 822.14, titanium 872.86, steel 883.93; link titanium and steel only. Say insufficient evidence of difference, not proven equal.

## Extra review, checked with official solutions
It builds on practice final data: SLR R², model SE, slope CI and diagnostics; two-factor ANOVA main effects and interaction; MLR adjusted R², coefficient t-tests and mean CI vs PI. The questions file numbers are shifted relative to the practice exam and solution sheet (cholesterol appears Q3 in questions, Q2 in solutions; metals Q4 vs Q3; diatoms Q5 vs Q4). Use problem context, not numbers.
Important correction to simplistic official MLR wording: with interaction XZ, test of coefficient beta_X alone is test of X slope at Z=0, not X's effect at every Z. The X slope is beta_X+beta_XZ Z; testing any X effect across Z requires joint restrictions on all terms involving X.

## Prior verbal progress
Understands paired data and one-way ANOVA after prompts; initially mistook one-way ANOVA for block ANOVA but then correctly identified blocks as prior ability in a design with teaching methods randomized within blocks. Knows overall ANOVA rejects equal means without identifying which pair. Continue sorting questions with df and formulas.
For full beta0+beta1 S+beta2 A+beta3 SA: test any attendance effect controlling S by comparing full to beta0+beta1 S and test H0 beta2=beta3=0. Dependence of S slope on A tests beta3=0 only; keep both main effects. At S=0, the beta3 SA term vanishes but beta3 itself need not be zero. A prior assistant incorrectly told learner their reduced model was wrong; learner was correct and assistant apologized. User attributes difficulty partly to language; do not insist it is purely a conceptual deficit.
At the transition, the next unanswered prompt was: 2 methods, 3 metals, 7 observations per cell; does method effect depend on metal? Ask for the test and df without revealing the answer first.

## Quick refresher priorities
Study design: random assignment supports causal inference under appropriate design; random sampling supports generalization. Paired t on differences, independent t for two independent groups, one-way ANOVA for several group means, followed by specified post hoc tests, contrasts for a planned weighted comparison. F tests upper-tail; two-sided t split alpha across tails. Normality assumptions: paired differences, each treatment population for one-way ANOVA, each cell for two-way ANOVA, errors/Y conditional on predictors for regression. Avoid implying non-significance proves equality. Report df, hypotheses, statistic, p-value or range, decision and contextual conclusion when asked for all steps.

## Phone voice access
The learner's Android screenshot showed the Work conversation with dictation microphone but no real-time voice button; a normal new chat has voice. Cause unverified. Learner asked for this GitHub handoff and a prompt to resume in a normal voice conversation. Do not spend remaining study time debugging the feature.
