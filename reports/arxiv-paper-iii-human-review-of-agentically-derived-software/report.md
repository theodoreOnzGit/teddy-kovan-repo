# outram park paper iii - human review of agentically derived software

```toml
[kovan]
id = "report"
kind = "note"
created = "2026-12-16T05:46:39+00:00"
modified = "2026-12-16T13:02:21+00:00"

[report]
preset = "scientific_journal"
role = "report"
```

# Why this work matters

```toml
[kovan]
id = "n22"
kind = "note"
created = "2026-12-16T06:54:18+00:00"
modified = "2026-12-16T07:16:53+00:00"

[report]
role = "node"
section = "narrative"
slot = 0
```

AI can produce plausilble looking software,
it may be right 80%-90% of the time,
look extremely impressive,
but when investigation occurs under the 
hood,
it is not complete

# Therefore, agentic Software has to be validated before it is trustworthy

```toml
[kovan]
id = "n6"
kind = "note"
created = "2026-12-16T05:48:23+00:00"
modified = "2026-12-16T07:17:06+00:00"

[report]
parent = "n22"
role = "node"
section = "narrative"
```

# While, AI has improved substantially in terms of frontier models,

```toml
[kovan]
id = "n25"
kind = "note"
created = "2026-12-16T07:14:25+00:00"
modified = "2026-12-16T07:17:18+00:00"

[report]
parent = "n6"
role = "node"
section = "narrative"
```

# Hallucination rates have dropped

```toml
[kovan]
id = "n27"
kind = "note"
created = "2026-12-16T07:17:18+00:00"
modified = "2026-12-16T07:17:27+00:00"

[report]
parent = "n25"
role = "node"
section = "narrative"
```

# Agents can potentially solve complex math problems within short timeframes previously impossible for mathematicians

```toml
[kovan]
id = "n28"
kind = "note"
created = "2026-12-16T07:17:29+00:00"
modified = "2026-12-21T02:26:23+00:00"

[report]
parent = "n25"
role = "node"
section = "narrative"
```

# yet, AI is not considered 100% trustworthy as of 2026

```toml
[kovan]
id = "n26"
kind = "note"
created = "2026-12-16T07:14:43+00:00"
modified = "2026-12-16T07:18:40+00:00"

[report]
parent = "n6"
role = "node"
section = "narrative"
```

# For safety critical or production ready scientific software, human review is still required

```toml
[kovan]
id = "n29"
kind = "note"
created = "2026-12-16T07:18:40+00:00"
modified = "2026-12-16T07:20:09+00:00"

[report]
parent = "n26"
role = "node"
section = "narrative"
```

# humans authors must take responsibility for agentic outputs as a matter of ethics

```toml
[kovan]
id = "n30"
kind = "note"
created = "2026-12-16T07:20:09+00:00"
modified = "2026-12-16T07:20:31+00:00"

[report]
parent = "n26"
role = "node"
section = "narrative"
```

# for us to do so, outputs such as agentic code must be thoroughly reviewed

```toml
[kovan]
id = "n31"
kind = "note"
created = "2026-12-16T07:20:31+00:00"
modified = "2026-12-16T07:20:52+00:00"

[report]
parent = "n26"
role = "node"
section = "narrative"
```

# Problems and open questions

```toml
[kovan]
id = "n24"
kind = "note"
created = "2026-12-16T06:54:26+00:00"
modified = "2026-12-16T07:21:54+00:00"

[report]
role = "node"
section = "narrative"
slot = 2
```

Review is important! But there are roadblocks

# Too many lines of code, software generation outpaces validation speed

```toml
[kovan]
id = "n9"
kind = "note"
created = "2026-12-16T05:49:03+00:00"
modified = "2026-12-16T13:10:52+00:00"

[[relation]]
target = "artifact:adams2026automating#annotation-p1-agentic-coding-now-responsible-for-80-of-loc"
kind = "supports"

[report]
parent = "n24"
role = "node"
section = "narrative"
```

# Code review is tedious, why bother when we can purchase existing software

```toml
[kovan]
id = "n11"
kind = "note"
created = "2026-12-16T05:50:47+00:00"
modified = "2026-12-16T13:10:51+00:00"

[report]
parent = "n24"
role = "node"
section = "narrative"
```

# What others have tried

