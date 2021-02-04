Sample objects are what defines a valid object during type checking. There are multiple ways to define these sample objects and this page will go through all ways to define them.


## Sample Object definition
Sample objects are defined as Python dictionaries with **strings** for keys and **dictionaries** as values, like this. On this page, we will call the outer dictionary as a _sample object definition_, and the inner dictionary as a _sample object field definition_.

```python
{
    "<field-name>": {
        ...
    }
}
```

### Sample Object field definition
Sample object fields can be configured to be almost any kinds of Python data structures.
***
#### `"required": boolean`
If specified as `True` then the supplied object **MUST** contain this field, if specified as `False`, it can be seen as optional.
***
#### `"allowed_types": list`
The list should contain the Python types that this field should be allowed to have.
***
#### `"tuple_order": list`
If `tuple` has been specified in the list of `allowed_types`, then this specifies in what order the tuple in the supplied object should be (type wise).
***
#### `"embedded_dict": dict`
If `dict` has been specified in the list of `allowed_types`, then this specifies what that nested dictionary should look like, and it can in turn be specified as any other sample object, with fields and their sample object field definition. This is to allow for nested dictionaries.

If you have specified `tuple` in the `allowed_types` list and `dict` in the `tuple_order`, then this will also specify how that dictionary in the tuple will be defined as.
***
#### `"list_element": dict`
If `list` has been specified in the list of `allowed_types`, then this specifies what that list element should look like. Important to note is that this is a *sample object field definition* and not a *sample object definition*. If you wish to have a list of dictionaries, then you must set the `allowed_types` to contain a `dict` inside the `list element` *sample object field definition*.

If you have specified `tuple` in the `allowed_types` and `list` somewhere in the `tuple_order`, then this will also specify how that list will be defined as.


