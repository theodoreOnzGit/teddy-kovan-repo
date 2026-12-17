# Research Narrative Guide: outram park paper iii - human review of agentically derived software

*Scientific Journal*

## Introduction

### The problem


### What the field has done


### The gap


### This paper


### Roadmap



## Narrative

Headlines, in order:

1. Why this work matters
2. Problems and open questions
3. What others have tried
4. Our approach
5. How it relates to others' work
6. (untitled)

### Why this work matters

AI can produce plausilble looking software,
it may be right 80%-90% of the time,
look extremely impressive,
but when investigation occurs under the 
hood,
it is not complete

- Therefore, agentic Software has to be validated before it is trustworthy
  - While, AI has improved substantially in terms of frontier models,
    - Hallucination rates have dropped
    - Agents can potentially solve complex math problems within short timeframes previously impossible for mathematicians
  - yet, AI is not considered 100% trustworthy as of 2026
    - For safety critical or production ready scientific software, human review is still required
    - humans authors must take responsibility for agentic outputs as a matter of ethics
    - for us to do so, outputs such as agentic code must be thoroughly reviewed

### Problems and open questions

Review is important! But there are roadblocks

- Too many lines of code, software generation outpaces validation speed
  - *supports*: artifact:adams2026automating#annotation-p1-agentic-coding-now-responsible-for-80-of-loc
- Code review is tedious, why bother when we can purchase existing software

### What others have tried

- give up (not going to even try review)
  - *supports*: paper:gao2026autopilot
  - This is just AI slop, not acceptable
- Used other agents to verify agentic software
  Software industry has used AI agents to review agentically generated code, 
  or generally, large pull requests with lots of unfamiliar code
  - *supports*: artifact:adalsteinsson2026pdfjs#annotation-p1-and-concerns-around-false-positives-in-practice-developers
  - Perhaps useful for some applications, but trust issues remain where AI checks AI.
    - *supports*: artifact:adams2026automating#annotation-p1-meta-uses-risk-stratified-system-to-classify-code
- There is a middle ground where risk stratification is used to ration limited human review resource.
  - Meta uses RADAR funnelling approach stratify code diffs according to their risk profile, rationing limited human review resource according to their risk.
    - *supports*: artifact:adams2026automating#annotation-p1-meta-uses-risk-stratified-system-to-classify-code

### Our approach

- integrating literature review + code review into one single software (KOVAN)

### How it relates to others' work

- NASA had their own code review software
- Zotero had literature review

### (untitled)



## Results (datasets)

- results_table (`data/results-table.csv`)
- htgr_pic (`data/htgr-pic.png`)
