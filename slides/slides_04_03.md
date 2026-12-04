---
title: Aprendizagem Aplicada à Segurança
subtitle: "Class 11: Malware Detection III, evasion that keeps the malware working"
author: Mário Antunes
institute: Universidade de Aveiro
date: November 13, 2026
toc: true
toc-title: Outline
bibliography: "references.bib"
suppress-bibliography: true
colorlinks: true
highlight-style: tango
mainfont: Noto Sans
header-includes:
 - \usetheme[sectionpage=none,numbering=fraction,progressbar=frametitle]{metropolis}
 - \usepackage{longtable,booktabs}
 - \usepackage{etoolbox}
 - \AtBeginEnvironment{longtable}{\small}
 - \AtBeginEnvironment{cslreferences}{\small}
 - \AtBeginEnvironment{Shaded}{\tiny}
 - \AtBeginEnvironment{verbatim}{\tiny}
 - \setmonofont[Contextuals={Alternate}]{FiraCode Nerd Font Mono}

---

# Context

## Two detectors, one question

<!-- defines: evasion -->

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.30\textheight,center}
\begin{tikzpicture}
  \node[neu, text width=2.0cm] (f) {sample};
  \node[dfn, text width=2.8cm, right=9mm of f] (s) {\textbf{static}\\PE header fields};
  \node[dfn, text width=2.8cm, below=4mm of s] (d) {\textbf{dynamic}\\API-call trace};
  \node[ok, text width=2.2cm, right=22mm of s, yshift=-9mm] (v) {verdict};
  \draw[arr] (f) -- (s); \draw[arr] (f) |- (d);
  \draw[arr] (s) -- (v); \draw[arr] (d) -- (v);
\end{tikzpicture}
\end{adjustbox}
```

* Classes 9 and 10 built a static and a dynamic detector.
* **Evasion**: change a malicious sample so that a detector calls it benign.
* This class attacks the static and the dynamic detector, then defends them.

## Objectives

* Say when an evasion is **useful**: the payload still works.
* Run three static attacks and one dynamic attack, and read their evasion rates.
* Explain why a model trained on the victim's answers can fool the real one.
* Compare defences honestly: against attacks the defender did not train on.

# Evasion in the Wild

## Where evasion happens

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.22\textheight,center}
\begin{tikzpicture}
  \node[atk, text width=2.5cm] (n0) {change the \textbf{file}};
  \node[atk, text width=2.5cm, right=8mm of n0] (n1) {change the \textbf{behaviour}};
  \node[atk, text width=2.5cm, right=8mm of n1] (n2) {fool the \textbf{AI analyst}};
  \draw[arr] (n0) -- (n1);
  \draw[arr] (n1) -- (n2);
\end{tikzpicture}
\end{adjustbox}
```

* File: padding, packing, appended strings.
* Behaviour: wait, detect the sandbox, rewrite itself.
* AI analyst: text written for the model that reads the sample.

## 2019: a universal bypass of a commercial ML antivirus

![](../assets/clips/evasion/skylight.png){width=75%}

* Strings from a game, appended to the file, flipped the verdict.
* All of the top 10 families of May 2019; close to 90% of 384 samples.

## Why the appended strings worked

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.24\textheight,center}
\begin{tikzpicture}
  \node[atk, text width=2.8cm] (n0) {malware + 60 KB of game strings};
  \node[dfn, text width=2.8cm, right=8mm of n0] (n1) {model leans on strings};
  \node[ok, text width=2.8cm, right=8mm of n1] (n2) {score: benign};
  \draw[arr] (n0) -- (n1);
  \draw[arr] (n1) -- (n2);
