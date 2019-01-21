* **[TGBot](TGBot):[TGConnectFromEnv](TGConnectFromEnv)(const variable[])**
  
  * **Parameters**
    * `const variable[]` - environment variable name as string literal
  
  * **Returns**
    * if successfully connected an integer with tag [TGBot](TGBot) representing index of bot instance in plugin memory
    * if failed [INVALID_BOT_ID](INVALID_BOT_ID)

  * **Example**
    ```Pawn
     new TGBot:bot = TGConnectFromEnv("SAMP_TG_BOT");
    ```