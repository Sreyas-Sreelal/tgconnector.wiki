**[TGGetChatMembersCount](TGGetChatMembersCount)**
* **Description**
    > Function to get the number of members in a chat
* **Parameters**
    * [TGBot](TGBot):`bot` - bot instance id
    * [TGChatId](TGChatId):`chatid[]` - id of chat
* **Returns**
    *  On success -  Number of members in the chat
    *  On failure - `-1`
* **Example**
	```Pawn
	new TGBot:bot = TGConnect("your_bot_token_here");
	new TGChatId:chatid[] = "562896556";
	new count = TGGetChatMembersCount(g_bot,chatid);
	```