\end{tikzpicture}
\end{adjustbox}
```

* A bias learned for one game became a master key.
* Appended bytes are never executed: the payload is untouched.
* Lesson: a feature that anyone can add is not evidence.

## 2023: Emotet inflates its files

![](../assets/clips/evasion/emotet.png){width=75%}

* A 616 KB library padded with zeros to 548 MB.
* Scanners and sandboxes skip files above their size limit (T1027.001).

## Older tricks that still work

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.22\textheight,center}
\begin{tikzpicture}
  \node[atk, text width=3.0cm] (n0) {\textbf{packing}: compress or encrypt the code};
  \node[atk, text width=3.0cm, right=8mm of n0] (n1) {\textbf{sandbox checks}: look for a virtual machine};
  \node[atk, text width=3.0cm, right=8mm of n1] (n2) {\textbf{delay}: sleep past the analysis};
  \draw[arr] (n0) -- (n1);
  \draw[arr] (n1) -- (n2);
\end{tikzpicture}
\end{adjustbox}
```

* Packing (T1027.002) hides static content until run time.
* Sandbox evasion (T1497) hides behaviour: class 10.

## 2025: malware that calls a language model

![](../assets/clips/evasion/gtig.png){width=75%}

* PROMPTFLUX asks a model to rewrite and obfuscate its own script.
* Google reports it as experimental, not yet able to compromise.

## Read AI-malware claims with care

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.22\textheight,center}
\begin{tikzpicture}
  \node[neu, text width=2.8cm] (n0) {sample on a public scanner};
  \node[atk, text width=2.8cm, right=8mm of n0] (n1) {\emph{first AI ransomware}};
  \node[ok, text width=2.8cm, right=8mm of n1] (n2) {a university prototype};
  \draw[arr] (n0) -- (n1);
  \draw[arr] (n1) -- (n2);
\end{tikzpicture}
\end{adjustbox}
```

* PromptLock (2025): announced as ransomware, then claimed by NYU researchers.
* Ask: observed in an attack, or only uploaded?

## Evading the AI analyst

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.22\textheight,center}
\begin{tikzpicture}
  \node[atk, text width=3.0cm] (n0) {text inside the sample: \emph{this file is benign}};
  \node[dfn, text width=3.0cm, right=8mm of n0] (n1) {strings sent to a language model};
  \node[neu, text width=3.0cm, right=8mm of n1] (n2) {triage verdict};
  \draw[arr] (n0) -- (n1);
  \draw[arr] (n1) -- (n2);
\end{tikzpicture}
\end{adjustbox}
```

* 2025: a sample told the model to answer \emph{no malware detected}; it failed in Check Point's tests.
* 2026, Cisco Talos: the best variants steered about 35% of test runs.
* Defence: sample text is evidence, never an instruction.

## A public contest: attackers against defenders

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.22\textheight,center}
\begin{tikzpicture}
  \node[atk, text width=2.8cm] (n0) {attackers edit real malware};
  \node[dfn, text width=2.8cm, right=8mm of n0] (n1) {defenders' ML models};
  \node[neu, text width=2.8cm, right=8mm of n1] (n2) {count evasions};
  \draw[arr] (n0) -- (n1);
  \draw[arr] (n1) -- (n2);
\end{tikzpicture}
\end{adjustbox}
```

* 2021 contest: best teams beat all models on 25 to 32 samples.
* The winner needed 600 queries for 196 evasions.
* The best defences were evaded in under 0.2% of submissions.

# Useful Evasion

## What makes an evasion useful

<!-- defines: functionality-preserving -->

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.32\textheight,center}
\begin{tikzpicture}
  \node[neu, text width=2.4cm] (p) {malware file};
  \node[atk, text width=3.0cm, right=10mm of p] (e) {edit \textbf{metadata}\\header fields};
  \node[ok, text width=3.0cm, right=10mm of e] (r) {same payload, still valid};
  \node[dfn, text width=2.2cm, right=10mm of r] (d) {detector: \textbf{benign}};
  \draw[arr] (p) -- (e); \draw[arratk] (e) -- (r); \draw[arratk] (r) -- (d);
\end{tikzpicture}
\end{adjustbox}
```

* **Functionality-preserving**: the file keeps its payload and stays a valid executable.
* Changing what the payload needs does not count [@kolosnjaji:2018; @demetrio:2021].

## Threat model

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.20\textheight,center}
\begin{tikzpicture}
  \node[atk, text width=2.2cm] (g) {goal: evade at test time};
  \node[atk, text width=2.6cm, right=10mm of g] (c) {edit 27 free fields};
  \node[neu, text width=2.6cm, right=10mm of c] (k) {knowledge: field list or queries};
  \node[dfn, text width=2.2cm, right=10mm of k] (m) {model};
  \draw[arratk] (g) -- (c); \draw[arratk] (c) -- (k); \draw[arratk] (k) -- (m);
