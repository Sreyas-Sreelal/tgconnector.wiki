**[TGCacheGetUserFirstName](TGCacheGetUserFirstName)**

* **Description**
    > Function to get first name of user invoked an update,from active cache.

* **Parameters**
    * `str[]` - array to store chat title 
    * `size` - size of title

* **Returns**
    *  On success - `1`
    *  On failure - `0`

* **Example**
	```Pawn
	public OnTGMessage(TGBot:bot,TGUser:fromid,TGMessage:messageid) {
		new firstname[34];
		TGCacheGetUserFirstName(firstname);
	}
	```
* **Notes**
    > This function is only usable in callbacks.