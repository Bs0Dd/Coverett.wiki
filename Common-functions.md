Here are the common library functions.

### bus_t openBus(char* path)
Create a new descriptor for bus (default "/dev/hvc0").  
Returns descriptor or *NULL*.

### int closeBus(bus_t bus)
Close bus descriptor.  
Returns closing status.

### list_t getList(bus_t bus)
Get devices list.  
Returns list of type `LIST_LIST` or `LIST_ERROR`.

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
Returns list of the type LIST_METHODS or LIST_ERROR.