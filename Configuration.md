These files are used to configure PreventItemPickup.

| File contents  | Location |
| ------------- | ------------- |
| General settings | [`plugins/PreventItemPickup/config.yml`](https://github.com/masagameplay/PreventItemPickup/blob/master/src/main/resources/config.yml) |

# Index
### `config.yml`
* [`database`](https://github.com/masagameplay/PreventItemPickup/wiki/Configuration#database)
* [`messages`](https://github.com/masagameplay/PreventItemPickup/wiki/Configuration:#messages)

***

### `database`
This section is used to specifying database credentials
* **`name`** - the name of the database
* **`address`** - the address of the database
* **`port`** - the port of the database
* **`username`** - the username to be used
* **`password`** - the password to be used

###### Example
```YAML
database:
  name: minecraft
  address: localhost
  port: 3306
  username: minecraft
  password: minecraft
```

***

### `messages`
This section is used to specifying database credentials
* **`item-added`** - when the item has been added to prevented items
* **`item-already-added`** - when the item has already been added to the prevented list
* **`item-removed`** - when the item has been removed from prevented items
* **`item-not-found`** - when the item name does not match anything
* **`item-list-prefix`** - the prefix text when listing prevented items
* **`item-list-item`** - how we should show the name of the item when listing prevented items
* **`item-list-separator`** - the separator of items when listing prevented items
* **`hand-is-empty`** - When the item type is hand and main hand is empty

###### Example
```YAML
messages:
  item-added: "&aAdded the item to the prevented list!"
  item-already-added: "&cThat item has already added to the prevented list!"
  item-removed: "&aRemoved the item from the prevented list!"
  item-not-found: "&cCould not find an item with that name."
  item-list-prefix: "&7Prevented items: "
  item-list-item: "&a%item%"
  item-list-item-separator: "&7, "
  hand-is-empty: "&cYour hand is empty!"
```
