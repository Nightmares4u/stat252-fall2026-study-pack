# Formula navigation — official final formula sheet
Use the provided sheet, not a memorized replacement. Page locations verified against the ZIP's text: p2 one-way ANOVA, ESS, Bonferroni/contrasts; p3 SLR and MLR overall; p4 MLR coefficients/intervals, selected slopes, two-factor and randomized block. Verify original layout if needed. See [PDF](../Final/STAT_252-Common_Final_Formula_Sheet.pdf) and [text](../Final/STAT_252-Common_Final_Formula_Sheet.txt). These are study notes only, not permitted extra formula sheets in the exam.

## What the question is asking → method
| Wording | Procedure |
|---|---|
| Relationship / overall usefulness of regression | Overall F, all population slopes zero under H0 |
| One coefficient useful after controlling others | Individual t, H0 beta_i=0 |
| Positive/negative slope | Right/left-tailed t |
| Joint usefulness of selected terms / interaction across categories | Extra sum-of-squares F, identify full and reduced based on wording |
| Estimate population slope | Coefficient t CI |
| Mean of all responses at predictor settings | Mean response CI |
| New individual response at predictor settings | Prediction interval |
| Pearson correlation / linear association | r (signed), correlation inference equivalent to SLR slope t under conditions |
| Compare several population means | One-way ANOVA |
| All pairs at family confidence | Tukey output or Bonferroni as specified |
| One planned weighted comparison | Linear contrast t-test |
| Two categorical factors and interaction | Two-factor ANOVA |
| Same blocks receive each treatment | Randomized block ANOVA |
| Small-sample nonnormal independent observations | Mann–Whitney for two or Kruskal–Wallis for several, with appropriate distribution/shape assumptions |

## Derivation chain (SLR)
n, sx, sy, xbar, ybar → Sxx=(n−1)sx² and Syy=(n−1)sy². SST=Syy; SST=SSR+SSE. If r known, R²=r² and SSR=R² SST. Slope=b1=Sxy/Sxx, intercept=b0=ybar−b1 xbar. With intercept, SSR=Sxy²/Sxx (shortcut in notes). R²=SSR/SST; r=sign(b1) sqrt(R²). 
ANOVA df reg1,error n−2,total n−1; MS=SS/df; F=MSR/MSE; model SE=sqrt(MSE). Slope SE=model SE/sqrt(Sxx); t=b1/SE(b1), df n−2; F=t² (overall SLR vs slope test), F p = two-tailed t p. 
Slope CI=b1 ± tcrit SE(b1). Mean CI=fit ± tcrit modelSE sqrt(1/n+(x*−xbar)²/Sxx); PI=fit ± tcrit modelSE sqrt(1+1/n+(x*−xbar)²/Sxx). Fit=b0+b1x*. Residual=actual−fit. No negative SE.
SPSS Model Summary R is nonnegative; signed Pearson r requires slope sign. Use reported coefficients/t/p where supplied; rounded values may not exactly reproduce them.

## MLR
Count p = number of non-intercept terms, including all dummy and product terms (not response). df regression p, error n−p−1,total n−1. F=(SSR/p)/(SSE/(n−p−1)). R²=1−SSE/SST; adjusted R²=1−MSE/(SST/(n−1)). Ordinary R² cannot decrease on adding predictors to same dataset with intercept; adjusted may. Model SE=sqrt(MSE). Individual t=b_i/SE(b_i), CI=b_i±tcrit SE(b_i), dfE. Mean CI=fit±tcrit SE(Fit); PI=fit±tcrit sqrt(MSE+SE(Fit)²). SE(Fit) is supplied or must be computable from covariance/design information, not interchangeable with coefficient or model SE. Overall F generally not t_i² except one-parameter nested test.
Interactions: Y=b0+b1X+b2Z+b3XZ → effect of X=b1+b3Z, effect of Z=b2+b3X. For binary Z, difference 1−0=b2+b3X, conditional slopes X at Z0=b1, Z1=b1+b3.
ESS: F=[(SSE_R−SSE_F)/(dfE_R−dfE_F)]/(SSE_F/dfE_F). df=(number of removed independent coefficient restrictions, full dfE). Same data and nested models. H0 those removed coefficients zero; Ha at least one nonzero. Do not use reduced MSE. Keep controls in both. F upper tail.

## Two-factor balanced ANOVA
a levels of A, b levels of B, n=ab×replicates. Full: df model ab−1, A a−1, B b−1, AB (a−1)(b−1), E n−ab,total n−1. SST=SSA+SSB+SSAB+SSE for balanced orthogonal design. Each F=appropriate MS/full MSE. Additive: df model a+b−2,error n−a−b+1; SSE(add)=SSE(full)+SSAB; model SS=SSA+SSB. ESS for interaction equals full model interaction F. Do not blindly generalize SS additivity to unbalanced Type III tables.
Block: k treatments,b blocks,n=kb; df treatment k−1,block b−1,error (k−1)(b−1),total n−1. SST=SSTR+SSBL+SSE; ignoring blocks yields one-way SSE=SSBL+SSE, dfE=n−k. Additive/no treatment×block interaction assumption.

## Topic 3
One-way k groups: df(k−1,n−k), MSE=SSE/(n−k). Tukey adjusted p compare directly to family alpha. Sort means; draw lines only spanning mutually nonsignificant pairs; overlapping groups allowed. Bonferroni m=k(k−1)/2 for all pairs; alphaI=alphaF/m; two-sided critical t upper tail alphaI/2, df n−k. ME=t*sqrt(MSE)*sqrt(1/ni+1/nj); CI=(mean_i−mean_j)±ME. Contrast gamma=sum c_j mu_j, sum c_j=0; estimate=sum c_j ybar_j; SE=sqrt(MSE)*sqrt(sum c_j²/nj); t=estimate/SE df n−k. Average of subset → weights 1/(number in subset), excluded groups zero.
Kruskal–Wallis/Mann–Whitney compare distributions; median interpretation requires comparable shapes; do not claim unequal variance alone justifies median comparison. Paired t uses differences. For log differences between population medians under lognormal models, exponentiate CI endpoints, null ratio 1.

## Transformations
For X changes x0→x1: if X unlogged k=x1−x0; if logged k=x1/x0 (positive). Y~X mean change b1 k; lnY~X median ratio exp(b1 k); Y~lnX mean change b1 ln(k); lnY~lnX median ratio k^b1. Ratio to percent (ratio−1)*100. For back-transform slope CI to change for a given positive increase, apply same operation to each endpoint. If decreasing change, sort transformed endpoints. lnY fitted value → conditional median under lognormal assumption; not arithmetic mean. For original-scale PI exponentiate each logged endpoint.

## Critical value retrieval
F: numerator df across/denominator df down (verify table layout), choose upper-tail alpha page, never alpha/2. t: verify if heading is one-tail or two-tail. For two-sided alpha use upper-tail alpha/2; one-tail use alpha. Confidence 1−alpha. Use table df policy per instructor; if rounding down to available df, say so. Exact software p often rounded; don't call rounded displayed .000 literal zero. Directional p half two-sided only when sign supports alternative (otherwise 1−half). P-value range bracket from adjacent table thresholds. Keep alpha and p distinct.
