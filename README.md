# Task 4 – Explain Unfamiliar Code (`vigenere_cipher.py`)

**AI-Assisted Code Analysis, Verification, Flowchart Documentation & Critical Review**

---

## Internship Task Description

> *"Pick an open-source file you do not understand. Use AI to explain it, then write your own explanation and a diagram. Mark where the AI explanation was wrong or vague."*

This repository completes **Internship Task 4** by selecting a genuine open-source Python file, generating and analyzing an AI explanation, verifying every claim against the live code, writing an independent beginner-friendly explanation, creating a Mermaid flowchart, and documenting genuine gaps/mistakes found in the AI explanation.

---

## Selected Open-Source Source & License

- **Original Repository:** [TheAlgorithms/Python](https://github.com/TheAlgorithms/Python)
- **Original Source File:** [`ciphers/vigenere_cipher.py`](https://github.com/TheAlgorithms/Python/blob/master/ciphers/vigenere_cipher.py)
- **Preserved Local Copy:** [`source_code/vigenere_cipher.py`](source_code/vigenere_cipher.py) *(unmodified)*
- **Original License:** **MIT License** — see [`source_code/LICENSE.md`](source_code/LICENSE.md) *(Copyright (c) 2016–2022 TheAlgorithms and contributors)*
- **Attribution Notice:** I did **not** write `vigenere_cipher.py`. It is preserved here strictly for educational analysis under the MIT License.

---

## Why This File Was Selected

- **Genuine & Well-Known Open Source:** From one of the most popular beginner-friendly Python algorithm repositories on GitHub.
- **Rich Python Logic in 66 Lines:** Combines user `input()`, wrapper functions, a shared translation engine, a `for` loop, Python 3.10+ `match/case`, modular arithmetic (`% 26`), string searching (`.find()`), case checking (`.isupper()` / `.islower()`), list joining, and doctests.
- **Real Edge Cases to Investigate:** Ideal for testing whether an AI explanation catches subtle behaviors around key characters, key-index advancement, and missing input validation.

---

## What the Code Does

`vigenere_cipher.py` implements the **Vigenère cipher**, a classic encryption method that shifts each English letter (`A–Z` or `a–z`) forward (to encrypt) or backward (to decrypt) based on the letters of a repeating keyword, while leaving spaces, digits, and punctuation unchanged.

---

## Project Documentation Map (How Reviewers Can Explore This Work)

| File | Purpose |
| --- | --- |
| [`source_code/vigenere_cipher.py`](source_code/vigenere_cipher.py) | Exact preserved original open-source Python file (66 lines) |
| [`source_code/LICENSE.md`](source_code/LICENSE.md) | Preserved MIT License from `TheAlgorithms/Python` |
| [`AI_CODE_EXPLANATION.md`](AI_CODE_EXPLANATION.md) | Initial AI-generated line-by-line explanation of the code |
| [`AI_EXPLANATION_REVIEW.md`](AI_EXPLANATION_REVIEW.md) | Side-by-side verification marking accurate parts and 4 genuine AI mistakes/gaps |
| [`MY_OWN_CODE_EXPLANATION.md`](MY_OWN_CODE_EXPLANATION.md) | Independent beginner-friendly explanation in plain English with a step-by-step trace |
| [`DIAGRAM.md`](DIAGRAM.md) | Standalone Mermaid flowchart and detailed block-by-block explanation |
| [`LINKEDIN_POST_DRAFT.md`](LINKEDIN_POST_DRAFT.md) | Draft LinkedIn post ready for review before publishing |

---

## Summaries of Explanations

### 1. AI Explanation Summary
In [`AI_CODE_EXPLANATION.md`](AI_CODE_EXPLANATION.md), the AI correctly explained the Vigenère cipher concept, the roles of `main()`, `encrypt_message()`, `decrypt_message()`, and `translate_message()`, modulo `26` wrap-around, case preservation, and `"".join(translated)`. However, it also made several unverified assumptions and vague statements.

### 2. My Own Explanation Summary
In [`MY_OWN_CODE_EXPLANATION.md`](MY_OWN_CODE_EXPLANATION.md), I explained the code from a beginner's perspective using a 26-hour clock analogy, broke down all 4 functions, and traced the real example `"Hello, World! 2026"` with key `"KEY"` step by step to show how letter casing, punctuation, and `key_index` wrapping actually behave.

---

## Program Flow Diagram

```mermaid
flowchart TD
    Start(["Start Program (__main__)"]) --> Main["Call main()"]
    Main --> Input["Input: message, key, mode"]
    Input --> CheckMode{"Does mode start with 'e' or 'd'?"}

    CheckMode -- "'e' (Encrypt)" --> Enc["Call encrypt_message(key, message)"]
    CheckMode -- "'d' (Decrypt)" --> Dec["Call decrypt_message(key, message)"]
    CheckMode -- "Other input" --> ModeErr["No else branch: prints header then raises UnboundLocalError"]

    Enc --> Trans["Call translate_message(key, message, mode)"]
    Dec --> Trans

    Trans --> Init["Initialize translated = [], key_index = 0, key = key.upper()"]
    Init --> Loop{"More characters (symbol) in message?"}

    Loop -- "No" --> Join["Return ''.join(translated)"]
    Join --> Output["Print Encrypted/Decrypted message"]
    Output --> End(["End Program"])

    Loop -- "Yes" --> Find["num = LETTERS.find(symbol.upper())"]
    Find --> IsLetter{"Is num != -1 (A-Z letter)?"}

    IsLetter -- "No (space, digit, symbol)" --> KeepChar["Append original symbol to translated"]
    KeepChar --> Loop

    IsLetter -- "Yes" --> MatchMode{"match mode"}
    MatchMode -- "encrypt" --> AddShift["num += LETTERS.find(key[key_index])"]
    MatchMode -- "decrypt" --> SubShift["num -= LETTERS.find(key[key_index])"]

    AddShift --> Wrap["num %= len(LETTERS) (wrap 0..25)"]
    SubShift --> Wrap

    Wrap --> KeepCase{"Was symbol uppercase?"}
    KeepCase -- "Yes" --> AppendUpper["Append LETTERS[num]"]
    KeepCase -- "No" --> AppendLower["Append LETTERS[num].lower()"]

    AppendUpper --> AdvanceKey["key_index += 1; reset to 0 if key_index == len(key)"]
    AppendLower --> AdvanceKey
    AdvanceKey --> Loop
```

*(Full block-by-block breakdown is available in [`DIAGRAM.md`](DIAGRAM.md).)*

---

## AI Explanation Mistakes & Corrections

Comparing [`AI_CODE_EXPLANATION.md`](AI_CODE_EXPLANATION.md) against `source_code/vigenere_cipher.py` and live Python runs uncovered **4 genuine issues** (fully documented in [`AI_EXPLANATION_REVIEW.md`](AI_EXPLANATION_REVIEW.md)):

1. **Alphanumeric Key Assumption:** The AI claimed the program accepts alphanumeric keys, echoing the prompt (`Enter key [alphanumeric]: `). In reality, digits in `key` return `-1` from `LETTERS.find()`, silently shifting letters by `-1` during encryption (`encrypt_message('A1', 'BB')` → `'BA'`), and an empty key raises `IndexError`.
2. **`key_index` Advancement:** The AI vaguely stated `key_index` advances *"for each character processed."* In reality, it advances **only** for `A–Z` letters inside `if num != -1:`, not for spaces, digits, or punctuation.
3. **Unhandled Invalid `mode` in `main()`:** The AI missed that `main()` has no `else:` branch; entering `'x'` prints `Xed message:` and crashes with `UnboundLocalError`.
4. **Silent Fallback in `match mode:`:** Calling `translate_message()` with an unknown `mode` (e.g., `"other"`) hits no `case _:` and silently returns the original text unchanged.

---

## Verification & How to Run the Code

- **Dependencies:** Python **3.10 or higher** (uses `match/case`; tested on **Python 3.14**). No third-party packages required.

### 1. Run Built-in Doctests
```bash
python -m doctest source_code/vigenere_cipher.py -v
```
**Observed Result:** `2 passed. Test passed.` (`encrypt_message` and `decrypt_message`).

### 2. Run Interactive Encryption & Decryption
```bash
python source_code/vigenere_cipher.py
```
**Verified Examples:**
- **Encrypt:** Message `Hello, World! 2026`, Key `KEY`, Mode `e` → `Rijvs, Uyvjn! 2026`
- **Decrypt:** Message `Rijvs, Uyvjn! 2026`, Key `KEY`, Mode `d` → `Hello, World! 2026`

---

## What I Learned

- How to read an unfamiliar open-source file systematically by tracing constants, wrapper functions, and the core processing loop.
- How `str.find()`, modulo wrap-around (`% 26`), and Python 3.10+ `match/case` work in practice.
- Why AI code explanations must always be verified directly against the source code and tested with edge-case inputs rather than accepted at face value.

---

## References & Acknowledgements

- Original source code by **TheAlgorithms and contributors**: [TheAlgorithms/Python (`ciphers/vigenere_cipher.py`)](https://github.com/TheAlgorithms/Python/blob/master/ciphers/vigenere_cipher.py), licensed under the **MIT License**.
- Flow diagram rendered using GitHub-supported **Mermaid** syntax.
