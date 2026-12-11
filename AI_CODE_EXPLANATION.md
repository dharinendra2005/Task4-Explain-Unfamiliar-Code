# AI-Generated Code Explanation: `vigenere_cipher.py`

> **Source Analyzed:** [`ciphers/vigenere_cipher.py`](https://github.com/TheAlgorithms/Python/blob/master/ciphers/vigenere_cipher.py) from [`TheAlgorithms/Python`](https://github.com/TheAlgorithms/Python) (MIT License).
> **Note:** This document records the initial AI-generated explanation before independent verification and correction in `AI_EXPLANATION_REVIEW.md`.

---

## 1. Purpose of the Code

`vigenere_cipher.py` implements the classic **Vigenère cipher**, a polyalphabetic substitution cipher that encrypts or decrypts alphabetic text using a keyword. Unlike a Caesar cipher (which shifts every letter by the same fixed number), the Vigenère cipher uses each letter of the key to shift letters by a different amount.

---

## 2. Important Variables

| Variable | Scope | Role |
| --- | --- | --- |
| `LETTERS` | Module-level constant (Line 1) | Stores `"ABCDEFGHIJKLMNOPQRSTUVWXYZ"` (the 26 uppercase English letters used as a lookup alphabet). |
| `message` | `main()` (Line 5) | Stores the text typed by the user to encrypt or decrypt. |
| `key` | `main()` (Line 6), `translate_message()` (Line 39) | Stores the user's secret key. In `translate_message`, `key.upper()` converts it to uppercase. |
| `mode` | `main()` (Lines 7, 10, 13), `translate_message()` (Line 36) | Tracks whether the program is running in `"encrypt"` or `"decrypt"` mode. |
| `translated` | `main()` (Lines 11, 14), `translate_message()` (Line 37) | In `translate_message`, a list accumulating output characters; in `main`, the final returned string. |
| `key_index` | `translate_message()` (Line 38) | Tracks the current position inside `key` and wraps back to `0` at the end of the key. |
| `symbol` | `translate_message()` (Line 41) | The current character being processed from `message`. |
| `num` | `translate_message()` (Line 42) | Index of `symbol.upper()` inside `LETTERS` (`0`–`25`, or `-1` if not found). |

---

## 3. Functions and Their Parameters

1. **`main() -> None`** (Lines 4–17)
   - **Parameters:** None.
   - **Role:** Acts as the interactive command-line entry point. Collects `message`, `key`, and `mode` from the user, calls `encrypt_message` or `decrypt_message`, and prints the result.

2. **`encrypt_message(key: str, message: str) -> str`** (Lines 20–25)
   - **Parameters:** `key` (encryption key string), `message` (plaintext string).
   - **Role:** Wrapper function that delegates to `translate_message(key, message, "encrypt")`. Includes a doctest verifying `'HDarji'` encrypts `'This is Harshil Darji from Dharmaj.'` to `'Akij ra Odrjqqs Gaisq muod Mphumrs.'`.

3. **`decrypt_message(key: str, message: str) -> str`** (Lines 28–33)
   - **Parameters:** `key` (decryption key string), `message` (ciphertext string).
   - **Role:** Wrapper function that delegates to `translate_message(key, message, "decrypt")`. Includes a doctest reversing the encryption example.

4. **`translate_message(key: str, message: str, mode: str) -> str`** (Lines 36–62)
   - **Parameters:** `key` (cipher key), `message` (input text), `mode` (`"encrypt"` or `"decrypt"`).
   - **Role:** Core cipher engine that loops over `message`, shifts letters using `key`, preserves uppercase/lowercase formatting, keeps non-letter characters intact, and returns the joined output string.

---

## 4. Line-by-Line Walkthrough

- **Line 1:** Defines the 26-letter uppercase alphabet `LETTERS`.
- **Lines 4–7:** `main()` prompts for the message, an alphanumeric key, and the mode (`e` or `d`).
- **Lines 9–14:** Checks if `mode.lower().startswith("e")` or `"d"` and calls `encrypt_message()` or `decrypt_message()`.
- **Lines 16–17:** Prints a header (`Encrypted message:` or `Decrypted message:`) and prints `translated`.
- **Lines 20–33:** `encrypt_message()` and `decrypt_message()` provide clean public functions (with doctests) that call `translate_message()`.
- **Lines 37–39:** Initializes an empty list `translated`, sets `key_index = 0`, and converts `key` to uppercase.
- **Line 41:** Starts a `for` loop iterating through every character `symbol` in `message`.
- **Lines 42–43:** Finds `symbol.upper()` in `LETTERS`. If `num != -1`, the character is an English letter A–Z.
- **Lines 44–48:** Uses `match mode:` (`case "encrypt":` adds the key letter's index; `case "decrypt":` subtracts the key letter's index).
- **Line 50:** Applies `num %= len(LETTERS)` (`% 26`) so shifts wrap around cleanly from `'Z'` back to `'A'` (or `'A'` back to `'Z'`).
- **Lines 52–55:** Preserves original letter casing: appends uppercase if `symbol.isupper()`, or lowercase if `symbol.islower()`.
- **Lines 57–59:** Advances the key index for each character processed and resets it to `0` when it reaches `len(key)`.
- **Lines 60–61:** If `symbol` is not a letter (`num == -1`), appends `symbol` unchanged (preserving spaces and punctuation).
- **Line 62:** Joins the `translated` list into a single string with `"".join(translated)` and returns it.
- **Lines 65–66:** Standard Python entry-point guard calling `main()` when executed directly.

---

## 5. Conditions and Loops

- **Conditions:**
  - `if mode.lower().startswith("e"): ... elif mode.lower().startswith("d"):` (Lines 9, 12) — chooses encryption or decryption.
  - `if num != -1:` (Line 43) — distinguishes letters from spaces/punctuation.
  - `match mode:` with `case "encrypt":` and `case "decrypt":` (Lines 44–48) — chooses addition or subtraction of key shift.
  - `if symbol.isupper(): ... elif symbol.islower():` (Lines 52, 54) — preserves letter case.
  - `if key_index == len(key):` (Line 58) — wraps key position back to start.
- **Loops:**
  - `for symbol in message:` (Line 41) — iterates once per character in `message`.

---

## 6. Input and Output

- **Input:** Three user-provided strings via `input()` (`message`, `key` described as `[alphanumeric]`, and `mode` `[e/d]`). The program accepts alphanumeric keys and encrypts or decrypts the message accordingly.
- **Output:** Prints the encrypted or decrypted message to the console (`stdout`).

---

## 7. Program Execution Flow & How Functions Work Together

1. Python starts at `if __name__ == "__main__":` (Line 65) and calls `main()`.
2. `main()` reads inputs and routes `"e..."` to `encrypt_message(key, message)` or `"d..."` to `decrypt_message(key, message)`.
3. Both `encrypt_message` and `decrypt_message` reuse the shared helper `translate_message(key, message, mode)` instead of duplicating cipher logic.
4. `translate_message()` returns the final string back to the wrapper, which returns it to `main()` for printing.

---

## 8. Important Python Concepts Used

- **Type Hints:** `-> None`, `key: str`, `message: str -> str`.
- **Docstrings & Doctests:** Executable examples embedded in `encrypt_message` and `decrypt_message`.
- **Structural Pattern Matching:** `match mode: ... case "encrypt": ... case "decrypt":` (introduced in Python 3.10).
- **Modulo Wrap-Around (`%=`):** Keeps alphabet indices within `0..25`.
- **List Accumulation + `"".join(...)`:** Efficient string building in Python loops.
- **`__name__ == "__main__"` Guard:** Allows the file to be imported safely without running interactive `input()` prompts.
