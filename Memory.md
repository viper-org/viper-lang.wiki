### <span title="Management">Memory Management</span>
_MemAlloc:
Allocates memory on the heap(a section of program memory that lasts for the duration of the program).<br>
Returns `void*` to the address of allocated memory.<br>
Signature: `void* _MemAlloc(int32 length)`. Example usage:
* `_MemAlloc(24)`
* `_MemAlloc(bufferSize)`<br>

_MemFree:
Frees(deallocates) memory allocated with `_MemAlloc`.<br>
Returns nothing.<br>
Signature: `void _MemFree(void* address)`. Example usage:
* `_MemFree(buffer);`
* `_MemFree(myArray);`