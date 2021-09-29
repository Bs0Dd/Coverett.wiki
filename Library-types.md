The library contains several types that the programmer will work with. Details of these structures are presented below.

## bus_t
This is just shortcut for `FILE*` type. Used for the bus on which the controller is located.

## list_t

This type is a structure for different lists.  
At the moment there are only three types of them:
* `LIST_LIST` for the list of devices.
* `LIST_METHODS` for the list of device methods.
* `LIST_SOUNDS` for the list of found effects in the sound card.
<br>

* `LIST_ERROR` means an error while getting the list.
* `LIST_DELETED` means that the memory allocated for the list was freed by the **deleteList** function.
<br>

Structure:
* int `type` - the type of list (`LIST_*`).
* cJSON* `body` - list body (it's not recommended to use them).
* char* `errString` - contains an error message if list.type is `LIST_ERROR`, otherwise it will be `NULL`.


## device_t

This type is a structure for HLAPI devices.

Structure:
* int `exists` - will be `1` if the device exists, otherwise it will be `0`.
* const char* `devType` - type of the device with `oc2` prefix (except for the `robot`, since for some reason it does not have this prefix).
* const char* `devId` - device ID, required for the controller to recognize the device.
* bus_t `busPtr` - pointer to the bus, where this device is located.


## result_t

This type is a structure for result, returned by functions.  
There are a lot types of them:
* `RESULT_BOOLEAN` if the device returned a boolean value (it will be in `retNumber`).
* `RESULT_LIST` if the device returned a raw list.
* `RESULT_NUMBER` if the device returned a number value.
* `RESULT_STRING` if the device returned a string.
* `RESULT_VOID` if the device returned an empty answer.
* `RESULT_BYTES` if the device returned a sequence of bytes (it will be in `retString`, the length of the sequence will be in `retNumber`).
<br>

* `RESULT_ERROR` if the request could not be completed or the device returned an error.

Structure:
* int `type` - the type of result (`RESULT_*`).
* int `retNumber` - if the device returned a number, boolean or bytes, it will contain the value, otherwise it will contain `0`.
* char* `retString` - if the device returned a string or bytes, it will contain the value, otherwise it will be `NULL`.
* cJSON* `retList` - if the device returned a raw list, it will contain the value, otherwise it will be `NULL`.
* char* `errString` - contains an error message if result.type is `RESULT_ERROR`, otherwise it will be `NULL`.


## fileinfo_t

This type is a structure for result with file information, returned by some functions (for File Import/Export Card).  
There are some types of them:
* `FILEINFO_OK` if the device returned file information.
* `FILEINFO_NOFILE` if the device returned that there is no information about the file.
<br>

* `FILEINFO_ERROR` if the request could not be completed or the device returned an error.

Structure:
* int `type` - the type of result (`FILEINFO_*`).
* char* filename - if the device returned file information, there will be a file name, otherwise there will be `NULL`.
* size_t `size` - if the device returned file information, there will be a file size, otherwise there will be `0`.
* char* `errString` - contains an error message if fileinfo.type is `FILEINFO_ERROR`, otherwise it will be `NULL`.


## stackinfo_t

This type is a structure for result with stack information, returned by some functions (for Robot, Disk Drive and Computer).  
There are some types of them:
* `STACKINFO_OK` if the device returned stack information.
* `STACKINFO_EMPTY` if the device returned that this stack is empty.
<br>

* `STACKINFO_ERROR` if the request could not be completed or the device returned an error.

Structure:
* int `type` - the type of result (`STACKINFO_*`).
* char* itemId - if the device returned stack information, there will be an item ID, otherwise there will be `NULL`
* int itemCount - if the device returned stack information, there will be a number of items in stack, otherwise there will be `0`.
* char* `errString` - contains an error message if stackinfo.type is `STACKINFO_ERROR`, otherwise it will be `NULL`.