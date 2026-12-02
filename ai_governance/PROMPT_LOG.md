# AI Prompt Log

Project: Credit Card Default Prediction Using Machine Learning

Team: Leyan VERY and James HIM

This log records six selected high-stakes AI interactions through Week 2. Original prompts are retained in their original language. Responses are summarized, and verification and decisions are recorded separately. Additional substantive AI-assisted work is disclosed in the follow-up notes; routine navigation, file transfers and formatting requests are not reproduced as separate prompts. Historical verification statements describe the checks reported at the time, not an independent rerun of every earlier experiment.

## Interaction 1 - Dataset Validation and Methodology

Date: November 23, 2026
Author: Leyan VERY
AI Tool: ChatGPT

### Original Prompt

Nous réalisons un projet de Machine Learning en spécialisation Finance à l'ESILV, consacré à la prédiction du défaut de paiement par carte de crédit.

Nous avons sélectionné le dataset "Default of Credit Card Clients" de l'UCI Machine Learning Repository (ID 350).

Nous avons effectué une première vérification avec Python et obtenu :

- 30 000 observations
- 23 variables explicatives (X1 à X23)
- 6 636 défauts de paiement (22,12 %)
- 23 364 non-défauts (77,88 %)
- Aucune valeur manquante

Avant de commencer la modélisation, nous souhaitons vérifier la pertinence de nos choix d'un point de vue financier et statistique.

1. Analyse la pertinence de ce dataset pour prédire le défaut de paiement et explique ses principales limites.
2. Identifie les variables susceptibles de présenter un risque de data leakage. Précise quelles informations doivent être disponibles au moment de la prédiction.
3. Propose une stratégie de séparation des données entre entraînement et test, en justifiant le choix et les risques associés.
4. Évalue l'impact potentiel du déséquilibre des classes sur les résultats et recommande des métriques adaptées. Explique pourquoi l'accuracy seule pourrait être insuffisante.
5. Propose une baseline simple et interprétable, adaptée à notre problématique financière.
6. Identifie les hypothèses statistiques et les contrôles que nous devrons effectuer avant l'entraînement.

Pour chaque recommandation, justifie ton choix et indique les risques, les alternatives possibles ainsi que les vérifications nécessaires.

Ne génère aucun résultat expérimental fictif. Distingue les constats vérifiés des hypothèses et des recommandations.

Nous voulons pouvoir comprendre, vérifier et défendre chaque décision méthodologique lors de notre soutenance.

### AI Response

We asked ChatGPT to critically evaluate our dataset and propose
a methodology for our credit default prediction project.

ChatGPT recommended:
- Keeping the UCI Credit Default dataset.
- Using an 80/20 stratified train-test split.
- Applying 5-fold cross-validation on the training data.
- Using logistic regression as our first predictive model.
- Evaluating performance with precision, recall, F1 and ROC-AUC.
- Checking potential data leakage before training.

### Verification and Critical Review

We had already verified the dataset using Python:
- 30,000 observations
- 23 features
- 22.12% of customers in the default class
- No missing values

We also identified two points requiring further verification.

First, the availability of September 2005 variables at the
prediction date is not fully established by the documentation.

Second, the proposed validation strategy cannot measure
how well the model would perform in a different economic period.

### Our Decision

We decided to retain the dataset and use the proposed methodology
as a starting point for Week 2.

We will verify the data categories, check for duplicates and
implement the train-test split before fitting any preprocessing.

No model has been trained at this stage.

## Interaction 2 - Review and Improvement of the Week 1 Report

Date: November 25, 2026
Author: James HIM
AI Tool: ChatGPT

### Original Prompt

J'ai relu notre rapport Week 1 ainsi que les différents fichiers de notre projet Machine Learning et j'ai identifié plusieurs points qui nécessitent des améliorations.

Je souhaite que tu analyses ces problèmes et que tu m'indiques précisément les modifications à effectuer. Je vais appliquer tes recommandations directement dans VS Code.

Voici les points que j'ai identifiés :

1. Problem formalisation: Notre problématique manque de formalisation mathématique. Je souhaite définir clairement le vecteur de variables explicatives X, la variable cible y, l'objectif de prédiction et les métriques que nous utiliserons pour évaluer nos modèles.

2. Business scope: Les enjeux financiers de notre problématique ne sont pas suffisamment développés. Il faut expliquer les conséquences d'un faux positif (refuser ou signaler un client fiable) et d'un faux négatif (ne pas détecter un client qui fera défaut). Il faut également préciser le périmètre réel de notre projet.