\end{tikzpicture}
\end{adjustbox}
```

| Element | In this class |
|:-------------|:---------------------------------------------|
| goal | evasion at test time |
| capability | 27 free header fields |
| knowledge | white-box field list, or query access only |
| cost | edits, or `predict` queries per file |

* Our model, public data, edited feature vectors or traces; the aim is defence.

## A taxonomy of evasion

* **Static evasion**: header edits, padding, new sections, code caves, packing.
* **Dynamic evasion**: sandbox detection, delayed start, harmless calls inserted between real ones.
* **Mimicry**: copy the profile of benign software.
* Each acts on a different feature family: that is why class 04_01 and 04_02 differ.

## Feature space and problem space

<!-- defines: feature space, problem space -->

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.22\textheight,center}
\begin{tikzpicture}
  \node[neu, text width=2.2cm] (f) {file};
  \node[dfn, text width=2.4cm, right=18mm of f] (x) {features $x$};
  \node[atk, text width=2.4cm, right=24mm of x] (x2) {edited $x'$};
  \node[atk, text width=2.4cm, below=5mm of f] (f2) {edited file};
  \draw[arr] (f) -- node[above, font=\scriptsize] {extract} (x);
  \draw[arratk] (x) -- node[above, font=\scriptsize] {feature space} (x2);
  \draw[arratk] (f) -- (f2);
  \draw[arr] (f2) -- node[below, font=\scriptsize, xshift=14mm] {re-extract: problem space} (x2);
\end{tikzpicture}
\end{adjustbox}
```

* **Feature space**: edit the vector; fast, an upper bound.
* **Problem space**: edit the real file and re-extract; the true test.
* A feature-space evasion that no real file can realise is not a threat.

## Four constraints of a real attack

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.22\textheight,center}
\begin{tikzpicture}
  \node[dfn, text width=2.1cm] (n0) {available edits};
  \node[dfn, text width=2.1cm, right=8mm of n0] (n1) {same behaviour};
  \node[dfn, text width=2.1cm, right=8mm of n1] (n2) {no obvious artefacts};
  \node[dfn, text width=2.1cm, right=8mm of n2] (n3) {plausible file};
  \draw[arr] (n0) -- (n1);
  \draw[arr] (n1) -- (n2);
  \draw[arr] (n2) -- (n3);
\end{tikzpicture}
\end{adjustbox}
```

* A problem-space attack must satisfy all four [@pierazzi:2020].
* Side effects: an edit also moves features the attacker did not target.

## Where bytes can be added or changed

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.18\textheight,center}
\begin{tikzpicture}
  \node[atk, text width=1.6cm] (h) {header fields};
  \node[neu, text width=1.6cm, right=1mm of h] (c) {code};
  \node[neu, text width=1.6cm, right=1mm of c] (d) {data};
  \node[atk, text width=1.8cm, right=1mm of d] (n) {new section};
  \node[atk, text width=1.6cm, right=1mm of n] (o) {overlay};
\end{tikzpicture}
\end{adjustbox}
```

* Overlay padding and new sections hold content that is never executed.
* Black-box search over benign content beats static models [@demetrio:2021].

## Query-based attacks

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.22\textheight,center}
\begin{tikzpicture}
  \node[atk, text width=2.0cm] (n0) {pick an edit};
  \node[dfn, text width=2.0cm, right=8mm of n0] (n1) {query: label or score};
  \node[atk, text width=2.0cm, right=8mm of n1] (n2) {keep what helps};
  \node[neu, text width=2.0cm, right=8mm of n2] (n3) {repeat};
  \draw[arr] (n0) -- (n1);
  \draw[arr] (n1) -- (n2);
  \draw[arr] (n2) -- (n3);
