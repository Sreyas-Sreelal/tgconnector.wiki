**[TGGetUserNameFromId](TGGetUserNameFromId)**

* **Description**
   > Function to get username of a chat member from the specified userid and chatid.

* **Parameters**
    * [TGBot](TGBot):`bot` - bot instance id
    * [TGUser](TGUser):`userid` - id of user 
    * [TGChatId](TGChatId):`chatid[]` - id of chat
    * `username[]` - array to store username
    * `size` - size of string

* **Returns**
    * `1` on success
    * `0` on failure

* **Example**
	```Pawn
	new TGBot:bot = TGConnect("your_bot_token_here");
	new TGChatId:chatid[] = "562896556";
	new TGUser:userid = 562896556;
	new username[32];
	TGGetUserNameFromId(g_bot,userid,chatid,username);
	```

