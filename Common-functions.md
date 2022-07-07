Here are the common library functions.

### bus_t openBus(char* path)
Create a new descriptor for bus (default "/dev/hvc0").  
Returns descriptor or *NULL*.

### int closeBus(bus_t bus)
Close bus descriptor.  
Returns closing status.

### list_t getList(bus_t bus)
Get devices list.  
Returns list of type `CO_LIST` or `CO_ERROR`.

### void deleteList(list_t* list)
Delete list (free memory).

### char** getDevsId(list_t list, int* totaldevices)
Get devices ID by list.  
Returns array of strings with devices ID or *NULL*.

### char** getDevNamesByPos(list_t list, int position, int* totalnames)
Get device names by position in list.  
Returns array of strings with device names or *NULL*.

### char** getDevNamesById(list_t list, char* id, int* totalnames)
Get device names by ID.  
Returns array of strings with device names or *NULL*.

### char* getDevIdByName(list_t list, char* name)
Get device ID by name.  
Returns string with device ID or *NULL*.

### device_t proxyDev(bus_t bus, char* id)
Get device proxy by ID.  
Returns device structure.

### device_t findDev(bus_t bus, char* name)
Get device proxy by name.  
Returns device structure.

### list_t getMethods(device_t* device)
Get methods list.  
Returns list of the type `CO_METHODS` or `CO_ERROR`.

### method_t* parseMethods(list_t list, int* meths)
Parse methods list (list of the type `CO_METHODS`).  
Returns array of `method_t` structures or `NULL`.

### void deleteParsedMethods(method_t* methods, int meths)
Delete array of method_t structures (free memory).

### result_t uniInvoke(device_t* dev, char* method, double* numvals, char** strvals, int total, cotypes_t* order)
Invoke method manually.  
Returns structure with the type of `CO_BOOLEAN`, `CO_LIST`, `CO_VOID`, `CO_NUMBER`, `CO_STRING` or `CO_BYTES`.