### <span title="Management">Memory Management</span>
_MemAlloc:<br>
Allocates memory on the heap(a section of program memory that lasts for the duration of the program).<br>
Returns `void*` to the address of allocated memory.<br>
Signature: `void* _MemAlloc(int32 length)`<br>
Example usage:
* `_MemAlloc(24)`
* `_MemAlloc(bufferSize)`<br>

_MemFree:<br>
Frees(deallocates) memory allocated with `_MemAlloc`.<br>
Returns nothing<br>
Signature: `void _MemFree(void* address)`<br>
Example usage:
* `_MemFree(buffer);`
* `_MemFree(myArray);`


### <span title="Manipulation">Memory Manipulation</span>
_MemSet:<br>
Fills a buffer of memory with a specified byte value. The `size` parameter may not be greater than the buffer's size in memory.<br>
Returns the given buffer as `void*`<br>
Signature: `void* _MemSet(void* dest, int8 source, int32 size)`<br>
Example usage:
* `_MemSet(myArray, 0, 10)`
* `_MemSet(buffer, 255, bufferSize)`<br>

_MemCpy:<br>
Copies data from one buffer to another. The `size` parameter may not be greater than the size of either buffer in memory.<br>
Returns the destination buffer as `void*`<br>
Signature: `void* _MemCpy(void* dest, void* source, int32 size)`<br>
Example usage:
* `_MemCpy(message, "hello", 6)`
* `_MemCpy(array, userInput, inputSize)`<br>

_MemCmp:<br>
Compares 2 buffers to each other. The `size` parameter may not be greater than the size of either buffer in memory.<br>
Returns 0 if both buffers are equal, other value if not equal<br>
Signature: `int32 _MemCmp(void* left, void* right, int32 size)`<br>
Example usage:
* `_MemCmp(buffer1, buffer2, bufferSize)`
* `_MemCmp(userInput, "password", 8)`<br>

_MemChr:<br>
Finds first occurrence of byte value in buffer. The `size` parameter may not be greater than the size of the buffer in memory.<br>
Returns a pointer to the location of the byte as `void*`, 0 if not found<br>
Signature: `void* _MemChr(void* ptr, int8 char, int32 size)`<br>
Example usage:
* `_MemChr(buffer, 0, 10)`
* `_MemChr(userInput, 'X', userInputSize)`