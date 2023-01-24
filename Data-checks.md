# Processing CSV with Colection
If CSV data processed by Colletion, it checked against profile to ensure data integrety. General check happens anyway, but if 'strict' mode set for profile, extra checks apply.

- A general check fail throws `CSVObjectsDataException`
- An extra 'strict' check fail throws `CSVObjectsStrictException`, which extends data exception

All above exception oblects have dataset error information inside (see below).

On the multi-entity dataset processing path it:
- Check the whole dataset, if heavy failed will throw immediately
- Split it by entity using `id` field definition
- Check each Entity rowset, creating 'good' entities and storing the whole problem list in the colection.

## Whole dataset Checks
When the whole datased containing multiple entities load, it be checked as below:
1. All the colomns with `required` option set in profile **must** present in the dataset. Fail on this rule throws `CSVObjectsDataError` imediately.
2. All the rows must have the same count of elements as headers. Broken rows and their respected intities will excludede from future processing.

In `strict` mmode rule #1 changes as:
1. Columns **must** have the same names and order as defined in Profile. Fail on this throws `CSVObjectsStrictException`

Processing will not stop if only #2 fails, but it will **not** try to create entities from broken rowsets

## Per Entity rowset checks
Each 'rowset' for a separate Entity be checked as follows:
1. All Entity-level fields/columns must have the the same value over the rowset.
2. If `rowcount` field defined, the count of row in the rowset **must** match it
3. Each field validated according to field type and associated class.

All the errors found be stored in the Collection, if any rule fails - Entity will not be created.

# Creating Entity from data structure
If you try to crate entity from data, next checks applied:
1. All Entity-level and rows fields **must** present if it has `required` option set, except of ones has `default` option or 'const` type.
2. Each field be validated acording to field type

**Note:** if some field was not set `required` and missed, on export it will be:
- export `default` field option value if given, laterally.
- export as empty string if no `default` given.

Fail of any rule will throw `CSVObjectsDataException`

In 'strict' mode it consodered all the fields required except of type `const`.

# Field validation
Validaton depends of field type as follows
| Type | Validation on creation from CSV rowset | Validation on creation from PHP data structure | 
| ---- | :------------------------------------ | :--------------------------------------------- | 
| `text` | no validation | php is_scalar() |
| `number` | php is_numeric() | php is_numeric() |
| `date` | check if it converts to DateTime with given `format` option | \DateTime object required |
| `const` | no validation, value ignored, not imported | no validation, value ignored, on export set default |
| `custom` | [[by call CustomClass::validateCSV()\|Custom field class]] | [[by call CustomClass::validatePHP()\|Custom field class]] |

