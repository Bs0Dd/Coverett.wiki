For each HLAPI device in the mod there is a module with a description of the device's functions to simplify interaction with it.  
All available modules and their functions are listed here.

For more detailed information on devices [go here](https://github.com/fnuecke/oc2/blob/1.16.5/src/main/resources/assets/oc2/doc/en_us/index.md).

## block_operations.h

This is a module for **Block Operations Module** item.

### result_t excavate(device_t* device, char* side)
Tries to break the block.  
Value *side* may be `front` (or *NULL* - the same), `up` and `down`.  
Returns structure with the type of `RESULT_BOOLEAN` or `RESULT_ERROR`.

### result_t place(device_t* device, char* side)
Tries to place the block from current slot.
Value *side* may be `front` (or *NULL* - the same), `up` and `down`.  
Returns structure with the type of `RESULT_BOOLEAN` or `RESULT_ERROR`.

### result_t durability(device_t* device)
Gets the remaining durability of the module.  
Returns structure with the type of `RESULT_NUMBER` or `RESULT_ERROR`.

### result_t repair(device_t* device)
Tries to repair the module by material from current slot.  
Returns structure with the type of `RESULT_BOOLEAN` or `RESULT_ERROR`.


## energy_storage.h

This is a module for **Energy Storage** component.

### result_t getStorageEnergyStored(device_t* device)
Gets current stored energy in the storage.  
Returns structure with the type of `RESULT_NUMBER` or `RESULT_ERROR`.

### result_t getStorageEnergyStored(device_t* device)
Gets maximal stored energy value of the storage.  
Returns structure with the type of `RESULT_NUMBER` or `RESULT_ERROR`.

### result_t canExtract(device_t* device)
Gets the status, whether it is possible to extract energy.  
Returns structure with the type of `RESULT_BOOLEAN` or `RESULT_ERROR`.

### result_t canReceive(device_t* device)
Gets the status, whether it is possible to receive energy.  
Returns structure with the type of `RESULT_BOOLEAN` or `RESULT_ERROR`.


## file_import_export.h

This is a module for **File Import/Export Card** item.

### result_t beginExportFile(device_t* device, char* filename)
Starts exporting the file.  
Returns structure with the type of `RESULT_VOID` or `RESULT_ERROR`.

### result_t writeExportFile(device_t* device, char* data, int sizeofdata)
Sends the data of the exporting file.  
Returns structure with the type of `RESULT_VOID` or `RESULT_ERROR`.

### result_t finishExportFile(device_t* device)
Finishes exporting the file.  
Returns structure with the type of `RESULT_VOID` or `RESULT_ERROR`.

### result_t requestImportFile(device_t* device)
Requests the file for importing.  
Returns structure with the type of `RESULT_BOOLEAN` or `RESULT_ERROR`.

### fileinfo_t beginImportFile(device_t* device)
Starts importing the file.  
Returns structure with the type of `FILEINFO_OK` or `FILEINFO_NOFILE` or `FILEINFO_ERROR`.

### result_t readImportFile(device_t* device)
Gets the data of the importing file.  
Returns structure with the type of `RESULT_BYTES` or `RESULT_VOID` or `RESULT_ERROR`.

### result_t resetTransfer(device_t* device)
Resets card and file transfer.  
Returns structure with the type of `RESULT_VOID` or `RESULT_ERROR`.


## inventory_operations.h

This is a module for **Inventory Operations Module** item.

### result_t moveItems(device_t* device, int from, int to, int count)
Moves items in inventory.  
Returns structure with the type of `RESULT_VOID` or `RESULT_ERROR`.

### result_t dropItems(device_t* device, int count, char* side)
Drops items from inventory.  
Value *side* may be `front` (or *NULL* - the same), `up` and `down`.  
Returns structure with the type of `RESULT_NUMBER` or `RESULT_ERROR`.

### result_t dropInto(device_t* device, int into, int count, char* side)
Drops items from inventory to other inventory (e.g. chest).  
Value *side* may be `front` (or *NULL* - the same), `up` and `down`.  
Returns structure with the type of `RESULT_NUMBER` or `RESULT_ERROR`.

### result_t takeItems(device_t* device, int count, char* side)
Takes items to inventory.  
Value *side* may be `front` (or *NULL* - the same), `up` and `down`.  
Returns structure with the type of `RESULT_NUMBER` or `RESULT_ERROR`.

### result_t takeFrom(device_t* device, int into, int count, char* side)
Takes items to inventory from other inventory (e.g. chest).  
Value *side* may be `front` (or *NULL* - the same), `up` and `down`.    
Returns structure with the type of `RESULT_NUMBER` or `RESULT_ERROR`.


## item_handler.h

This is a module for **Item Handler** component.

### result_t getHandlerSlotCount(device_t* device)
Gets handler slots count.  
Returns structure with the type of `RESULT_NUMBER` or `RESULT_ERROR`.

### result_t getHandlerSlotLimit(device_t* device, int slot)
Gets limit of the items in the handler slot.  
Returns structure with the type of `RESULT_NUMBER` or `RESULT_ERROR`.

### stackinfo_t getHandlerStackInSlot(device_t* device, int slot)
Gets info about stack in the handler slot.  
Returns structure with the type of `STACKINFO_OK` or `STACKINFO_EMPTY` or `STACKINFO_ERROR`.


## redstone.h

This is a module for **Redstone Interface Card** item or **Redstone Interface** block.

### result_t getRedstoneInput(device_t* device, char* side)
Gets current signal strength from the input.  
Value *side* may be `up`, `down`, `left`, `right`, `front`, `back`, `north`, `south`, `west` and `east`.  
Returns structure with the type of `RESULT_NUMBER` or `RESULT_ERROR`.

### result_t getRedstoneOutput(device_t* device, char* side)
Gets current signal strength from the output.  
Value *side* may be `up`, `down`, `left`, `right`, `front`, `back`, `north`, `south`, `west` and `east`.  
Returns structure with the type of `RESULT_NUMBER` or `RESULT_ERROR`.

### result_t setRedstoneOutput(device_t* device, char* side, int strength);
Sets output signal strength.  
Value *side* may be `up`, `down`, `left`, `right`, `front`, `back`, `north`, `south`, `west` and `east`.  
Returns structure with the type of `RESULT_VOID` or `RESULT_ERROR`.


## robot.h

This is a module for **Robot** item.

### result_t getEnergyStored(device_t* device)
Gets current stored energy in the robot.  
Returns structure with the type of `RESULT_NUMBER` or `RESULT_ERROR`.

### result_t getEnergyCapacity(device_t* device)
Gets maximal stored energy value of the robot.  
Returns structure with the type of `RESULT_NUMBER` or `RESULT_ERROR`.

### result_t getSelectedSlot(device_t* device)
Gets the number of currently selected slot.  
Returns structure with the type of `RESULT_NUMBER` or `RESULT_ERROR`.

### result_t setSelectedSlot(device_t* device, int slot)
Sets selected slot.  
Returns structure with the type of `RESULT_NUMBER` or `RESULT_ERROR`.

### stackinfo_t getStackInSlot(device_t* device, int slot)
Gets info about stack in the slot.  
Returns structure with the type of `STACKINFO_OK` or `STACKINFO_EMPTY` or `STACKINFO_ERROR`.

### result_t getLastActionId(device_t* device)
Gets id of the last action.  
Returns structure with the type of `RESULT_NUMBER` or `RESULT_ERROR`.

### result_t getQueuedActionCount(device_t* device)
Gets the count of the actions in queue.  
Returns structure with the type of `RESULT_NUMBER` or `RESULT_ERROR`.

### result_t getActionResult(device_t* device, int actionId)
Gets the result of the action by its ID.  
Returns structure with the type of `RESULT_STRING` or `RESULT_ERROR`.

### result_t moveAsync(device_t* device, char* direction)
Attempts to move asynchronously.  
Value *direction* may be `forward`, `backward`, `upward`, `downward`, `back`, `up`, `down` and its initial letters.  
Returns structure with the type of `RESULT_BOOLEAN` or `RESULT_ERROR`.

### result_t turnAsync(device_t* device, char* direction)
Attempts to turn asynchronously.  
Value *direction* may be `left` and `right`.  
Returns structure with the type of `RESULT_BOOLEAN` or `RESULT_ERROR`.

### result_t moveSync(device_t* device, char* direction)
Attempts to move synchronously.  
Value *direction* may be `forward`, `backward`, `upward`, `downward`, `back`, `up`, `down` and its initial letters.  
Returns structure with the type of `RESULT_BOOLEAN` or `RESULT_ERROR`.

### result_t turnSync(device_t* device, char* direction)
Attempts to turn synchronously.  
Value *direction* may be `left` and `right`.  
Returns structure with the type of `RESULT_BOOLEAN` or `RESULT_ERROR`.


## sound.h

This is a module for **Sound Card** item.

### result_t playSound(device_t* device, char* name)
Attempts to play the specified sound.  
Returns structure with the type of `RESULT_VOID` or `RESULT_ERROR`.

### list_t findSound(device_t* device, char* string);
Finds the sounds by the string.  
Returns structure with the type of `LIST_SOUNDS` or `LIST_ERROR`.

### char** getSoundsName(list_t sounds, int* totalsounds);
Gets the sounds names from list.  
Returns array of strings with sounds names or NULL.