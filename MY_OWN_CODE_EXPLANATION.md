# My Own Code Explanation: `vigenere_cipher.py`

> **Original File:** [`ciphers/vigenere_cipher.py`](https://github.com/TheAlgorithms/Python/blob/master/ciphers/vigenere_cipher.py) from [`TheAlgorithms/Python`](https://github.com/TheAlgorithms/Python) (MIT License).
> **Attribution:** I did not write this code. This is my own verified beginner-friendly explanation after reading and testing the original open-source file.

---

## 1. Introduction

For Task 4, I selected an open-source Python file called `vigenere_cipher.py` from the `TheAlgorithms/Python` repository. At first glance, terms like `LETTERS.find()`, `match mode:`, and `num %= len(LETTERS)` look unfamiliar to a beginner. After reading the 66 lines carefully, running the built-in doctests, and checking how edge cases behave, I wrote this explanation in plain English.

---

## 2. Purpose of the Selected Code

The program scrambles (**encrypts**) and unscrambles (**decrypts**) text messages using a secret keyword. Unlike a simple shift cipher where every letter shifts by the same fixed number, this program shifts each letter by a **different** number determined by the matching letter of the keyword. Spaces, numbers, and punctuation in the message are left untouched.

---

## 3. Explanation of Important Functions

1. **`main()` (Lines 4–17) — User Menu & Entry Point**
   Asks the user for three inputs (`message`, `key`, and `mode`), checks whether `mode` starts with `'e'` (encrypt) or `'d'` (decrypt), calls the right helper function, and prints the result. *(Note: Because there is no `else` branch, typing an invalid mode like `'x'` will crash on line 17 with `UnboundLocalError`.)*

2. **`encrypt_message(key, message)` (Lines 20–25) — Encrypt Shortcut**
   A small, easy-to-read helper function that takes a `key` and `message` and calls `translate_message(key, message, "encrypt")`. It also contains a doctest example.

3. **`decrypt_message(key, message)` (Lines 28–33) — Decrypt Shortcut**
   A matching helper function that calls `translate_message(key, message, "decrypt")`, plus a doctest example that reverses the encrypted message back to the original text.

4. **`translate_message(key, message, mode)` (Lines 36–62) — The Core Engine**
   Does all the real work. Instead of writing encryption and decryption loops twice, both helpers share this one function. It walks through `message` character by character, shifts letters forward or backward using `key`, keeps uppercase/lowercase intact, leaves non-letters untouched, and returns the completed string.

---

## 4. Line-by-Line Explanation of Important Sections

- **Line 1 (`LETTERS = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"`):** Creates an alphabet ruler where `'A'` is position `0`, `'B'` is `1`, ..., and `'Z'` is `25`.
- **Lines 9–14 (`if mode.lower().startswith("e"): ... elif mode.lower().startswith("d"):`):** Accepts `'e'`, `'E'`, `'encrypt'`, `'d'`, `'D'`, or `'decrypt'` by checking only the lowercase first letter.
- **Lines 37–39 (`translated = []`, `key_index = 0`, `key = key.upper()`):** Prepares an empty list to collect output characters, starts a pointer at the first letter of `key`, and turns `key` uppercase so it matches `LETTERS`.
- **Lines 41–43 (`for symbol in message:` and `num = LETTERS.find(symbol.upper())`):** Looks at one character at a time. `.find()` returns `0..25` if `symbol` is an English letter, or `-1` if it is a space, digit, or punctuation mark.
- **Lines 44–50 (`match mode:` and `num %= len(LETTERS)`):**
  - When encrypting, it **adds** the position of the current key letter (`key[key_index]`).
  - When decrypting, it **subtracts** it.
  - `% 26` (`len(LETTERS)`) wraps numbers around the alphabet like a clock (for example, `27 % 26 = 1` → `'B'`, and `-1 % 26 = 25` → `'Z'`).
- **Lines 52–55 (`if symbol.isupper(): ... elif symbol.islower():`):** Checks the original character's case so uppercase letters stay uppercase and lowercase letters stay lowercase.
- **Lines 57–59 (`key_index += 1` and `if key_index == len(key): key_index = 0`):** Moves to the next letter of `key` **only after encrypting/decrypting a real letter**, and loops back to index `0` when the key ends.
- **Lines 60–62 (`else: translated.append(symbol)` and `return "".join(translated)`):** Keeps spaces, digits, and symbols as-is (without moving `key_index`), then glues all characters in the list into one string.

---

## 5. Working Principle

Think of the alphabet `A–Z` as numbers `0–25` arranged on a 26-hour clock:
- Each letter of your **key** tells you how many steps to turn the clock hand (`A = 0`, `B = 1`, ..., `K = 10`, `E = 4`, `Y = 24`).
- **Encrypting** turns the hand **forward** (`+`) and wraps past `25` using `% 26`.
- **Decrypting** turns the hand **backward** (`-`) by the exact same steps, returning to the original letter.
- **Important limitation I discovered:** Because `LETTERS` only contains `A–Z`, the key must contain **letters only** (even though the prompt says `[alphanumeric]`), and the key cannot be empty.

---

## 6. Step-by-Step Execution Flow

1. Run `python source_code/vigenere_cipher.py`.
2. Python sees `if __name__ == "__main__":` (Line 65) and calls `main()`.
3. `main()` asks for `message`, `key`, and `mode`.
4. `main()` routes `"e..."` to `encrypt_message()` or `"d..."` to `decrypt_message()`.
5. That function calls `translate_message(key, message, mode)`.
6. `translate_message()` loops over each `symbol` in `message`:
   - If `symbol` is a letter (`num != -1`): shift using `key[key_index]`, wrap with `% 26`, match original upper/lower case, append to `translated`, and advance/wrap `key_index`.
   - If `symbol` is not a letter (`num == -1`): append `symbol` directly and keep `key_index` unchanged.
7. `translate_message()` joins the list into a string and returns it to `main()`.
8. `main()` prints the heading and translated result.

---

## 7. Real-World Example

Suppose you want to send the message **`Hello, World! 2026`** with the secret key **`KEY`**:

- Key letters and their shift values in `LETTERS`: `K = 10`, `E = 4`, `Y = 24`
- Character-by-character trace during **encryption**:
  1. `'H'` (7) + `'K'` (10) = `17` → `'R'` (uppercase kept, `key_index` becomes `1`)
  2. `'e'` (4) + `'E'` (4) = `8` → `'i'` (lowercase kept, `key_index` becomes `2`)
  3. `'l'` (11) + `'Y'` (24) = `35 % 26 = 9` → `'j'` (`key_index` wraps to `0`)
  4. `'l'` (11) + `'K'` (10) = `21` → `'v'` (`key_index` becomes `1`)
  5. `'o'` (14) + `'E'` (4) = `18` → `'s'` (`key_index` becomes `2`)
  6. `','` and `' '` → not in `LETTERS`, kept as `", "` (`key_index` stays `2`!)
  7. `'W'` (22) + `'Y'` (24) = `46 % 26 = 20` → `'U'` (`key_index` wraps to `0`)
  8. Remaining letters `'orld'` shift by `K, E, Y, K` → `'yvjn'`
  9. `'! 2026'` → not in `LETTERS`, kept unchanged as `'! 2026'`
- **Verified Output:** `Rijvs, Uyvjn! 2026`
- Running **decrypt** with `"Rijvs, Uyvjn! 2026"` and key `"KEY"` reverses every shift and outputs `Hello, World! 2026`.

---

## 8. What I Understood from the Code

- Shared helper functions (`translate_message`) avoid repeating nearly identical code for encryption and decryption.
- Modular arithmetic (`% 26`) works automatically in Python even for negative numbers during decryption (for instance, `-3 % 26 == 23`).
- Even clean open-source code can have subtle bugs or missing validation (like the `[alphanumeric]` prompt mismatch and missing `else:` branch in `main()`).

---

## 9. What I Learned

1. How Python's `str.find()`, `match/case`, `isupper()`/`islower()`, and `"".join()` work together in real code.
2. Why building strings with a list + `"".join()` is cleaner than repeated string concatenation in loops.
3. Why you should **test edge cases yourself** instead of trusting comments, prompts, or AI summaries blindly.
