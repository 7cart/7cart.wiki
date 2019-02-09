7cart is designed for making things like on-line stores. To facilitate this the project operates with 4 core entities:
* node (read as "product item", e.g. "Mersedes S500", "Military gray t-shirt") is an entity in database that makes up a list of products or whatever for users to view on site;
* category (e.g. cars, clothing) is a standalone entity in database that nodes reference to as Many-to-Many; 
* attribute (read as "product feature" or "product characteristic", e.g. "all wheel drive","color") is a standalone entity in database that nodes reference to as Many-to-Many;
* attribute_value (read as "product characteristic value" or "product metric value", e.g. "gray") is a standalone entity in database that nodes reference to as Many-to-Many, and references attributes as Many-to-One.

At creation a node is empty and doesn't reference anything, that is, it doesn't have any attributes, categories or attribute values. To add, those shall be independantly created.
For example, you want to create product item "Mersedes S500" in category "Cars", of black color and with "all wheel drive" feature. You could achieve it like this:
1. create a new category "Cars"
2. create a new attribute "color"
3. create a new attribute value "black" of attribute "color"
4. create a new attribute "features"
5. create a new node with name "Mersedes S500", category set to "Cars", color set to "black", and "features" filled with "all wheel drive"

The entities are created in their corresponding menus in the admin page:

`http://127.0.0.1:8000/admin/`

Attributes imply a certain way they can accept and store value(s):
* random value (like a text)
* set of random values
* predefined value 
* set of predefined values

So if you need to create a t-shirt that has both gray and black, when creating "color" attribute, set that to keep a set of predefined values. Then, at node creation or edition "color" input will allow you to select multiple values (colors).

If you need the Mersedes have several unique features, set the "features" attribute to accept a set of **random** values. Then, at node creation or edition, it will be possible to fill in multiple values for the "features" attribute.

Attributes predefine one of the following data types for their values:
* number (or integer e.g. -1,0,1,2,3)
* floating point number
* text

An attribute can be either active or not. An active attribute may show up in the sidebar filter (e.g. may be filtered by). Other attributes do not show up in the filter, though present in node views.

### Sidebare filter

7cart has a built in node filtering feature. This feature shows attributes filters for nodes in a certain category and does the filtering.

Filters of attributes that do not appear in any node in a given category are not shown.
Both attribute's data type and input type predefine how it will appear in the sidebar filter.

There two filter types available: selective and range.
picture1
Selective filter is shown for an attribute of selective input type (i.e. with predefined values).
picture2
Range filter is shown for an attribute of textual input type, numerical data type (i.e. with manually entered numerical values)
............................................

To see filters in action do the following: 