3. Yeh & Lien (2009): Cette référence figure dans notre bibliographie, mais elle n'est pas suffisamment intégrée dans le corps du rapport. Je souhaite mieux l'exploiter tout en nuançant son utilisation comme benchmark, car les résultats de leur étude ne sont pas nécessairement directement comparables à ceux que nous obtiendrons.

4. Dataset documentation: Notre rapport ne présente pas suffisamment les 23 variables explicatives. Je souhaite ajouter un tableau récapitulatif indiquant leur description et leur type.

5. Class imbalance: La formulation actuelle concernant le déséquilibre des classes doit être corrigée. Notre dataset contient 22,12 % de défauts de paiement. Il faut éviter de présenter ce déséquilibre comme particulièrement important sans le contextualiser.

6. Report wording: Certaines formulations de notre rapport, notamment l'expression « Of course », ne sont pas suffisamment adaptées à un rapport académique. Je souhaite les reformuler.

7. Repository documentation: Notre README.md est actuellement vide. Je souhaite le compléter avec une présentation claire du projet, de son objectif et de son organisation.

8. Dataset validation: Je souhaite également renforcer notre script check_dataset.py en ajoutant une vérification des doublons et une inspection des variables catégorielles X2, X3 et X4.

Pour chaque point, indique précisément où effectuer les modifications et fournis-moi les paragraphes ou le code directement utilisables.

Il est important de conserver la cohérence avec notre travail existant, de ne pas inventer de résultats expérimentaux et de distinguer les éléments déjà vérifiés des recommandations méthodologiques.

Je souhaite également que tu me guides étape par étape pour appliquer ces changements dans VS Code.

### AI Response

ChatGPT analysed the identified weaknesses and provided concrete modifications for the project.

The proposed improvements included:
- Adding a mathematical formalisation of the prediction problem.
- Clarifying the financial implications of classification errors and defining the business scope.
- Improving the integration of Yeh & Lien (2009) while being cautious about direct performance comparisons.
- Adding a summary table of the 23 explanatory variables.
- Correcting the interpretation of class imbalance.
- Improving the academic wording of the report.
- Completing the README.md file.
- Adding duplicate detection and categorical variable inspection to check_dataset.py.

ChatGPT also provided ready-to-use paragraphs and code snippets to facilitate implementation in VS Code.

### Verification and Critical Review

We reviewed the proposed modifications and checked their consistency with our project and dataset.

We paid particular attention to:
- The accuracy of the mathematical definition and prediction target.
- The descriptions and types of the dataset variables.
- The financial interpretation of false positives and false negatives.
- The appropriate positioning of Yeh & Lien (2009), without treating their results as automatically comparable to ours.
- The distinction between our verified dataset characteristics and future experimental objectives.

We also ensured that the class imbalance was described accurately, based on the 22.12% default rate already verified using Python.

### Our Decision

We decided to retain the relevant recommendations and improve our Week 1 report accordingly.

We refined the discussion of Yeh & Lien (2009), clarified the problem formulation and business scope, and improved the dataset documentation.

We also worked on improving the project repository and its validation procedures.

The creation of CONTRIBUTIONS.md was discussed but has not yet been completed.

No model has been trained at this stage.

### Follow-up: success criterion

On November 25, James HIM also used Copilot to clarify the success criterion in the Week 1 report. The resulting wording compares models with the logistic regression baseline rather than treating Yeh and Lien (2009) as a directly comparable performance target. Fold-to-fold variability is descriptive and should not be treated as a formal significance test. This follow-up is included for traceability. The original Copilot request is preserved in the earlier repository history.

## Interaction 3 - Week 2, Step 1: Exploratory Data Analysis

Date: December 1, 2026
Author: James HIM
AI Tool: ChatGPT

### Original Prompt

On passe à la Week 2, étape 1 : analyse des données et prétraitement
(notebook 01_eda). Tu as déjà le contexte du projet (dataset UCI ID 350,
variables X1-X23, cible Y, 22,12 % de défauts, 56 doublons dont 21 motifs à
cibles contradictoires, codes 0 non documentés dans X3 et X4).

Règles pour cette étape :
- Python (pandas, scipy, statsmodels, scikit-learn, matplotlib, seaborn),
  random_state=42, code et commentaires en anglais.
