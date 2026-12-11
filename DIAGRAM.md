# Program Flow Diagram: `vigenere_cipher.py`

This Mermaid flowchart illustrates the complete execution path of `source_code/vigenere_cipher.py`, including user input, function calls, decision branches, loop processing, and output.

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

---

## Explanation of Each Diagram Block

1. **Start & Input (`Start` → `Main` → `Input`):**
   When run directly, `if __name__ == "__main__":` calls `main()`, which prompts the user for `message`, `key`, and `mode`.
2. **Mode Decision (`CheckMode`):**
   Routes `'e...'` inputs to `encrypt_message()` and `'d...'` inputs to `decrypt_message()`. Any other input exposes the missing `else` branch (`UnboundLocalError` on Line 17).
3. **Function Execution (`Enc` / `Dec` → `Trans`):**
   Both `encrypt_message` and `decrypt_message` call the shared `translate_message` engine, passing `"encrypt"` or `"decrypt"`.
4. **Loop & Character Check (`Init` → `Loop` → `Find` → `IsLetter`):**
   `translate_message` initializes `translated = []`, `key_index = 0`, and `key.upper()`, then iterates over every `symbol` in `message`. Non-letters (`num == -1`) go straight to `KeepChar` without advancing `key_index`.
5. **Cipher Shift & Wrap (`MatchMode` → `Wrap` → `KeepCase`):**
   Letters are shifted forward (`encrypt`) or backward (`decrypt`) by the key letter's alphabet index, wrapped modulo `26`, and appended in their original uppercase or lowercase form.
6. **Key Cycling & Output (`AdvanceKey` → `Join` → `Output`):**
   After processing a letter, `key_index` advances (wrapping back to `0` at the end of `key`). Once all characters are finished, `"".join(translated)` returns the final string to `main()` for printing.
