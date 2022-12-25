Notes:<br>
All standard string functions have equivalent extension methods.<br>
They all expect a null terminated string.

### <span title="StringExamination">String Examination</span>
#### _StrLen:<br>
Gets the length(number of ASCII characters) of a null terminated `int8*`. The equivalent extension method is `.Length()`.<br>
Returns length of string as `int32`<br>
Signature: `int32 _StrLen(int8* str)`<br>
Example usage:
* `_StrLen("Hello")`
* `_StrLen(myStr)`
* `myStr.Length()`(extension method)<br>

#### _StrCmp:<br>
Compares 2 null terminated `int8*`s. The equivalent extension method is `.Compare()`.<br>
Returns 0 if equal, other value if different length or different character at same index.<br>
Signature: `int32 _StrCmp(int8* left, int8* right)`<br>
Example usage:
* `_StrCmp(userInput, "password")`
* `_StrCmp(input, correctAnswer)`
* `input.Compare(correctAnswer)`(extension method)<br>

#### _StrChr:<br>
Finds first occurrence of character in a null terminated string. The equivalent extension method is `.Find()`.<br>
Returns pointer to character if found, null pointer value if not found.<br>
Signature: `int8* _StrChr(int8* str, int8 char)`<br>
Example usage:
* `_StrChr(message, userChar)`
* `_StrChr(userInput, 'X')`
* `userInput.Find('X')`