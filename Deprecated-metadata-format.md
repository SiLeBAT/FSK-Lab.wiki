# FskMetaData
Implementation:
* Project: `de.bund.bfr.knime.fsklab.nodes.deprecated`
* Class: `de.bund.bfr.knime.fsklab.nodes.FskMetaData`

| Property | Type |
| :------- | :--: |
| Model name | `String` |
| Model id | `String` |
| Model link | `String` |
| Organism | `String` |
| Organism details | `String` |
| Matrix | `String` |
| Matrix details | `String` |
| Creator | `String` |
| Family name | `String` |
| Contact | `String` |
| Software | [`Software`](https://github.com/SiLeBAT/FSK-Lab/wiki/Deprecated-metadata-format#software) |
| Reference description | `String` |
| Reference description link | `String` |
| Creation date | `Date` |
| Modification date | `Date` |
| Rights | `String` |
| Notes | `String` |
| Curation status | `boolean` |
| Model type | [pmfml `ModelType`](https://github.com/SiLeBAT/pmfml/blob/master/src/main/java/de/bund/bfr/pmfml/ModelType.java) |
| Model class | [pmfml `ModelClass`](https://github.com/SiLeBAT/pmfml/blob/master/src/main/java/de/bund/bfr/pmfml/ModelClass.java) |
| Food process | `String` |
| Dependent variables | List<[`Variable`](https://github.com/SiLeBAT/FSK-Lab/wiki/Deprecated-metadata-format#variable)> |
| Independent variables | List<[`Variable`](https://github.com/SiLeBAT/FSK-Lab/wiki/Deprecated-metadata-format#variable)> |
| Has data | `boolean` |

Notes:
* String properties may be `null` or empty string if not set.
* Date properties are `null` when not set.
* Date properties have the date format "MM-dd-yyyy".
* The model type property is `null` if not set.
* the model class property is `ModelClass.UNKNOWN` if not set.

# Software
Implementation:
* Project: `de.bund.bfr.knime.fsklab.nodes.deprecated`
* Class: `de.bund.bfr.knime.fsklab.nodes.FskMetaData.Software`

| Software |
| -------- |
| R |
| Matlab |

# Variable
Implementation:
* Project: `de.bund.bfr.knime.fsklab.nodes.deprecated`
* Class: `de.bund.bfr.knime.fsklab.nodes.Variable`

| Property | Type |
| -------- | ---- |
| Name | `String` |
| Unit | `String` |
| Mininum value | `String` |
| Maximum value | `String` |
| Data type | [`DataType`](https://github.com/SiLeBAT/FSK-Lab/wiki/Deprecated-metadata-format#datatype) |

Notes:
* String properties are `null` or empty Strings when not set.
* Data type is `null` when not set.

# DataType
Implementation:
* Project: `de.bund.bfr.knime.fsklab.nodes.deprecated`
* Class: `de.bund.bfr.knime.fsklab.nodes.Variable.DataType`

| DataType | Description |
| -------- | ----------- |
| character | String values. |
| integer | Integers. |
| numeric | Real numbers. |
| array | Arrays. |

# FskMetaDataFields
Implementation:
* Project: `de.bund.bfr.knime.fsklab.nodes.deprecated`
* Class: `de.bund.bfr.knime.fsklab.nodes.FskMetaDataFields`

Enum keeping the names of the properties of [`FskMetaData`](https://github.com/SiLeBAT/FSK-Lab/wiki/Deprecated-metadata-format#fskmetadata) and the row number in the spreadsheet.

| Property | Row number |
| -------- | ---------- |
| Model name | 1 |
| Model id | 2 |
| Model link | 0 |
| Organism name | 3 |
| Organism details | 4 |
| Environment name | 5 |
| Environment details | 6 |
| Creator | 7 |
| Family name | 0 |
| Contact | 0 |
| Software | 0 |
| Reference description | 8 |
| Reference description link | 0 |
| Creation date | 9 |
| Modification date | 10 |
| Rights | 11 |
| Notes | 12 |
| Curation status | 0 |
| Type | 13 |
| Subject | 14 |
| Food process | 0 |
| Dependent variables | 21 |
| Dependent variables units | 22 |
| Dependent variables types | 0 |
| Dependent variables mins | 23 |
| Dependent variables maxs | 24 |
| Independent variables | 25 |
| Independent variables units | 26 |
| Independent variables types | 0 |
| Independent variables mins | 27 |
| Independent variables maxs | 28 |
| Independent variables values | 0 |

Notes:
* Properties with row number 0 are missing in the spreadsheet.