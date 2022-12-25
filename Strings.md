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
* `input.Compare(correctAnswer)`(extension method)