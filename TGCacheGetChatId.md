**[TGCacheGetChatId](TGCacheGetChatId)**

* **Description**
    > Function to get id of chat in which an update occured,from active cache.

* **Parameters**
    * `str[]` - array to store chat id
    * `size` - size of title

* **Returns**
    *  On success - `1`
    *  On failure - `0`

* **Example**
	```Pawn
	public OnTGMessage(TGBot:bot,TGUser:fromid,TGMessage:messageid) {
		new chatid[34];
		TGCacheGetChatId(chatid);
	}
	```
* **Notes**
    > This function is only usable in callbacks.