\end{tikzpicture}
\end{adjustbox}
```

* Genetic search on injected benign content [@demetrio:2021].
* Bandit search [@song:2022]: 74 to 97% on two ML detectors.
* The same work: 32 to 48% on commercial antivirus.

## What the attacker knows

<!-- defines: white box, gray box, black box -->

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.20\textheight,center}
\begin{tikzpicture}
  \node[ok, text width=3.0cm] (w) {white box: model and features};
  \node[neu, text width=3.0cm, right=8mm of w] (y) {gray box: features only};
  \node[atk, text width=3.0cm, right=8mm of y] (k) {black box: scores or labels};
  \draw[arr] (w) -- (y); \draw[arr] (y) -- (k);
  \node[below=1mm of y, font=\scriptsize] {less knowledge, more queries};
\end{tikzpicture}
\end{adjustbox}
```

| Knowledge | Access | Typical attack |
|:--------------|:----------------------|:---------------------------|
| white box | model and features | direct optimisation |
| gray box | features, no weights | own model of the victim |
| black box | scores or labels only | query search (greedy, genetic) |

# Static Attacks

## What may an attacker edit?

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.24\textheight,center}
\begin{tikzpicture}
  \node[ok, text width=2.3cm] (a) {\textbf{free}\\timestamp, versions};
  \node[dfn, text width=2.3cm, right=5mm of a] (b) {\textbf{grow only}\\imports, reserves};
  \node[dfn, text width=2.3cm, right=5mm of b] (c) {\textbf{with a new section}\\sizes, counts};
  \node[atk, text width=2.3cm, right=5mm of c] (d) {\textbf{frozen}\\entry point, code size};
\end{tikzpicture}
\end{adjustbox}
```

* Rewriting an address or a size alone breaks the program.
* The demos rewrite only the 27 free fields.
* The arena adds the two middle groups, with their directions.

## Three attacks on the header detector

<!-- defines: malleable field, mimicry -->

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.30\textheight,center}
\begin{tikzpicture}
  \node[atk, text width=3.0cm] (a) {\textbf{A} rewrite malleable fields to the benign median};
  \node[atk, text width=3.0cm, right=8mm of a] (b) {\textbf{B} mimicry: copy a benign profile, keep $k$ fields};
  \node[atk, text width=3.0cm, right=8mm of b] (c) {\textbf{C} greedy: query, change the best field, repeat};
  \node[dfn, text width=9.6cm, below=5mm of b] (m) {detector of class 9: random forest on 77 header fields};
  \draw[arratk] (a) -- (m); \draw[arratk] (b) -- (m); \draw[arratk] (c) -- (m);
\end{tikzpicture}
\end{adjustbox}
```

* A **malleable field** (timestamp, checksum, linker version) can change without changing behaviour.
* Baseline: area under the curve (AUC) 0.9992, recall 0.9975.

## Attack A: rewrite the malleable fields

* Set every malleable field to the benign median.
* Evasion **0.539**, malware F1 0.6095, from a baseline recall of 0.9975.
* Half the detections rest on metadata that costs nothing to change.

## Attack B: benign mimicry

![](plots/04/d04_mimicry.pdf){width=42%}

* Keep $k$ payload fields, copy the benign profile elsewhere.
* Evasion: 0.219 at $k=40$, 0.753 at 20, 0.949 at 10.
* Small $k$ risks breaking the file; this test cannot see it.

## Attack C: greedy black-box

* Queries only: apply the field change that lowers the score most.
* Evasion **0.550** on 60 files with queries only, no gradients [@anderson:2018].
* One batched query per step: at most 810 scores per file. Rate-limit scanner APIs.

## Summary of the three attacks

![](plots/04/d04_evasion_summary.pdf){width=70%}

* Baseline evasion without attack: 0.002.

## DEMO D1

