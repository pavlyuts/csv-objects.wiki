# Field profile
Each field profile is an array alement:
- Key is the column name of CSV aka field name
- Value is an array of options with option name as key and mixed value depending of the option

# Field profile options
Options summary
| Option | Type | Default value | Meaning |
| ------ | :--: | :-----------: | ------- |
| `shared` | `bool` | `false` | If true, this column repeats over entity rowset and belongs to 'entity fields, not to rows |
| `required` | `bool` | `false` | If set and true, the field is mandatory for this object or it's row |
| `type` | `string` | `'string'` | [[Field type\|Profile field types]], defines how engine process field data on CSV => PHP and back patch |
| `value` | `string` | | Provides default profile value for a field |
| `class` | `string` | | Defines custom class for field processing, shoudl implement [[FieldInterface]] |

Other options are type-specific and described in the field type section

Constants was defined in the class Profile to help handle option keys, OPT_XXXX, sample: '\CSVObjects\Profile::OPT_TYPE`

## Option `shared`
Type `bool`, Key constant `OPT_SHARED`.

Controls if the field a part of entity-level data, repeated over all the rowset or row-level data.
| Value | Meaning |
| ----- | :------ |
| true  | Entity-level field |
| false or not exist| Row-level field |

Note: all rowset fields entity-level column must have the same value, otherwise it be handled as invalid CSV data.

## Option `required`
Type `bool`, key constant `OPT_REQUIRED`.

Means the field really mandatory in any dataset to create this type of entity. Miss of this field in either CSV or PHP data will throw CSVObjectsDataException. No excusions.

Note: global `strict` option works as every field has `mandatory` option set true, but also check the order in the CSV dataset.

## Option `type`
Tyme string, key constant `OPT_TYPE`

Defines the type of CSV column and how it handled on export and import, the key element of profile.

Default type if not given is `'text`, `Profile::TYPE_TEXT`.

See the [[documentation for field types|Profile field types]].

## Option `value`
Tyme mixed, key const `OPT_VALUE`

Defines default value of the field used if no data for the field is given.

**Note:** Mind that "given/not given" mean: 
- For creating from CSV: the column is not exist at all. If it exist and has empty value, default value not be used.
- For crating from PHP data structure: the field is not given at all. If the key is present and value is not null, but empty string - considered it "given"
  
## Option `class`
Type string, key const `OPT_CLASS`

Defines the custom class for field processing. The class should implement [[FieldInterface]] to validate and process on export/import as you wish.