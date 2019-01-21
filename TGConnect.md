* **[TGBot](TGBot):[TGConnect](TGConnect)(const token[])**
  
  * **Parameters**
    * `const token[]` - telegram bot token as string literal
  
  * **Returns**
    * if successfully connected - an integer with tag [TGBot](TGBot) representing index of bot instance in plugin memory
    * if failed - [INVALID_BOT_ID](INVALID_BOT_ID)

  * **Example**
    ```Pawn
     new TGBot:bot = TGConnect("your_bot_token_here");
    ```