**[TGGetUserChatStatus](TGGetUserChatStatus)**

* **Description**
   > Function to get member's status in the chat. Can be “creator”, “administrator”, “member”, “restricted”, “left” or “kicked”

* **Parameters**
    * [TGBot](TGBot):`bot` - bot instance id
    * [TGUser](TGUser):`userid` - id of user 
    * [TGChatId](TGChatId):`chatid[]` - id of chat

* **Returns**
    *  One of the constant in [TGUserStatus](TGUserStatus)

* **Example**
	```Pawn
        new TGBot:bot = TGConnect("your_bot_token_here");
	new TGChatId:chatid[] = "562896556";
	new TGUser:userid = 562896556;
	new TGUserStatus:status = TGGetUserChatStatus(g_bot,userid,chatid);
        ```
