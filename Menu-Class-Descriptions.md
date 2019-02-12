## Class Outline
***


|  Class  |    Description     |      Method      |    Description                |    @param    |    @return   |
|---------|--------------------|------------------|-------------------------------|--------------|--------------|
|   Menu  |Creates menu HashSet| *Constructor*    | Read in txt file.             |String _txtFile_|              |
|         |                    |+ newItemDetails.  | Return all item details       |String _ID_     |  String    |
|         |                    |+ getCategoryMembers| Return all items of a category|String _category_|A.List[item]  |               
|         |                    |+ getCategoryDetails| Return details of items in a category. |String _category_|A.List[String]|
|         |                    |    + inMenu.      | Check if item is on menu      |  String _name_ |   Boolean    |
|         |                    |   + itemDetails.  | Return details of an item.    | MenuItem _item_|   String  |
|         |                    |  + getItemCost    | Return the cost of an item    | String _description_| String |