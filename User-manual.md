7cart is designed for making things like on-line stores. To facilitate this the project operates with 4 core entities:
* node (read as "product item", e.g. "Mersedes S500", "Military gray t-shirt") is an entity in database that makes up a list of products or whatever for users to view on site;
* category (e.g. cars, clothing) is a standalone entity in database that nodes reference to as Many-to-Many; 
* attribute (read as "product feature" or "product characteristic", e.g. "all wheel drive","color") is a standalone entity in database that nodes reference to as Many-to-Many;
* attribute_value (read as "product characteristic value" or "product metric value", e.g. "gray") is a standalone entity in database that nodes reference to as Many-to-Many, and references attributes as Many-to-One.

At creation a node is empty and doesn't reference anything, that is, it doesn't have any attributes, categories or attribute values. To add, those shall be independantly created in the corresponding menus.
For example, you want to create product item "Mersedes S500" in category "Cars", of black color and with "all wheel drive" feature. You could achieve it like this:
* create a new category "Cars"
* create a new attribute "color"
* create a new attribute value "black" of attribute "color"
* create a new attribute "all wheel drive"
* create a new node "Mersedes S500"




 you have to create all 4 mentioned entities independently via the admin page. Navigate to http://[localhost or your web domain]:8000/admin/








7cart has a built in node filtering feature. This feature shows attributes filters for nodes in a certain category.
Filters of attributes that do not appear in any node in a given category are not shown.
There two filter types available: selective and range.
picture1
Selective filter is shown for an attribute of selective input type (i.e. with predefined values).
picture2
Range filter is shown for an attribute of textual input type, numerical data type (i.e. with manually entered numerical values)
............................................

To see filters in action do the following: 