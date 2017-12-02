# `class Item()`
## Description
- Represents an inventory item instance for storing and retrieving item properties
- Args:
  - **kwargs: Keyword arguments describing the item
## Methods
Type | Description    
-----|-------------
[Item](https://github.com/LightBoat9/inventory/wiki) | Item(**kwargs)

- ### `get(self, keyword)`
  - `keyword
  - Returns the argument for the dictionary key `keyword` in `kwargs`
  - Equivalent to `Item().kwargs[keyword]` however it does not throw a `KeyError` if the key is missing. Instead it returns `None`
- ### `set(self, keyword, arg)`
  - Sets the value for the keyword argument