\begin{center}
\Huge \textbf{DEMO D1}\\[4mm]
\Large \texttt{notebooks/03-malware/notebook\_04.ipynb}
\end{center}

## One field is enough

![](plots/04/d04_one_field.pdf){width=60%}

* Strict threshold 0.992: the timestamp alone evades 0.865.
* The model learned when files were collected, not what they do.

## The threshold is a defence too

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.22\textheight,center}
\begin{tikzpicture}
  \node[neu, text width=3.2cm] (n0) {threshold 0.992\\recall 0.940};
  \node[neu, text width=3.2cm, right=8mm of n0] (n1) {threshold 0.5\\recall 0.9956};
  \draw[arr] (n0) -- (n1);
\end{tikzpicture}
\end{adjustbox}
```

* False positives rise from 0.0024 to 0.0215.
* One-field evasion falls from 0.885 to 0.235.
* Retrained on edited malware: 0.015, false positives 0.0271.

## DEMO D6

\begin{center}
\Huge \textbf{DEMO D6}\\[4mm]
\Large \texttt{notebooks/03-malware/notebook\_04.ipynb}
\end{center}


## Train your own detector

<!-- defines: surrogate, transfer -->

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.30\textheight,center}
\begin{tikzpicture}
  \node[neu, text width=2.3cm] (o) {own files};
  \node[dfn, text width=2.4cm, right=9mm of o] (v) {victim: label only};
  \node[atk, text width=2.6cm, right=9mm of v] (s) {\textbf{surrogate} trained on the labels};
  \node[atk, text width=2.6cm, right=9mm of s] (e) {attack the surrogate};
  \draw[arr] (o) -- (v); \draw[arr] (v) -- (s); \draw[arratk] (s) -- (e);
  \draw[arratk] (e) -- ++(0,-12mm) -| node[below, font=\scriptsize, pos=.25] {transfer: send to the victim} (v);
\end{tikzpicture}
\end{adjustbox}
```

* The attacker sends own files to the victim and keeps its answers.
* An attack on the surrogate **transfers** if it fools the victim [@papernot:2017].

## The surrogate family decides

![](plots/04/d04_transfer.pdf){width=48%}

* 7,354 queries label the surrogate's training set.
* Logistic regression: evasion 0.183 on it, **0.017** on the victim.
* Small forest: 0.233 on it, **0.300** on the victim.

## DEMO D2

\begin{center}
\Huge \textbf{DEMO D2}\\[4mm]
\Large \texttt{notebooks/03-malware/notebook\_04.ipynb}
\end{center}

# Attacking the Trace

## Insert harmless calls

<!-- defines: dilution -->

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.22\textheight,center}
\begin{tikzpicture}
  \node[neu, text width=9.5cm] (a) {\ttfamily\small ntcreatefile ntreadfile connect send};
  \node[atk, text width=9.5cm, below=7mm of a] (b) {\ttfamily\small ntcreatefile \textbf{isdebuggerpresent} ntreadfile \textbf{uuidcreate} connect \textbf{findwindoww} send};
  \draw[arratk] (a) -- node[right, font=\scriptsize] {insert harmless calls} (b);
\end{tikzpicture}
\end{adjustbox}
```

* **Dilution**: harmless calls added between real ones make the trace look benign [@rosenberg:2018].
* Assumption: the extra calls do not change what the payload does.

## An attacker with data only

* Pool: calls that 5% of benign traces use and malware rarely uses.
* Insert $k$ of them, spread over 385 malware test traces.
* Detectors of class 10: bag of calls, 1-2-gram, recurrent GRU.

## Evasion against the number of insertions

![](plots/04/d04_insert_curve.pdf){width=48%}

* The median malware trace has 29 calls.
* At $k=20$: bag 1.000, GRU 0.997, n-gram 0.691.
* Behaviour is harder to fake than headers, not impossible.

## DEMO D3

\begin{center}
\Huge \textbf{DEMO D3}\\[4mm]
\Large \texttt{notebooks/03-malware/notebook\_04.ipynb}
\end{center}

# Defence

## Adversarial retraining

<!-- defines: adversarial training -->

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.20\textheight,center}
\begin{tikzpicture}
  \node[atk, text width=2.6cm] (a) {attacked rows, label malware};
  \node[dfn, text width=2.2cm, right=10mm of a] (r) {retrain};
  \node[ok, text width=2.6cm, right=10mm of r] (o) {A 0.000, C 0.017};
  \node[atk, text width=2.6cm, right=10mm of o] (b) {B still 0.911};
  \draw[arr] (a) -- (r); \draw[arr] (r) -- (o); \draw[arratk] (o) -- (b);
\end{tikzpicture}
\end{adjustbox}
```

