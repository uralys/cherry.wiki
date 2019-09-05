from https://docs.coronalabs.com/guide/media/displayObjects/index.html
 
- As mentioned in the Object References section above, if there are other variables or references that point to a display object, it cannot be completely freed from memory. The solution is to nil out all of these external references. Once that is done, Lua can free the memory allocation.

- Global variables are never automatically freed from memory, so if a global variable points to a display object, it will continue to occupy memory even if the object is no longer in the display hierarchy. Remember to nil all global references to display objects.

- When you remove a display object, event listeners that are attached to it — tap and touch listeners, for example are also freed from memory. You don't need to explicitly remove event listeners that are isolated to the object.

- Transitions that are applied to an object should be cancelled and set to nil before you remove the object. Since display objects are essentially Lua tables, one convenient method is to set the transition as a property of the display object itself. This allows you to easily access and cancel it.