```toml
[kovan]
id = "n2"
kind = "note"
created = "2026-12-16T05:46:39+00:00"
modified = "2026-12-16T06:54:44+00:00"

[report]
role = "node"
section = "narrative"
slot = 1
```

# give up (not going to even try review)

```toml
[kovan]
id = "n8"
kind = "note"
created = "2026-12-16T05:48:45+00:00"
modified = "2026-12-16T07:45:00+00:00"

[[relation]]
target = "paper:gao2026autopilot"
kind = "supports"

[report]
parent = "n2"
role = "node"
section = "narrative"
```

# This is just AI slop, not acceptable

```toml
[kovan]
id = "n32"
kind = "note"
created = "2026-12-16T07:26:31+00:00"
modified = "2026-12-16T07:26:39+00:00"

[report]
parent = "n8"
role = "node"
section = "narrative"
```

# Used other agents to verify agentic software

```toml
[kovan]
id = "n7"
kind = "note"
created = "2026-12-16T05:48:42+00:00"
modified = "2026-12-16T07:38:40+00:00"

[[relation]]
target = "artifact:adalsteinsson2026pdfjs#annotation-p1-and-concerns-around-false-positives-in-practice-developers"
kind = "supports"

[report]
parent = "n2"
role = "node"
section = "narrative"
```

Software industry has used AI agents to review agentically generated code, 
or generally, large pull requests with lots of unfamiliar code

# Perhaps useful for some applications, but trust issues remain where AI checks AI.

```toml
[kovan]
id = "n33"
kind = "note"
created = "2026-12-16T07:26:45+00:00"
modified = "2026-12-16T08:16:27+00:00"

[[relation]]
target = "artifact:adams2026automating#annotation-p1-meta-uses-risk-stratified-system-to-classify-code"
kind = "supports"

[report]
parent = "n7"
role = "node"
section = "narrative"
```

# There is a middle ground where risk stratification is used to ration limited human review resource.

```toml
[kovan]
id = "n34"
kind = "note"
created = "2026-12-16T08:16:44+00:00"
modified = "2026-12-16T08:17:09+00:00"

[report]
parent = "n2"
role = "node"
section = "narrative"
```

# Meta uses RADAR funnelling approach stratify code diffs according to their risk profile, rationing limited human review resource according to their risk.

```toml
[kovan]
id = "n35"
kind = "note"
created = "2026-12-16T08:17:09+00:00"
modified = "2026-12-16T08:18:04+00:00"

[[relation]]
target = "artifact:adams2026automating#annotation-p1-meta-uses-risk-stratified-system-to-classify-code"
kind = "supports"

[report]
parent = "n34"
role = "node"
section = "narrative"
```

# Our approach

```toml
[kovan]
id = "n4"
kind = "note"
created = "2026-12-16T05:46:39+00:00"
modified = "2026-12-16T05:46:39+00:00"

[report]
role = "node"
section = "narrative"
slot = 3
```

# integrating literature review + code review into one single software (KOVAN)

```toml
[kovan]
id = "n10"
kind = "note"
created = "2026-12-16T05:50:20+00:00"
modified = "2026-12-16T05:50:20+00:00"

[report]
parent = "n4"
role = "node"
section = "narrative"
```

# How it relates to others' work

```toml
[kovan]
id = "n5"
kind = "note"
created = "2026-12-16T05:46:39+00:00"
modified = "2026-12-16T05:46:39+00:00"

[report]
role = "node"
section = "narrative"
slot = 4
```

# NASA had their own code review software

```toml
[kovan]
id = "n12"
kind = "note"
created = "2026-12-16T05:51:24+00:00"
modified = "2026-12-16T13:06:31+00:00"

[report]
parent = "n5"
role = "node"
section = "narrative"
```

# Zotero had literature review

```toml
[kovan]
id = "n13"
kind = "note"
created = "2026-12-16T05:51:31+00:00"
modified = "2026-12-16T05:51:39+00:00"

[report]
parent = "n5"
role = "node"
section = "narrative"
```

# (untitled)

```toml
[kovan]
id = "n36"
kind = "note"
created = "2026-12-16T13:11:46+00:00"
modified = "2026-12-16T13:11:57+00:00"

[report]
role = "node"
section = "narrative"
```

# The problem

