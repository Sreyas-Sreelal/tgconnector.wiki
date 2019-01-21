**[TGGetUserChatStatus](TGGetUserChatStatus)**

* **Description**
   > Function to get member's status in the chat. Can be “creator”, “administrator”, “member”, “restricted”, “left” or “kicked”

* **Parameters**
    * [TGBot](TGBot):`bot` - bot instance id
    * [TGUser](TGUser):`userid` - id of user 
    * [TGChatId](TGChatId):`chatid[]` - id of chat

* **Returns**
    *  One of the constant in [TGUserStatus](TGUserStatus)