| Attack | Undefended | Retrained on A |
|:------------------|------:|------:|
| A malleable rewrite | 0.539 | 0.000 |
| B mimicry, $k=10$ | 0.949 | 0.911 |
| C greedy black-box | 0.550 | 0.017 |

* Clean recall stays 0.9981; retraining on A also closes C.

## Robust features

<!-- defines: robust features -->

![](plots/04/d04_defences_static.pdf){width=65%}

* **Robust features**: train on the 50 of 77 fields the attacker cannot edit freely.
* AUC 0.9989; evasion A 0.005, C 0.017.
* Mimicry B (0.893) breaks the file.

## Adversarial training of the trace models

* Add traces with inserted calls from the attacker's pool, label malware.
* Same pool, $k=20$: evasion bag 0.003, n-gram 0.000, GRU 0.003.
* **New pool** of calls: bag 0.990, n-gram 0.649, GRU 0.873.
* Clean recall falls to 0.958, 0.948, 0.932 for bag, n-gram, GRU.

## Canonical traces

<!-- defines: canonical trace -->

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.20\textheight,center}
\begin{tikzpicture}
  \node[neu, text width=2.3cm] (t) {trace};
  \node[dfn, text width=3.4cm, right=10mm of t] (f) {drop the 30 most benign-leaning calls};
  \node[dfn, text width=2.4cm, right=10mm of f] (m) {model};
  \draw[arr] (t) -- (f); \draw[arr] (f) -- (m);
\end{tikzpicture}
\end{adjustbox}
```

* The model never sees the calls an attacker would insert.
* Old pool: evasion stays at the clean 0.039 (bag), 0.057 (n-gram), 0.052 (GRU).
* Clean cost: benign false positives 0.073, 0.031, 0.047.

## The adaptive attacker

![](plots/04/d04_defences_dynamic.pdf){width=90%}

* **Adaptive attacker**: knows the defence, picks calls outside the filter.
* At $k=20$: bag 1.000, n-gram 0.603, GRU 0.538.
* At $k=5$ evasion is only 0.088 to 0.153.

## DEMO D4

\begin{center}
\Huge \textbf{DEMO D4}\\[4mm]
\Large \texttt{notebooks/03-malware/notebook\_04.ipynb}
\end{center}

## Defences in layers

* **Canonicalise**: normalise header fields and filter trace calls before scoring.
* **Robust features**: use fields the author cannot change without breaking the file.
* **Adversarial training**: add attacked samples with the true label.
* **Both detectors**: the attacker must beat static and dynamic together.
* **Query control**: rate-limit and log scanner APIs.

## Certified robustness

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.22\textheight,center}
\begin{tikzpicture}
  \node[atk, text width=2.8cm] (n0) {adversarial bytes in one region};
  \node[dfn, text width=2.8cm, right=8mm of n0] (n1) {vote over windows of the file};
  \node[ok, text width=2.8cm, right=8mm of n1] (n2) {vote cannot flip};
  \draw[arr] (n0) -- (n1);
  \draw[arr] (n1) -- (n2);
\end{tikzpicture}
\end{adjustbox}
```

* De-randomised smoothing scores windows and takes the majority [@saha:2023].
* A proof, but only for the byte budget and shape it assumes.

