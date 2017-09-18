# FskMetaData
Implementation:
* Project: `de.bund.bfr.knime.fsklab.nodes`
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
* Project: `de.bund.bfr.knime.fsklab.nodes`
* Class: `de.bund.bfr.knime.fsklab.nodes.FskMetaData.Software`

| Software |
| -------- |
| R |
| Matlab |

# Variable
Implementation:
* Project: `de.bund.bfr.knime.fsklab.nodes`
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
* Project: `de.bund.bfr.knime.fsklab.nodes`
* Class: `de.bund.bfr.knime.fsklab.nodes.Variable.DataType`

| DataType | Description |
| -------- | ----------- |
| character | String values. |
| integer | Integers. |
| numeric | Real numbers. |
| array | Arrays. |
