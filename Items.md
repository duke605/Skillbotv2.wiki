**Aliases:** `recipe`, `recipes`

## Add
```
Usage:
!item add <itemName|itemId...>

Description:
Adds 1 or more items to the database.

Example:
!item add 25652 "Dragon bones" "Big bones" "oak logs" 32090 "bones"

The above command would add would add the following items to the DB

    - Ahrim's wand (25652)
    - Dragon bones
    - Big bones
    - Oak logs
    - Superior ancient mace (32090)
    - Bone
```
## Update
```
Usage:
!item update <itemName|itemId...> [-a|--all]

Description:
Updates item prices in the database.

Example:
!item update --all

The above command would update all items that are in the database.

Options:
-a, -all OPTIONAL BOOL
Will update all items in the database regardless of the individual items 
passed if this option is supplied
```