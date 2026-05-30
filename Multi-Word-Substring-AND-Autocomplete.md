# Multi-Word Substring AND Autocomplete

## Overview

DMIS uses a custom in-memory autocomplete filtering algorithm for searching institutions and users. It was introduced on **18 February 2022** (commit [`4bea801`](https://github.com/lk-gov-health-hiu/dmis/commit/4bea8019356c289e4df5dfccc0dbccda55617969)) and has been in continuous production use since then.

The algorithm solves a practical problem in health administration systems: users need to search hundreds of Sri Lankan government health institutions by name, but official names are long and complex (e.g., *"Office of the Provincial Director of Health Services, Southern Province"*), making prefix-based or single-fragment search impractical.

---

## The Problem

Standard autocomplete approaches fail here:

- **`startsWith`** — requires the user to know exactly how the name begins
- **`contains` (single string)** — returns too many results for common words like *"southern"* or *"hospital"* (potentially hundreds)
- **Fuzzy/ranked search** — introduces false positives and requires index infrastructure

Users remember fragments of names — not necessarily in the right order or from the beginning. They need a way to **narrow results progressively** by adding more words.

---

## The Algorithm

**Name used in codebase:** `completeInsOrUsersByWords`  
**Location:** [`LetterController.java`](https://github.com/lk-gov-health-hiu/dmis/blob/master/src/main/java/lk/gov/health/phsp/bean/LetterController.java)  
**Introduced:** 2022-02-18, commit [`4bea801`](https://github.com/lk-gov-health-hiu/dmis/commit/4bea8019356c289e4df5dfccc0dbccda55617969)

### Steps

1. Trim and split the user's query on whitespace → array of `words[]`
2. For each candidate (institution or user), check every word:
   - A word **matches** if it appears as a case-insensitive substring in *any* of the candidate's name fields
   - For institutions: `name`, `sname` (short name), `tname` (Tamil name)
   - For users: `name`, `code`, `person.name`
3. Include the candidate only if **all words match** (AND logic across words)
4. Sort results: "Personal" and "Other" pinned to top, remainder alphabetically

### Logic Summary

```
include candidate  ⟺  ∀ word ∈ query : ∃ field ∈ candidate.fields : field.contains(word)
```

- Words: **AND** (all must match)
- Fields per word: **OR** (any field can satisfy the word)

### Java Implementation (as committed 2022-02-18)

```java
public List<Nameable> completeInsOrUsersByWords(String nameQry) {
    List<Nameable> resIns = new ArrayList<>();
    if (nameQry == null || nameQry.trim().equals("")) return resIns;

    List<Institution> allIns = institutionApplicationController.getInstitutions();
    nameQry = nameQry.trim();
    String words[] = nameQry.split("\\s+");

    for (Institution i : allIns) {
        boolean allWordsMatch = true;
        for (String word : words) {
            boolean thisWordMatch = false;
            word = word.trim().toLowerCase();
            if (i.getName() != null && i.getName().toLowerCase().contains(word)) thisWordMatch = true;
            else if (i.getSname() != null && i.getSname().toLowerCase().contains(word)) thisWordMatch = true;
            else if (i.getTname() != null && i.getTname().toLowerCase().contains(word)) thisWordMatch = true;
            if (!thisWordMatch) allWordsMatch = false;
        }
        if (allWordsMatch) resIns.add(i);
    }
    // ... same logic for WebUser entries (publiclyListed only)
}
```

---

## Example

Given the institution *"Office of the Provincial Director of Health Services, Southern Province"*:

| User types | Result |
|---|---|
| `southern` | All ~49 Southern Province institutions |
| `southern director` | Only institutions containing both words → narrows to PDHS-level offices |
| `southern director health` | Further narrows to health directorate offices |

Each added word reduces the result set. Word order is irrelevant — `director southern` produces the same results as `southern director`.

---

## Comparison to Standard Techniques

| Technique | Word-order free | Substring | Hard AND filter | In-memory | Requires index |
|---|:---:|:---:|:---:|:---:|:---:|
| **This algorithm** | ✓ | ✓ | ✓ | ✓ | ✗ |
| Prefix / `startsWith` | ✗ | ✗ | ✓ | ✓ | ✗ |
| Single `contains` | ✓ | ✓ | ✗ | ✓ | ✗ |
| Fuzzy (Levenshtein) | ✓ | ✓ | ✗ (ranked) | ✓ (small) | ✗ |
| BM25 / TF-IDF | ✓ | ✓ | ✗ (ranked) | ✗ | ✓ |
| Trigram / n-gram | ✓ | ✓ | ✗ (ranked) | ✗ | ✓ |

The key distinction is **hard Boolean AND filtering** (no ranking, no false positives) combined with **in-memory operation** (no index required, responds on every keystroke).

---

## Production Context

- **System:** DMIS — Document Management Information System, Ministry of Health, Sri Lanka
- **Dataset:** ~1,962 institutions and users (as of 2026)
- **Use case:** Autocomplete for sender/recipient fields when recording, searching, and routing official correspondence
- **Deployed at:** [https://nchis.health.gov.lk/dmis/](https://nchis.health.gov.lk/dmis/)
- **In use since:** 18 February 2022 (verified by git history)

---

*This page documents the algorithm as evidence of its implementation and production use. A full academic treatment — including formal analysis, comparison to prior art, and evaluation — is published separately.*