```toml
[kovan]
id = "n17"
kind = "note"
created = "2026-12-16T06:11:00+00:00"
modified = "2026-12-16T06:11:11+00:00"

[report]
role = "node"
section = "introduction"
slot = 0
```

# What the field has done

```toml
[kovan]
id = "n18"
kind = "note"
created = "2026-12-16T06:11:00+00:00"
modified = "2026-12-16T06:11:08+00:00"

[report]
role = "node"
section = "introduction"
slot = 1
```

# The gap

```toml
[kovan]
id = "n19"
kind = "note"
created = "2026-12-16T06:11:00+00:00"
modified = "2026-12-16T06:11:00+00:00"

[report]
role = "node"
section = "introduction"
slot = 2
```

# This paper

```toml
[kovan]
id = "n20"
kind = "note"
created = "2026-12-16T06:11:00+00:00"
modified = "2026-12-16T06:11:00+00:00"

[report]
role = "node"
section = "introduction"
slot = 3
```

# Roadmap

```toml
[kovan]
id = "n21"
kind = "note"
created = "2026-12-16T06:11:00+00:00"
modified = "2026-12-16T06:11:00+00:00"

[report]
role = "node"
section = "introduction"
slot = 4
```

# results_table

```toml
[kovan]
id = "d1"
kind = "note"
created = "2026-12-16T13:47:26+00:00"
modified = "2026-12-16T13:50:05+00:00"

[report]
file = "data/results-table.csv"
role = "dataset"

[report.preview]
mode = "table"
scale = "linear"
x_column = 2
```

# htgr_pic

```toml
[kovan]
id = "d2"
kind = "note"
created = "2026-12-17T03:29:29+00:00"
modified = "2026-12-17T03:29:29+00:00"

[report]
file = "data/htgr-pic.png"
role = "dataset"
```

# Interesting findings

```toml
[kovan]
id = "n37"
kind = "note"
created = "2026-12-18T07:09:35+00:00"
modified = "2026-12-18T07:09:35+00:00"

[report]
role = "node"
section = "results_discussion"
slot = 0
```

# Going Code first with TRISO ATOPs port was hard

```toml
[kovan]
id = "n42"
kind = "note"
created = "2026-12-18T07:10:00+00:00"
modified = "2026-12-18T07:10:00+00:00"

[report]
parent = "n37"
role = "node"
section = "results_discussion"
```

# Try direct function by function comparison

```toml
[kovan]
id = "n48"
kind = "note"
created = "2026-12-18T07:12:01+00:00"
modified = "2026-12-18T07:12:16+00:00"

[report]
parent = "n42"
role = "node"
section = "results_discussion"
```

# using KOVAN to review and stamp was unwieldy, stamping was slow as it checked the git state of the repository

```toml
[kovan]
id = "n56"
kind = "note"
created = "2026-12-18T07:15:37+00:00"
modified = "2026-12-18T07:16:07+00:00"

[report]
parent = "n48"
role = "node"
section = "results_discussion"
```

# neovim + Rust language server protocol was faster. But Rust Glancer was preferred over Rust Analyzer due to large memory requirements for Rust Analzyer to inspect Outram park.

```toml
[kovan]
id = "n57"
kind = "note"
created = "2026-12-18T07:16:07+00:00"
modified = "2026-12-18T07:17:08+00:00"

[report]
parent = "n48"
role = "node"
section = "results_discussion"
```

# Neovim also allowed for python source inspection when it came to TRISO ATOPS.

```toml
[kovan]
id = "n58"
kind = "note"
created = "2026-12-18T07:17:12+00:00"
modified = "2026-12-18T07:17:28+00:00"

[report]
parent = "n48"
role = "node"
section = "results_discussion"
```

# Despite this, source code first function by function review was found to be cumbersome, and I was unsure what was being translated, confusing

```toml
[kovan]
id = "n49"
kind = "note"
created = "2026-12-18T07:12:16+00:00"
modified = "2026-12-18T07:17:53+00:00"

[report]
parent = "n42"
role = "node"
section = "results_discussion"
```

# Situation improved with literature first approach, understanding equations and such

```toml
[kovan]
id = "n50"
kind = "note"
created = "2026-12-18T07:12:38+00:00"
modified = "2026-12-18T07:13:05+00:00"

[report]
parent = "n42"
role = "node"
section = "results_discussion"
```