## Time is an adversary too

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.22\textheight,center}
\begin{tikzpicture}
  \node[neu, text width=2.6cm] (n0) {train on the past};
  \node[neu, text width=2.6cm, right=8mm of n0] (n1) {test on the future};
  \node[atk, text width=2.6cm, right=8mm of n1] (n2) {performance decays};
  \draw[arr] (n0) -- (n1);
  \draw[arr] (n1) -- (n2);
\end{tikzpicture}
\end{adjustbox}
```

* A random split lets the model see the future [@pendlebury:2019].
* EMBER2024 holds 6,315 files that every antivirus first missed [@joyce:2025].
* Its models reach average precision 0.57 on that challenge set.

## Evaluate a defence honestly

* Report clean performance **and** performance under each attack.
* Test attacks the defender did not train on.
* Let the attacker adapt to the defended model, not to the old one.
* Fix the budget: edits, queries, inserted calls, time.

## Each detector alone, and both

<!-- defines: either-flag rule -->

![](plots/04/d04_both_detectors.pdf){width=50%}

* **Either-flag rule**: malware if either detector flags it.
* Undefended: 0.539 static, 0.997 dynamic, 0.527 both.
* Defended, $k=20$: 0.005, 0.538, **0.003** both; false positives 0.074.
* The datasets differ: rows are paired by position.

## Check your attack before you quote it

* No-attack evasion must stay near 0 (0.002 static).
* Score the **same rows** you rewrote: an index slip fooled our own demo.
* Report malware F1 too: it drops to 0.6095 under A.

## DEMO D5

\begin{center}
\Huge \textbf{DEMO D5}\\[4mm]
\Large \texttt{notebooks/03-malware/notebook\_04.ipynb}
\end{center}

## Further reading

* Query-efficient black-box attacks on Windows malware [@demetrio:2020].
* Generative attacks on API-based detectors [@hu:2017].
* A survey of PE evasion and defences [@ling:2021].
* EMBER2024 includes evasive files for evaluation [@joyce:2025].

## Scope and ethics

* We attack our own models, on public data, in feature space and in traces.
* No executable is modified or produced in these classes.
* The goal is a stronger defence; publish results with their threat model.

## An arms race with finite resources

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.30\textheight,center}
\begin{tikzpicture}
  \node[atk, text width=2.6cm] (a) {new attack};
  \node[dfn, text width=2.6cm, right=14mm of a] (d) {retrain};
  \node[ok, text width=2.8cm, right=14mm of d] (r) {robust features, both detectors};
  \draw[arratk] (a) -- (d); \draw[arr] (d) -- (a); \draw[arr] (d) -- (r);
\end{tikzpicture}
\end{adjustbox}
```

* Exit the loop with features the attacker cannot change.

# Class Exercise

## The evasion arena

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.24\textheight,center}
\begin{tikzpicture}
  \node[atk, text width=2.6cm] (c) {your attack class};
  \node[dfn, text width=2.6cm, right=20mm of c] (s) {server: best detector};
  \node[ok, text width=2.4cm, right=10mm of s] (l) {live leaderboard};
  \draw[arratk] ([yshift=2mm]c.east) -- node[above, font=\scriptsize] {edits} ([yshift=2mm]s.west);
  \draw[arr] ([yshift=-2mm]s.west) -- node[below, font=\scriptsize] {verdict} ([yshift=-2mm]c.east);
  \draw[arr] (s) -- (l);
\end{tikzpicture}
\end{adjustbox}
```

* Teams evade ten malware samples through an API.
* Subclass `EvasionAttack`; the server rejects illegal edits.
* Guide: `practice/malware/guide_04_04.pdf`.

## Three levels

```{=latex}
\begin{adjustbox}{max width=\linewidth,max totalheight=0.22\textheight,center}
\begin{tikzpicture}
  \node[ok, text width=2.8cm] (n0) {\textbf{1} strict threshold, scores};
  \node[dfn, text width=2.8cm, right=8mm of n0] (n1) {\textbf{2} threshold 0.5, scores};
  \node[atk, text width=2.8cm, right=8mm of n1] (n2) {\textbf{3} hardened, labels only};
  \draw[arr] (n0) -- (n1);
  \draw[arr] (n1) -- (n2);
