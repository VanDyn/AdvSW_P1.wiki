## Class Outline
***


|  Class  |    Description     |      Method      |    Description                |    @param    |    @return   |
|---------|--------------------|------------------|-------------------------------|--------------|--------------|
|   Menu  |Creates menu HashSet| *Constructor*    | Read in txt file.             |String _txtFile_|              |
|         |                    | newItemDetails.  | Return all item details       |String _ID_     |Array[String] |
|         |                    |getCategoryMembers| Return all items of a category|String _category_|A.List[item]  |               
|         |                    |getCategoryDetails| Return details of items in a  |String _category_|A.List[String]|
|         |                    |                  | category.                     |              |              |   
|         |                    |     inMenu.      | Check if item is on menu      |  String _name_ |   Boolean    |
|         |                    |    itemDetails.  | Return details of an item.    | MenuItem _item_|   String     |