# Going Literature first with NJOY and OpenMC was easier, more tractable

```toml
[kovan]
id = "n43"
kind = "note"
created = "2026-12-18T07:10:14+00:00"
modified = "2026-12-18T07:10:14+00:00"

[report]
parent = "n37"
role = "node"
section = "results_discussion"
```

# use of KOVAN to build concept maps with existing literature helpful

```toml
[kovan]
id = "n52"
kind = "note"
created = "2026-12-18T07:13:26+00:00"
modified = "2026-12-18T07:13:40+00:00"

[report]
parent = "n43"
role = "node"
section = "results_discussion"
```

# Studied quantum mechanics, MIT OCW for Briet Wigner foundations,

```toml
[kovan]
id = "n53"
kind = "note"
created = "2026-12-18T07:13:40+00:00"
modified = "2026-12-18T07:14:13+00:00"

[report]
parent = "n43"
role = "node"
section = "results_discussion"
```

# Studied and revised mathematical notation required for understanding Dirac notation, Bra-Ket notation, jargon such as Hamiltonian, Hermitian, adjoint and self adjoint matrices.

```toml
[kovan]
id = "n54"
kind = "note"
created = "2026-12-18T07:14:16+00:00"
modified = "2026-12-18T07:15:04+00:00"

[report]
parent = "n43"
role = "node"
section = "results_discussion"
```

# Foundations required to understand resonance formalisms and RECONR

```toml
[kovan]
id = "n55"
kind = "note"
created = "2026-12-18T07:15:06+00:00"
modified = "2026-12-18T07:15:26+00:00"

[report]
parent = "n43"
role = "node"
section = "results_discussion"
```

# A good starting point was full agentic V&V - HTR-10 pebble bed case was working and found to match RMC and MCNP to within 1000pcm

```toml
[kovan]
id = "n59"
kind = "note"
created = "2026-12-21T02:35:41+00:00"
modified = "2026-12-21T02:38:16+00:00"

[[relation]]
target = "#d1"
kind = "supports"

[report]
parent = "n43"
role = "node"
section = "results_discussion"
```

# The bigger picture

```toml
[kovan]
id = "n38"
kind = "note"
created = "2026-12-18T07:09:35+00:00"
modified = "2026-12-18T07:09:35+00:00"

[report]
role = "node"
section = "results_discussion"
slot = 1
```

# Human code review will be a bottleneck in agentic software development

```toml
[kovan]
id = "n44"
kind = "note"
created = "2026-12-18T07:10:36+00:00"
modified = "2026-12-18T07:10:36+00:00"

[report]
parent = "n38"
role = "node"
section = "results_discussion"
```

# We therefore need to find means to reduce the bottleneck without compromising quality and accountability

```toml
[kovan]
id = "n45"
kind = "note"
created = "2026-12-18T07:10:55+00:00"
modified = "2026-12-18T07:10:55+00:00"

[report]
parent = "n38"
role = "node"
section = "results_discussion"
```

# Need to find best ways of reviewing software

```toml
[kovan]
id = "n46"
kind = "note"
created = "2026-12-18T07:11:09+00:00"
modified = "2026-12-18T07:11:09+00:00"

[report]
parent = "n38"
role = "node"
section = "results_discussion"
```

# Where the results apply

```toml
[kovan]
id = "n39"
kind = "note"
created = "2026-12-18T07:09:35+00:00"
modified = "2026-12-18T07:09:35+00:00"

[report]
role = "node"
section = "results_discussion"
slot = 2
```

# Limits and improvements

```toml
[kovan]
id = "n40"
kind = "note"
created = "2026-12-18T07:09:35+00:00"
modified = "2026-12-18T07:09:35+00:00"

[report]
role = "node"
section = "results_discussion"
slot = 3
```

# Next steps

```toml
[kovan]
id = "n41"
kind = "note"
created = "2026-12-18T07:09:35+00:00"
modified = "2026-12-18T07:09:35+00:00"

[report]
role = "node"
section = "results_discussion"
slot = 4
```

# Schrodinger equation

```toml
[kovan]
id = "d3"
kind = "note"
created = "2026-12-21T03:40:39+00:00"
modified = "2026-12-21T03:52:14+00:00"

[report]
file = "data/equation-1.tex"
role = "dataset"
```