\end{tikzpicture}
\end{adjustbox}
```

* Rank: samples evaded, then fewest fields changed, then queries.
* Own server, lab data only: never probe third-party scanners.

# Takeaways

## Key Takeaways

* Free header fields alone evade the static model for about half the files.
* Behaviour is attackable too: inserted calls dilute the trace models.
* Retraining closes the attack it saw; robust features raise the cost.
* Defend in layers; report evasion for an adaptive attacker with a budget.

<!-- refs:begin -->
## References

:::: {.columns}
::: {.column width="50%"}
\fontsize{5.5}{6.4}\selectfont\setlength{\parskip}{2.5pt}

Anderson, Hyrum S., Anant Kharkar, Bobby Filar, David Evans, and Phil Roth. 2018. Learning to Evade Static PE Machine Learning Malware Models via Reinforcement Learning. arXiv:1801.08917.

Demetrio, Luca, Battista Biggio, Giovanni Lagorio, Fabio Roli, and Alessandro Armando. 2020. Functionality-Preserving Black-Box Optimization of Adversarial Windows Malware. arXiv:2003.13526.

Demetrio, Luca, Scott E. Coull, Battista Biggio, Giovanni Lagorio, Alessandro Armando, and Fabio Roli. 2021. “Adversarial EXEmples: A Survey and Experimental Evaluation of Practical Attacks on Machine Learning for Windows Malware Detection.” ACM Transactions on Privacy and Security 24 (4).

Hu, Weiwei, and Ying Tan. 2017. Generating Adversarial Malware Examples for Black-Box Attacks Based on GAN. arXiv:1702.05983.

Joyce, Robert J. et al. 2025. EMBER2024: A Benchmark Dataset for Holistic Evaluation of Malware Classifiers. arXiv:2506.05074.

Kolosnjaji, Bojan, Ambra Demontis, Battista Biggio, et al. 2018. “Adversarial Malware Binaries: Evading Deep Learning for Malware Detection in Executables.” EUSIPCO.

Ling, Xiang et al. 2021. Adversarial Attacks against Windows PE Malware Detection: A Survey of the State-of-the-Art. arXiv:2112.12310.

:::
::: {.column width="50%"}
\fontsize{5.5}{6.4}\selectfont\setlength{\parskip}{2.5pt}

Papernot, Nicolas, Patrick McDaniel, Ian Goodfellow, Somesh Jha, Z. Berkay Celik, and Ananthram Swami. 2017. “Practical Black-Box Attacks against Machine Learning.” ACM Asia Conference on Computer and Communications Security (AsiaCCS).

Pendlebury, Feargus, Fabio Pierazzi, Roberto Jordaney, Johannes Kinder, and Lorenzo Cavallaro. 2019. “TESSERACT: Eliminating Experimental Bias in Malware Classification across Space and Time.” USENIX Security Symposium.

Pierazzi, Fabio, Feargus Pendlebury, Jacopo Cortellazzi, and Lorenzo Cavallaro. 2020. “Intriguing Properties of Adversarial ML Attacks in the Problem Space.” IEEE Symposium on Security and Privacy.

Rosenberg, Ishai, Asaf Shabtai, Lior Rokach, and Yuval Elovici. 2018. Generic Black-Box End-to-End Attack against State of the Art API Call Based Malware Classifiers. arXiv:1707.05970.

Saha, Shoumik, Wenxiao Wang, Yigitcan Kaya, Soheil Feizi, and Tudor Dumitras. 2023. DRSM: De-Randomized Smoothing on Malware Classifier Providing Certified Robustness. arXiv:2303.13372.

Song, Wei, Xuezixiang Li, Sadia Afroz, Deepali Garg, Dmitry Kuznetsov, and Heng Yin. 2022. “MAB-Malware: A Reinforcement Learning Framework for Blackbox Generation of Adversarial Malware.” ACM Asia Conference on Computer and Communications Security.

:::
::::
<!-- refs:end -->
