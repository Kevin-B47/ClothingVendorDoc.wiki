*Work in progress*

:blue_book: Is serverside function

:orange_book: Is clientside function

Together, it's a shared function

* Player Object
    * PLAYER:hasClothes()
    * PLAYER:OwnsClothing(string name)
    * PLAYER:GetClothingPurchases()
    * PLAYER:DeleteClothingPurchase(PLAYER, string name)
    * PLAYER:PlayerPurcahseClothing(string name)
* Hooks


:blue_book: :orange_book:   __PLAYER:hasClothes__

Returns true if the player is currently wearing clothes, false if not

:blue_book: __PLAYER:OwnsClothing(string name)__

Returns true if the player owns that article of clothing, false if not

:blue_book: __PLAYER:GetClothingPurchases()__

Inserts the full table of the player's purchased clothings into the server and client table. Returns the table also

:blue_book:  __PLAYER:DeleteClothingPurchase(PLAYER, string name)__

Deletes a single item from the player's table. Removes it from the database, client table and serverside table

:blue_book: __PLAYER:PlayerPurchaseClothing(string name)__

Inserts a single item into the database, client's table and server's table=

