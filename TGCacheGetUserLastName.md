**[TGCacheGetUserLastName](TGCacheGetUserLastName)**

* **Description**
    > Function to get last name of user invoked an update,from active cache.

* **Parameters**
    * `str[]` - array to store last name 
    * `size` - size of title

* **Returns**
    *  On success - `1`
    *  On failure - `0`

* **Example**
	```Pawn
	public OnTGMessage(TGBot:bot,TGUser:fromid,TGMessage:messageid) {
		new lastname[34];
		TGCacheGetUserLastName(lastname);
	}
	```
* **Notes**
    > This function is only usable in callbacks.