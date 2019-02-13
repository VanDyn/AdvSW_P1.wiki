## Class Outline
***


|  Class  |    Description     |      Method      |    Description                |    @param    |    @return   |
|---------|--------------------|------------------|-------------------------------|--------------|--------------|
|   Menu  |Creates menu HashSet| *Constructor*    | Read in txt file             |String _txtFile_|              |
|         |                    |+newItemDetails  | Return all item details       |String _description_     |  String    |
|         |                    |+getCategoryMembers| Return all items of a category|String _category_|A.List[MenuItem]  |               
|         |                    |+getCategoryDetails| Return details of items in a category |String _category_|A.List[String]|
|         |                    |    +inMenu      | Check if item is on menu      |  String _(all details)_ |   Boolean    |
|         |                    |   +itemDetails  | Return details of an item    | MenuItem _item_|   String  |
|         |                    |  +getItemCost    | Return the cost of an item    | String _description_| String |