- Exploration uniquement : n'ajuste (fit) aucun transformateur sur l'ensemble
  des données. Tout ce qui apprend des paramètres (scaler, encodeur, sélection,
  PCA) est défini dans un ColumnTransformer NON ajusté, pour être ajusté plus
  tard sur le train seul.
- N'invente aucun chiffre ni aucune référence ; si tu n'es pas sûr qu'une
  fonction ou un paramètre existe, dis-le.
- Distingue constat vérifiable / hypothèse / recommandation, et pour chaque
  choix donne justification, risque, alternative et vérification.
- Pas de conclusion causale.

Livre le code cellule par cellule, avec pour chacune ce qu'il faut regarder
dans la sortie :
a. Inspection : head, dtypes, valeurs manquantes, doublons.
b. Statistiques descriptives et distributions, globales et selon Y.
c. value_counts de X2, X3, X4 et X6-X11 : signale les codes non documentés
   (n'affirme rien sans ces comptages) et propose plusieurs traitements avec
   leurs risques.
d. Anomalies : factures négatives, factures supérieures à la limite, outliers
   par IQR (sans suppression automatique).
e. Déséquilibre : décris-le sans l'exagérer ; rappelle la PR-AUC d'un
   classifieur aléatoire à ce taux.
f. Corrélations (Spearman) et VIF sur X12-X17 et X18-X23, avec des
   graphiques lisibles (axes, échelle, unités).
g. Tests univariés avec vérification des hypothèses : chi² (effectifs
   attendus ≥ 5, sinon test alternatif) ; pour les numériques, normalité puis
   Mann-Whitney, avec taille d'effet ; correction des tests multiples.
h. Doublons : analyse et recommandation justifiée, avec risque pour la
   validation.
i. ColumnTransformer non ajusté, justifié étape par étape (encodage X2-X4,
   statut de remboursement ordinal ou numérique, scaling, montants asymétriques).
j. 3 à 5 features ligne par ligne (utilisation, ratio paiement/facture,
   nombre de mois en retard) : formule, intérêt financier, gestion de la
   division par zéro, risque de fuite.
k. Réduction de dimension : utile ou non, et comment l'évaluer sans fuite.

Termine par "Où tu pourrais te tromper / ce que nous devons vérifier nous-mêmes".
Ne passe pas aux étapes suivantes.

### AI Response

ChatGPT created the `notebooks/01_eda.ipynb` exploratory notebook for Week 2,
Step 1. It computes the requested summaries and statistical checks from the
retrieved dataset, displays proposed engineered features without using them to
train a model, and defines (but does not fit) a preprocessing `ColumnTransformer`.
No model training or later project step was performed.

### Verification and Critical Review

The notebook was executed end to end in the project environment. It retrieved
30,000 rows with 23 features, reproduced a 22.12% positive-class rate, counted
56 repeated predictor rows, and found 21 repeated predictor patterns with
conflicting targets. The unfitted-state check confirmed that the
`ColumnTransformer` was not fitted. Code 0 in X3/X4 and repayment-status
semantics still require confirmation against the dataset documentation. A
post-run review also identified version-dependent VIF intercept handling; the
notebook now adds a constant explicitly, with current statsmodels 0.15.0 results
preserved within floating-point precision.

### Our Decision

We will review the generated tables, plots, and test outputs against the
dataset documentation before deciding how to encode categories, handle
duplicate predictor patterns, or use engineered features. No preprocessing
transformer has been fitted and no model has been trained.

## Interaction 4 - Week 2, Step 2: Split and Validation Plan

Date: December 1, 2026
Author: James HIM
AI Tool: ChatGPT

### Original Prompt

Étape 2 de la Week 2 : plan d'apprentissage et de test (notebook 02_split_baseline).
Tu as le contexte du projet. Voici nos décisions issues de l'EDA :
- Doublons : toutes les lignes conservées; split groupé (groupes = hash de la
  ligne de features).
- Codes X3/X4 : code 0 conservé comme catégorie distincte; X6-X11 numériques.
- Features retenues : aucune pour la baseline.
Ne remets pas ces décisions en cause sans me dire comment les vérifier.

Règles : Python + scikit-learn, random_state=42, code et commentaires en anglais.
Aucun transformateur n'est ajusté avant le split. Le jeu de test n'est utilisé
qu'une seule fois, à la fin. N'invente aucun chiffre ni aucune référence ;
si tu doutes d'une fonction ou d'un paramètre sklearn, dis-le.
Distingue constat / hypothèse / recommandation ; pour chaque choix donne
justification, risque, alternative et vérification.

Livre le code cellule par cellule :
a. Split 80/20 stratifié (seed 42). Vérifie par assert que les proportions de
   Y sont proches dans train et test, et qu'il n'y a pas de chevauchement d'index.
b. CV stratifiée à 5 plis sur le train uniquement.
c. Doublons : risque s'ils sont à cheval sur train/test ou entre folds. Compare
   StratifiedKFold et StratifiedGroupKFold (groupes = hash de la ligne de
   features) et recommande l'un des deux avec leurs limites.
d. Liste au moins 5 façons concrètes d'introduire une fuite de données dans CE
   projet, chacune avec une vérification exécutable (assert ou test).
e. Plan de contrôle du sur-apprentissage et du sous-apprentissage : écart
   train/CV et courbes d'apprentissage (code inclus).
f. Explique ce que ce dataset ne permet pas de tester (changement de période
   économique, un seul mois de cible) et l'impact sur nos conclusions.

Termine par "Où tu pourrais te tromper / ce que nous devons vérifier
nous-mêmes". Ne passe pas à la baseline.

Note: placeholders in the original template were completed using the team's
confirmed decisions from the follow-up clarification.

### Decision Clarification

The user confirmed the following decisions after the initial prompt:
- Keep all rows, including repeated feature patterns and the 21 patterns with
  contradictory target labels; do not delete duplicate rows automatically.
- Use feature-row hashes as groups for both train/holdout and CV splits, and
  compare with an ungrouped stratified split to measure the structural difference.
- Preserve code 0 as a distinct nominal level in X3/X4; keep X6-X11 numeric
  provisionally, pending codebook verification.
- Retain no engineered row-level features for now.

### AI Response

ChatGPT created `notebooks/02_split_baseline.ipynb` with a grouped stratified
80/20 holdout, an ungrouped split comparator, five-fold train-only CV
comparisons, executable leakage checks, and deferred train/CV and learning
curve diagnostic code. No estimator was fitted and no baseline was run.

### Verification and Critical Review

The notebook was executed end to end. The grouped holdout had 24,000 training
rows and 6,000 holdout rows, with no shared feature groups and closely matched
class proportions. The ungrouped comparator shared feature groups across its
partitions; the ordinary `StratifiedKFold` comparison also split repeated
patterns across folds, while `StratifiedGroupKFold` did not. All assertions
passed and the preprocessing `ColumnTransformer` remained unfitted. These
structural checks do not establish temporal generalization or prove that
holdout metrics will be used only once in a later modeling step.

### Our Decision

We will keep all observations and use the grouped split and grouped CV as the
primary evaluation plan. The ungrouped results are retained only as a
structural comparison, not for model selection. We will verify category
semantics from the UCI codebook before final encoding. No baseline model has
been trained.

### Follow-up decisions

ChatGPT asked how to handle repeated feature rows, category codes, and derived
features. The user confirmed that all rows stay and identical feature rows are
grouped by their feature-row hash; X3/X4 code 0 stays a distinct category,
X6-X11 stay numeric, and no derived features are retained for the baseline.

### Follow-up: local execution on December 2

The later saved outputs from Leyan's notebook 02 show 24,001 training rows and 5,999 holdout rows, with zero shared feature groups. The earlier 24,000/6,000 split is a historical result, not the current split. The ungrouped comparator shares 15 feature groups, covering 31 rows. Both the revised baseline and AutoML notebooks reproduce the current grouped split. The cause of the difference from the earlier execution has not been isolated; package versions and the exact split must be controlled for reproducibility.

## Interaction 5 - Week 2, Step 3: Baseline and Calibration

Date: December 1, 2026
Author: James HIM
AI Tool: ChatGPT

### Original Prompt

Étape 3 de la Week 2 : baseline et calibration (même notebook).
On garde le split et la CV de l'étape précédente, tels qu'on les a validés.
Mêmes règles : tout prétraitement dans un Pipeline, rien d'ajusté hors CV,
test non utilisé, pas de chiffre ni de référence inventés.

Livre le code cellule par cellule :
a. DummyClassifier (strategy="prior") comme plancher.
b. Pipeline LogisticRegression : one-hot pour X2-X4, scaling du numérique,
   comparaison avec et sans class_weight="balanced", choix de C par CV sur le
   train uniquement. Explique chaque choix de configuration.
c. Résultats de CV : moyenne ± écart-type de ROC-AUC, PR-AUC
   (average_precision), recall, precision, F1 et Brier score, avec rappel de la
   PR-AUC d'un classifieur aléatoire à 22,12 % de défauts. Pas d'accuracy seule.
d. Calibration : courbe de calibration et Brier score. Si tu proposes
   CalibratedClassifierCV, il reste à l'intérieur de la CV.
e. Seuil de décision choisi sur les prédictions out-of-fold avec une matrice de
   coûts paramétrable (coût FN = c × coût FP), c étant une hypothèse de notre
   part. Montre l'effet de plusieurs valeurs de c.
f. Ne touche pas au jeu de test.
g. Benchmarks : AUCUN chiffre ni titre d'article de mémoire. Donne uniquement
   des mots-clés Google Scholar et les critères à comparer (protocole, split,
   métrique) avant de rapprocher nos résultats d'une publication.

Termine par "Où tu pourrais te tromper / ce que nous devons vérifier
nous-mêmes". Ne passe pas à l'AutoML.

### AI Response

ChatGPT extended `notebooks/02_split_baseline.ipynb` with a prior dummy and
LogisticRegression pipelines, comparing unweighted and balanced class weights.
Each outer grouped fold selects C by inner grouped CV; metrics and calibration
use outer out-of-fold predictions. Cost-sensitive thresholds are explored over
explicitly hypothetical FN/FP cost ratios. The holdout is not used for model
evaluation, and no AutoML step is performed.

### Verification and Critical Review

The complete notebook ran successfully using the validated Step 2 split and
grouped folds. It produced one outer OOF prediction per training row, fold
metrics for both LogisticRegression settings and the prior dummy, calibration
curves, Brier scores, and threshold sensitivity outputs. The test partition was
not passed to model fitting, tuning, calibration, threshold selection, or
metric computation. The reported CV results are from nested, training-only
grouped validation; selected-threshold OOF costs are training-side selection
criteria and not an independent performance estimate.

### Our Decision

We will review the class-weight, calibration, and cost-sensitivity results
before choosing a final configuration. The FN/FP ratios are illustrative
hypotheses pending business justification. The holdout remains reserved for one
final evaluation after the pipeline and decision threshold are frozen. No
AutoML has been run.

### Follow-up decisions

In a later AutoML-threshold follow-up, ChatGPT asked which FN/FP cost ratio
should be frozen. The user selected c = 5 as a working assumption not validated
by business data; c = 1, 2, and 10 remain sensitivity scenarios.

## Interaction 6 - Cleaning the Week 2 baseline notebook

Date: December 1, 2026
Author: James HIM
AI Tool: ChatGPT

### Original Prompt

Nettoie, harmonise et vérifie le notebook ci-joint. Tout est en anglais
académique. Règle absolue : ne change NI la logique, NI le split, NI les seeds,
NI les paramètres, NI les résultats. Si une modification risque de changer un
résultat, ne la fais pas et signale-la-moi.

PASSE 1 - NETTOYAGE
1. Supprime toute section "Où tu pourrais te tromper / ce que nous devons
   vérifier nous-mêmes" (ou équivalent) et tout plan de recherche
   bibliographique.
2. Supprime les "Look at:" et toute phrase adressée à nous ("you", "tu") ou à
   des parties prenantes.
3. Supprime les répétitions, le code mort, les SimpleImputer sur colonnes sans
   valeur manquante (remplace par un assert sur l'absence de NaN, si cela ne
   change aucun résultat) et les commentaires qui paraphrasent la ligne.
4. Réécris chaque cellule markdown en 2 à 3 phrases : choix, raison, limite.
   Un titre clair par section, numérotation cohérente. print() courts.
5. Remplace toute vérification codée en dur ("passed": True) par un vrai
   calcul. Appelle toute fonction annoncée mais jamais appelée (sur le train
   seul) ou retire l'annonce. Retire ou reformule en hypothèse toute
   affirmation non appuyée par une sortie du notebook.

Scope clarification: the requested target was `notebooks/02_split_baseline.ipynb`
only; the other project files were out of scope for that cleanup.

### AI Response

The requested cleanup was applied to `notebooks/02_split_baseline.ipynb`.
Markdown was rewritten, the unused training-diagnostics function and its
imports were removed, imputers were replaced by an explicit missing-value
assertion, and the hardcoded leakage-check result was changed to a computed
check. The split, seeds, C grid, class-weight options, and thresholds were
preserved.

### Verification and Critical Review

The notebook JSON and Python cell syntax were validated. The notebook was
executed in memory; its training-only grouped-CV metrics matched the previously
recorded baseline, and no holdout model score was computed. After the user
asked not to rerun the long notebook, subsequent checks were limited to file
and structure checks.

### Our Decision

Retain the clearer explanations and executable checks. The removal of the training diagnostics during cleanup was reconsidered on December 2, when explicit training-versus-validation average precision comparisons were restored without scoring the holdout.

## Additional Week 2 AI-assisted work — implementation review and reporting

Date: December 2, 2026  
Author: Leyan VERY  
AI Tool: ChatGPT

### Scope of assistance (summary, not a verbatim prompt)

Following the initial development by James, Leyan continued the existing workflow in ChatGPT and supplied the three notebooks for review, revision and interpretation. The exchanges were iterative rather than a single formal methodological prompt. The established constraints were to retain the grouped validation protocol, fit learned preprocessing within the training folds, use actual experimental results and reserve the holdout for final evaluation. Routine requests to continue or transfer files are not treated as separate high-stakes prompts.

### AI-assisted changes

- Revised the explanatory Markdown in notebook 01 without intending to change its Python calculations.
- Restored explicit training-versus-validation average precision diagnostics in notebook 02 and extended them to the AutoML candidates in notebook 03.
- Reviewed baseline consistency across notebooks and replaced a memory-intensive threshold calculation with a sorted-probability approach.
- Disabled final holdout scoring by default in notebook 03.
- Assisted with interpretation of the saved statistical outputs, model metrics, calibration, cost sensitivity and preliminary literature comparisons.
- Drafted the English Week 2 report and revised its layout in response to Leyan's feedback. Also assisted with the team contributions document and the organization of this prompt log.

James's December 1 follow-up cleanup exchanges also removed the redundant AutoML builder script and self-check sections from the notebooks while retaining the relevant methodological limitations. Those exchanges are summarized here rather than reproduced as separate prompts.

### Verification and Critical Review

Leyan executed the revised notebooks locally and provided the saved `.ipynb` files for AI-assisted review. The recorded outputs contain 12, 14 and 11 executed code cells respectively, with no error outputs. The EDA confirms 30,000 observations, 23 predictors, 22.12% defaults, 56 repeated predictor rows beyond the first occurrence and 21 repeated patterns with conflicting labels. Its preprocessing object remains unfitted.

The saved baseline outputs report a mean outer-fold average precision of 0.5117 for unweighted logistic regression and 0.5077 for balanced logistic regression. Notebook 03 reproduces these baseline scores. Histogram Gradient Boosting with engineered features achieves 0.5634 (ROC-AUC 0.7874), the highest mean validation average precision among the tested candidates. The mean training-to-validation average precision gaps are 0.0048 for the unweighted logistic baseline, 0.0495 for this Gradient Boosting candidate and 0.1431 for Random Forest with engineered features. These are exploratory diagnostics, not formal significance tests or proof that underfitting is absent.

Notebook 03 records that final holdout evaluation was skipped; the code sets `RUN_FINAL_HOLDOUT = False`. The threshold cost ratio of five remains a hypothetical scenario. Costs optimized on out-of-fold predictions are not independent estimates of deployment cost.

The saved outputs contain 810 runtime warning occurrences in notebook 02 and 2,070 in notebook 03. Finite prediction checks passed, but the warnings have not been independently resolved. The AI reported checking equivalence of the revised threshold calculation on simulated data; the team has not independently repeated that equivalence test. The recorded package versions include scikit-learn 1.6.1 and statsmodels 0.14.6 on Leyan's execution; they differ from versions reported earlier by James.

The report is based on the saved notebook outputs, not on invented experimental metrics. Its layout was reviewed and revised, and the final Word file was placed in the local repository. Published-study comparisons remain provisional because evaluation protocols differ; the students must be able to defend the sources and methodology.

### Our Decision

Retain unweighted logistic regression as the reference baseline and treat Histogram Gradient Boosting as the leading provisional candidate for Week 3. Keep the final holdout reserved, investigate numerical warnings and reproducibility, and verify feature definitions and financial assumptions before final model selection. AI assistance in code, analysis, writing and documentation is disclosed; no independent student verification is claimed for checks that were only reported by the AI.
