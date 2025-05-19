# API Documentation

## URL Structure

### Discovery

Each resource always has a single endpoint for fetching the resource data without any context or parent. If additional information is needed then this can be done through the query parameters in order to not use a body for `GET` requests.

- `GET` `/<resource>/:id` + **Optional[**`?<arg>=<value>&...`**]**

Discovery will still be done through the (optional) parent context endpoints.

- `GET` **Optional[**`/<context>/:idParent`**]** + `/<resource>` + **Optional[**`?<arg>=<value>&...`**]**

### Manipulation

Aside from discovery data manipulation endpoints also follow a generic structure.

- **[**`PATCH` | `DELETE`**]** **Optional[**`/<context>/:idParent`**]** + `/<resource>/:id` + **Optional[**`?<arg>=<value>&...`**]** + **Optional[**`Body`**]**

- **[**`POST` | `DELETE`**]** **Optional[**`/<context>/:idParent`**]** + `/<resource>` + **Optional[**`?<arg>=<value>&...`**]** + **Optional[**`Body`**]**
  - **Note:** `DELETE` here can be used to remove multiple (up to all) resources of the collection in one request

### Contexts

Contexts are either composites of other resources or services/namespaces that provide contextual operations such as contextual collections or service endpoints.

**Examples:**
- /context=`assignments`/idParent=`<assignment-uuid>`
- /context=`institutions`/idParent=`ugent`
- /context=`dbservices`/idParent=`search`
