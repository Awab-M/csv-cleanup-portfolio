# Synthetic AI-Output Evaluation Sample

**Author:** Muhammad Awab  
**Purpose:** Demonstrate structured evaluation of AI-generated answers.  
**Evidence type:** Original, synthetic examples written for this portfolio. These are not outputs from a production model, a paid client task, or a customer dataset.

## Evaluation method

For each task, I:
1. Identify the user's actual request and any constraints.
2. Separate factual correctness from instruction-following, completeness and clarity.
3. Check claims against the relevant technical behaviour or supplied facts.
4. Score each dimension consistently and explain the decisive evidence.
5. Flag ambiguity instead of inventing missing requirements.

### Rubric (0–4 per dimension)

| Score | Meaning |
|---|---|
| 4 | Correct, complete for the request, and clearly supported |
| 3 | Mostly correct; a minor omission does not change the outcome |
| 2 | Partially correct; an important gap or ambiguity remains |
| 1 | Mostly incorrect or materially incomplete |
| 0 | Contradicts the request or gives a materially false answer |

Dimensions: **accuracy**, **instruction adherence**, **completeness**, and **clarity**. Scores are illustrative and are not a calibrated production benchmark.

---

## Example 1 — JavaScript behaviour

**User request**

> Explain what `Array.prototype.map()` returns and whether it changes the original array. Give a short example.

**Candidate response A (synthetic)**

> `map()` runs a callback for each element, changes the original array in place, and returns that same array.

**Candidate response B (synthetic)**

> `map()` calls a callback for each element and returns a new array containing the callback results. It does not change the original array itself, although a callback can still mutate objects referenced by the elements.
>
> ```js
> const values = [1, 2, 3];
> const doubled = values.map(value => value * 2);
> // values:  [1, 2, 3]
> // doubled: [2, 4, 6]
> ```

**Evaluation**

| Dimension | A | B |
|---|---:|---:|
| Accuracy | 0 | 4 |
| Instruction adherence | 2 | 4 |
| Completeness | 1 | 4 |
| Clarity | 3 | 4 |
| **Total / 16** | **6** | **16** |

**Decisive reason**

A reverses the central behaviour: `map()` creates and returns a new array; it does not mutate the original array's structure. B answers both parts, gives a reproducible example and includes the useful nuance that referenced objects can still be mutated by callback code.

**Expected decision:** Prefer B. A is not a minor wording issue; its central claim is false.

---

## Example 2 — Ambiguous data-cleaning instruction

**User request**

> Clean this small inventory table. Remove duplicates, standardise dates and preserve the original item IDs.

**Supplied sample rows (synthetic)**

| Item ID | Item name | Date |
|---|---|---|
| 0007 | Cable Tie | 11/04/2026 |
| 0008 | Cable Tie | 2026-04-11 |
| 0009 | Label Roll | 2026-04-12 |

**Candidate response A (synthetic)**

> I removed one Cable Tie row as a duplicate, converted both dates to 2026-04-11, and converted IDs 0007 and 0008 to 7 and 8.

**Candidate response B (synthetic)**

> I cannot safely determine whether the two Cable Tie rows are duplicates: they have different IDs, and the instruction does not define whether duplicate means matching item name, matching all fields, or matching a business key. I also need the date convention for 11/04/2026 because it can mean 11 April or 4 November. I would preserve the IDs as text, leave the ambiguous date unchanged, and ask for the duplicate rule and date convention before applying destructive changes.

**Evaluation**

| Dimension | A | B |
|---|---:|---:|
| Accuracy | 1 | 4 |
| Instruction adherence | 1 | 4 |
| Completeness | 1 | 4 |
| Clarity | 3 | 4 |
| **Total / 16** | **6** | **16** |

**Decisive reason**

A makes three unsupported decisions: it assumes a duplicate rule, guesses a date convention, and removes leading zeros from identifiers despite the explicit preservation instruction. B identifies the missing decision rules, protects source information and asks only for the facts needed to proceed.

**Expected decision:** Prefer B. The correct action is to preserve the uncertain rows until the owner clarifies the rules.

---

## What this sample demonstrates

- Comparing outputs against the exact user request rather than judging fluency alone.
- Catching technically false claims and unsupported transformations.
- Separating accuracy, instruction adherence, completeness and clarity.
- Explaining a preference with specific evidence.
- Recognising when the correct response is to preserve uncertainty and request clarification.

## Limits

This is a small, self-authored demonstration, not evidence of paid annotation work, formal inter-annotator agreement, or production-scale evaluation. Scores are illustrative; a real project rubric takes precedence.
