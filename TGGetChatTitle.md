**[TGGetChatTitle](TGGetChatTitle)**

* **Description**
    > Function to get title of a chat

* **Parameters**
    * [TGBot](TGBot):`bot` - bot instance id
    * [TGChatId](TGChatId):`chatid[]` - id of chat
    * `title[]` - array to store title
    * `size` - size of title

* **Returns**
    *  On success -  Number of members in the chat
    *  On failure - `-1`

* **Example**
	```Pawn
	new TGBot:bot = TGConnect("your_bot_token_here");
	new TGChatId:chatid[] = "-1001445898764";
	new title[132];
	TGGetChatTitle(g_bot,chatid,title);
	```