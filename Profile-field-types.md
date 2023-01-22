# Special types
These special types allowed just once per profile
## Summary
| type | Type constant | Mandatory | Description |
| ---- | :-----------: | :-------: | :---------- |
| `id` | `TYPE_ID` | mandatory | Absolutely mandatory to have one and only one field tupe of 'id' in the Profile. This is the id field of the multistring entity in the CSV array. Automatically has `shared` option **true** |
| `rowcount` | `TYPE_ROwCOUNT` | optional | The field, containing the row count for a doc with given id. Automatically has `shared` option **true** |
| `rowindex` | `TYPE_ROWINDEX` | optional | The field, containing the row index of each row for a doc with given id. Automatically has `shared` option **false** | 

# Data types
Data types define processing of data field while import and export.
## Summary
| type | Type constant | Extra options used | Description |
| ---- | ------------- | :----------------- | :---------- |
| `text` | `TYPE_TEXT` | | Default type, values handled "as is" | 