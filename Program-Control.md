### <span title="Exiting">Exiting the program</span>
#### Exit:
Safely exits the program with the given exit code. Returns nothing as program execution does not continue after it is called. Signature: `void Exit(int32 exitCode)`. Example usage:
* `Exit(0);`
* `Exit(1);`<br>
#### Abort:
Aborts the program(`SIGABRT` on System V), exiting without cleaning up. Returns nothing as program execution does not continue after it is called. Signature: `void Abort()`. Example usage: `Abort();`