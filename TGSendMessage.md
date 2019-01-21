* **[TGBot](TGBot):[TGSendMessage](TGSendMessage)**
  * **Description**
      
      > Sends text messages to specified chatid.

  * **Parameters**
    * [TGBot](TGBot):`bot` - bot instance id
    * `const `[TGChatId](TGChatId):`chatid[]` - chat id to which message to be sent
    * `const text[]` - message to be send in string literal
    * [TGMessage](TGMessage):`reply_id` - (optional) send this message as a reply
    * [TGParseMode](TGParseMode):`parse_mode` - (optional) parse the message in specified format before sending
    * `callback[]` - (optional) - Callback to be called after message is send.
  
  * **Example**
    ```Pawn
     new TGBot:bot = TGConnect("your_bot_token_here");
    ```