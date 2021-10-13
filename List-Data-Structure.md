For initial releases, I plan on storing lists to the local device storage using [SQFlite](https://pub.dev/packages/sqflite). Below is the planned list of attributes stored for a to-do list.

TodoList
```
String listName
String listColor
List<TodoItem> itemsTodo
List<TodoItem> itemsDone
String listType
String creationDate
String lastUpdated
int ID
```

TodoItem
```
String title
String description
String icon
Bool status
```