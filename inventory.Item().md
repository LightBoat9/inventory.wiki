# **class Item()**
## Description
Represents an inventory item instance for storing and retrieving item properties

## Class Methods
Type | Description    
-----|-------------
[Item](#) | [Item](#item-itemstr-kwargs)(self, **kwargs)
str | [get](#str-getself-str-keyword)(self, str keyword)
None | [set](#none-setself-str-keyword-str-arg)(self, str keyword, str arg)
bool | [has_keyword](#bool-has_keywordself-str-keyword)(self, keyword)]
bool | [is_empty](#bool-is_emptyself)(self)
str | [`__str__`](#str-strself)(self)

- ### [Item](www.TODO.com) **Item(str, **kwargs)**
Construct a new inventory item with as many keyword arguments as needed
- ### str get(self, str keyword)
Return the argument for the dictionary key `keyword` in `kwargs`

Equivalent to `Item().kwargs[keyword]` however, it does not throw a `KeyError` if the key is missing. Instead, it returns `None`

- ### None set(self, str keyword, str arg)
Sets the value for the keyword argument in `self.kwargs`

- ### bool has_keyword(self, str keyword)
Return True if the keyword exists in `kwargs`, Else return False

- ### bool is_empty(self)
Return True if the item has no keyword arguments, Else return False

- ### str __str__(self)
Return `kwargs` as a string