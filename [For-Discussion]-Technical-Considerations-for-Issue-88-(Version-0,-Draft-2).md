## Version 0, Draft 2

*Based on [Version 0, Draft 1](https://github.com/DataBiosphere/azul/wiki/%5BFor-Discussion%5D-Technical-Considerations-for-Issue-88-(Version-0,-Draft-1))*

### Data Models

#### Cart
| Property | Type | Description |
| --- | --- | --- |
| `id` | UUID-like `str` | Cart ID |
| `user_id` | UUID-like `str` | The ID of the user that creates the collection |
| `cart_name` | str | Cart Name
| `entity_type` | str | Entity Type |

#### CartItem
| Property | Type | Description |
| --- | --- | --- |
| `id` | UUID-like `str` | Cart Item ID |
| `cart_id` | UUID-like `str` | Associated `Cart.id` |
| `entity_id` | UUID-like `str` | Entity ID |
| `bundle_id` | UUID-like `str` | Bundle ID |
| `bundle_version` | `str` | Bundle Version |

### Web API Specification

TBD