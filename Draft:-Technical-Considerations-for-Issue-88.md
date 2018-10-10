> **NOTE:** This is just a rough draft.

### Data Models

#### Collection
| Property | Type | Description |
| --- | --- | --- |
| `id` | UUID-like `str` | Collection ID |
| `owner_id` | TBD | The ID of the user that owns the collection |

#### CollectionItem
| Property | Type | Description |
| --- | --- | --- |
| `id` | UUID-like `str` | Collection Item ID |
| `collection_id` | UUID-like `str` | Associated `Collection.id` |
| `file_id` | UUID-like `str` (?) | File ID |

#### CollectionAccessibility

This is to allow the service to explicitly grant a user with their own temporary access key / URL.

| Property | Type | Description |
| --- | --- | --- |
| `id` | UUID-like `str` | Collection Accessibility ID |
| `collection_id` | UUID-like `str` | Associated `Collection.id` |
| `user_id` | UUID-like `str` (?) or `None` | Accessible User ID (If this field is not specified, the collection is publicly accessible by any login user.) |
| `enabled` | `bool` | Flag to indicate whether the access is still enabled or temporarily disabled |

##### Usage Scenario

###### Share

When the user decides to share a link, the user will prompt the UI to *create a new `CollectionAccessibility` resource`* with `POST /resources/collections/`. While the backend will only provide the minimum information of the new resource, the UI will generate a URL for the user to access via browser. For example, suppose the ID of the new `CollectionAccessibility` resource is `5E01978D-449A-42D3-95FA-D39FBF849536`. The UI may provide the URL `https://explore.data.humancellatlas.org/#external-collections/{id|jwt}` (either use the resource ID or JWT).

###### Access with ID

When the user uses that URL to access a specific shared collection, the UI will first call `GET /share/collections/{id}` to get the necessary information to access the actual collection with `GET /resources/collection/{id}`.

###### Access with JWT

Alternatively, the user may use the resource JWT to directly access to the collection.

### Web API Specification

#### `POST /resources/collections/`

Create a new collection for a particular login user.

| Type | Key | Description | Required | Default | Example |
| --- | --- | --- | --- | --- | --- |
| HTTP Header | `X-Access-Key` | Access key for the login user | Yes, always | - | TBD |

#### `GET /resources/collections/`

Get the list of collections owned the login user.

| Type | Key | Description | Required | Default | Example |
| --- | --- | --- | --- | --- | --- |
| HTTP Header | `X-Access-Key` | Access key for the login user | Yes, always | - | TBD |

#### `GET /resources/collections/{id}`

Get a particular collection by ID.

| Type | Key | Description | Required | Default | Example |
| --- | --- | --- | --- | --- | --- |
| HTTP Header | `X-Access-Key` | Access key for the login user | Yes, always | - | TBD |

> The access control can be done automatically by using the ID of the login user.

#### `DELETE /resources/collections/{id}`

Delete a particular collection by ID owned by the login user.

| Type | Key | Description | Required | Default | Example |
| --- | --- | --- | --- | --- | --- |
| HTTP Header | `X-Access-Key` | Access key for the login user | Yes, always | - | TBD |

#### `POST /share/collections/`

Share a collection from the login user to a particular user.

| Type | Key | Description | Required | Default | Example |
| --- | --- | --- | --- | --- | --- |
| HTTP Header | `X-Access-Key` | Access key for the login user | Yes, always | - | TBD |

##### Request

###### JSON Schema

```json
{
  "type": "object",
  "required": ["collection_id"],
  "properties": {
    "user_id": {
      "type": "string",
      "description": "User ID"
    },
    "collection_id": {
      "type": "string",
      "description": "Collection ID"
    }
  }
}
```

###### Example

```json
{
  "collection_id": "35FC3421-555C-4487-9FA4-6095144D8C86",
  "user_id": "37F03132-FBB1-46EB-8B48-C6280766CF83"
}
```

##### Response

###### JSON Schema

```json
{
  "type": "object",
  "required": ["id"],
  "properties": {
    "id": {
      "type": "string",
      "description": "Collection Accessibility ID"
    }
  }
}
```

###### Example

```javascript
{
  "id": "5E01978D-449A-42D3-95FA-D39FBF849536",
  // ↓ Only for JWT approach
  "_jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVFMDE5NzhELTQ0OUEtNDJEMy05NUZBLUQzOUZCRjg0OTUzNiIsImNvbGxlY3Rpb25faWQiOiIzNUZDMzQyMS01NTVDLTQ0ODctOUZBNC02MDk1MTQ0RDhDODYiLCJ1c2VyX2lkIjoiMzdGMDMxMzItRkJCMS00NkVCLThCNDgtQzYyODA3NjZDRjgzIn0.dmDgoLlaXGTxLy5tk9DeBMMQ2JItQX_KmlbUZ9VtFAE"
}
```

#### `GET /share/collections/`

Get the list of collection accessibilities managed by the login user.

| Type | Key | Description | Required | Default | Example |
| --- | --- | --- | --- | --- | --- |
| HTTP Header | `X-Access-Key` | Access key for the login user | Yes, always | - | TBD |

#### `GET /share/collections/{id}`

> For sans-JWT approach

Get a specific collection accessibility information by ID.

| Type | Key | Description | Required | Default | Example |
| --- | --- | --- | --- | --- | --- |
| HTTP Header | `X-Access-Key` | Access key for the login user | Yes, always | - | TBD |

#### `DELETE /share/collections/{id}`

Delete the collection accessibilities managed by the login user by ID.

| Type | Key | Description | Required | Default | Example |
| --- | --- | --- | --- | --- | --- |
| HTTP Header | `X-Access-Key` | Access key for the login user | Yes, always | - | TBD |
