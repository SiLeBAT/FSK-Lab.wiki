# RAKIP GenericModel

## Assay

| Properties | Type |
| ---------- | ---- |
| name | String |
| description | String |

## DataBackground

| Properties | Type |
| ---------- | ---- |
| study | [`Study`](https://github.com/SiLeBAT/FSK-Lab/wiki/metadata#study) |
| studySample | [`StudySample`](https://github.com/SiLeBAT/FSK-Lab/wiki/metadata#studysample) |
| dietaryAssessmentMethod | [`DietaryAssessmentMethod`](https://github.com/SiLeBAT/FSK-Lab/wiki/metadata#dietaryassessmentmethod) |
| laboratoryAccreditation | `List<String>` |
| assay | [`Assay`](https://github.com/SiLeBAT/FSK-Lab/wiki/metadata#assay) |


## DietaryAssessmentMethod

| Properties | Type |
| ---------- | ---- |
| collectionTool | String |
| numberOfNonConsecutiveONeDay | int |
| softwareTool | String |
| numberOfFoodItems | `List<String>` |
| recordTypes | `List<String>` |
| foodDescriptors | `List<String>` |

## Exposure

| Properties | Type |
| ---------- | ---- |
| treatment | String |
| contaminationLevel | String |
| exposureType | String |
| scenario | String |
| uncertaintyEstimation | String |


## GeneralInformation

| Properties | Type |
| ---------- | ---- |
| name | String |
| source | String |
| identifier | String |
| creators | `List<String>` |
| creationDate | Date |
| modificationDate | `List<Date>` |
| rights | String |
| isAvailable | boolean |
| url | URL |
| format | String |
| reference | `List<Record>` |
| language | String |
| software | String |
| languageWrittenIn | String |
| modelCategory | [`ModelCategory`](https://github.com/SiLeBAT/FSK-Lab/wiki/metadata#modelcategory) |
| status | Status |
| objective | String |
| description | String |

## GenericModel

| Properties | Type |
| ---------- | ---- |
| generalInformation | [`GeneralInformation`](https://github.com/SiLeBAT/FSK-Lab/wiki/metadata#genericmodel) |
| scope | Scope |
| dataBackground | [`DataBackground`](https://github.com/SiLeBAT/FSK-Lab/wiki/metadata#databackground) |
| modelMath | [`ModelMath`](https://github.com/SiLeBAT/FSK-Lab/wiki/metadata#modelmath) |

## Hazard

| Properties | Type |
| ---------- | ---- |
| hazardType | String |
| hazardName | String |
| hazardDescription | String |
| hazardUnit | String |
| adverseEffect | String |
| origin | String |
| benchmarkDose | String |
| maximumResidueLimit | String |
| noObservedAdverse | String |
| lowestObservedAdverse | String |
| acceptableOperator | String |
| acuteReferenceDose | String |
| acceptableDailyIntake | String |
| hazardIndSum | String |
| laboratoryName | String |
| laboratoryCountry | String |
| detectionLimit | String |
| quantificationLimit | String |
| leftCensoredData | String |
| rangeOfContamination | String |

## ModelCategory

| Properties | Type |
| ---------- | ---- |
| modelClass | String |
| modelSubClass | `List<String>` |
| modelSubSubClass | `List<String>` |
| basicProcess | `List<String>` |

## ModelEquation

| Properties | Type |
| ---------- | ---- |
| equationName | String |
| equationClass | String |
| equationReference | `List<String>` |
| equation | String |

## ModelMath

| Properties | Type |
| ---------- | ---- |
| parameter | `List<String>` |
| sse | double |
| mse | double |
| rmse | double |
| rSquared | double |
| aic | double |
| bic | double |
| modelEquation | `List<String>` |
| fittingProcedure | String |
| exposure | [`Exposure`](https://github.com/SiLeBAT/FSK-Lab/wiki/metadata#exposure) |
| event | `List<String>` |

## Parameter

| Properties | Type |
| ---------- | ---- |
| id | String |
| classification | Parameter.Classification |
| name | String |
| description | String |
| unit | String |
| unitCategory | String |
| dataType | String |
| source | String |
| subject | String |
| distribution | String |
| value | String |
| reference | String |
| variabilitySubject | String |
| modelApplicability | `List<String>` |
| error | double |

## PopulationGroup

| Properties | Type |
| ---------- | ---- |
| populationName | String |
| targetPopulation | String |
| populationSpan | `List<String>` |
| populationDescription | `List<String>` |
| populationAge | `List<String>` |
| populationGender | String |
| bmi | `List<String>` |
| specialDietGroups | `List<String>` |
| patternConsumption | `List<String>` |
| region | `List<String>` |
| country | `List<String>` |
| populationRiskFactor | `List<String>` |
| season | `List<String>` |	

## Product

| Properties | Type |
| ---------- | ---- |
| environmentName | String |
| environmentDescription | String |
| environmentUnit | String |
| productionMethod | `List<String>` |
| packaging | `List<String>` |
| productTreatment | `List<String>` |
| originCountry | String |
| originArea | String |
| fisheriesArea | String |
| productionDate | Date |
| expirationDate | Date |

## Scope

| Properties | Type |
| ---------- | ---- |
| product | [`Product`](https://github.com/SiLeBAT/FSK-Lab/wiki/metadata#product) |
| hazard | [`Hazard`](https://github.com/SiLeBAT/FSK-Lab/wiki/metadata#hazard) |
| populationGroup | [`PopulationGroup`](https://github.com/SiLeBAT/FSK-Lab/wiki/metadata#populationgroup) |
| generalComment | String |
| region | `List<String>` |
| country | `List<String>` |

## Simulation

| Properties | Type |
| ---------- | ---- |
| algorithm | String |
| simulatedModel | String |
| parameterSettigns | `List<String>` |
| description | String |
| plotSettings | `List<String>` |
| visualizationScript | String |

## Study

| Properties | Type |
| ---------- | ---- |
| title | String |
| description | String |
| designType | String |
| measurementType | String |
| technologyType | String |
| technologyPlatform | String |
| accreditationProcedure | String |
| protocolName | String |
| protocolType | String |
| protocolDescription | String |
| protocolUri | URI |
| protocolVersion | String |
| parametersName | String |
| componentsName | String |
| componentsType | String |

## StudySample

| Properties | Type |
| ---------- | ---- |
| sample | String |
| moisturePercentage | double |
| fatPercentage | double |
| collectionProtocol | String |
| samplingStrategy | String |
| samplingProgramType | String |
| samplingMethod | String |
| samplingPlan | String |
| samplingWeight | String |
| samplingSize | String |
| lotSizeUnit | String |
| samplingPoint | String |

## Implementation

* Project: `de.bund.bfr.knime.fsklab.nodes`

| Element | Class |
| ------- | ----- |
| Assay | `de.bund.bfr.knime.fsklab.rakip.Assay` |
| DataBackground | `de.bund.bfr.knime.fsklab.rakip.DataBackground`|
| DietaryAssessmentMethod | `de.bund.bfr.knime.fsklab.rakip.DietaryAssessmentMethod` |
| Exposure | `de.bund.bfr.knime.fsklab.rakip.Exposure` |
| GeneralInformation | `de.bund.bfr.knime.fsklab.rakip.GeneralInformation` |
| GenericModel | `de.bund.bfr.knime.fsklab.rakip.GeericModel` |
| Hazard | `de.bund.bfr.knime.fsklab.rakip.Hazard` |
| ModelCategory | `de.bund.bfr.knime.fsklab.rakip.ModelCategory` |
| ModelEquation | `de.bund.bfr.knime.fsklab.rakip.ModelEquation` |
| ModelMath | `de.bund.bfr.knime.fsklab.rakip.ModelMath` |
| Parameter | `de.bund.bfr.knime.fsklab.rakip.Parameter` |
| PopulationGroup | `de.bund.bfr.knime.fsklab.rakip.PopulationGroup` |
| Product | `de.bund.bfr.knime.fsklab.rakip.Product` |
| Scope | `de.bund.bfr.knime.fsklab.rakip.Scope` |
| Simulation | `de.bund.bfr.knime.fsklab.rakip.Simulation` |
| Study | `de.bund.bfr.knime.fsklab.rakip.Study` |
| StudySample | `de.bund.bfr.knime.fsklab.rakip.StudySample` |

# Deprecated metadata

## FskMetaData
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
| Software | [`Software`](https://github.com/SiLeBAT/FSK-Lab/wiki/metadata#software) |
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
| Dependent variables | List<[`Variable`](https://github.com/SiLeBAT/FSK-Lab/wiki/metadata#variable)> |
| Independent variables | List<[`Variable`](https://github.com/SiLeBAT/FSK-Lab/wiki/metadata#variable)> |
| Has data | `boolean` |

Notes:
* String properties may be `null` or empty string if not set.
* Date properties are `null` when not set.
* Date properties have the date format "MM-dd-yyyy".
* The model type property is `null` if not set.
* the model class property is `ModelClass.UNKNOWN` if not set.

## Software
Implementation:
* Project: `de.bund.bfr.knime.fsklab.nodes.deprecated`
* Class: `de.bund.bfr.knime.fsklab.nodes.FskMetaData.Software`

| Software |
| -------- |
| R |
| Matlab |

## Variable
Implementation:
* Project: `de.bund.bfr.knime.fsklab.nodes.deprecated`
* Class: `de.bund.bfr.knime.fsklab.nodes.Variable`

| Property | Type |
| -------- | ---- |
| Name | `String` |
| Unit | `String` |
| Mininum value | `String` |
| Maximum value | `String` |
| Data type | [`DataType`](https://github.com/SiLeBAT/FSK-Lab/wiki/metadata#datatype) |

Notes:
* String properties are `null` or empty Strings when not set.
* Data type is `null` when not set.

## DataType
Implementation:
* Project: `de.bund.bfr.knime.fsklab.nodes.deprecated`
* Class: `de.bund.bfr.knime.fsklab.nodes.Variable.DataType`

| DataType | Description |
| -------- | ----------- |
| character | String values. |
| integer | Integers. |
| numeric | Real numbers. |
| array | Arrays. |

## FskMetaDataFields
Implementation:
* Project: `de.bund.bfr.knime.fsklab.nodes.deprecated`
* Class: `de.bund.bfr.knime.fsklab.nodes.FskMetaDataFields`

Enum keeping the names of the properties of [`FskMetaData`](https://github.com/SiLeBAT/FSK-Lab/wiki/metadata#fskmetadata) and the row number in the spreadsheet.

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

## Metadata spreadsheet

The spreadsheet file has the *Metadata-Sheet* with the following structure.

Information concept | Information | Dimension | Format | CodeList-Lookup | Example (value)
--------------------| ----------- | --------- | ------ | --------------- | ---------------

Out of these six columns only the *Example (value)* column is relevant.

Information | Example
----------- | -------
Name        | ESBL Ecoli in Broiler
Identifier  | initialize_parents_flocks.R
Organism(s) | Escherichia coli o157:h7 \|\| Broiler
Organism(s) details | 
Environment(s) | Broiler
Environment(s) details | Broiler as living organism
Creator | Carolina Plaza-Rodríguez \|\| Guido Correia Carreira
Reference Description | C. Plaza-Rodríguez, H. Sharp, U. Roesler, A. Friese, A. Kaesbohrer (2015), Development of a model for the spread of ESBL/AmpC E.coli in broiler production. Poster presented at the National Symposium on zoonosis Research, Berlin, Germany
Creator | 11.18.2015
Modified | 06.09.2015
Rights | Public
Notes | This module initializes the prevalence of ESBL E.Coli among parent flocks. Initialization is beeing done by drawing a random sample (with a sample size of n.iter) with values between 0 and 100 from a Beta distribution whose parameters are given by the values Npos and Ntotal (see below).
PMF-Type | Prevalence
PMF-Subject | Prevalence
PMF-Software | R / KNIME
PMF-Link-URL |
PMF-Curation status | No
PMF-Goodness-Of-Fit |
PMF-Stochastic-Modeling? | 
PMF-Prediction-Conditions | Static
PMF-Dependent-Var(s) | Prevalence
PMF-Dependent-Var(s)_Unit | % (percent)
PMF-Dependent-Var(s)_Min | 0
PMF-Dependent-Var(s)_Max | 100
PMF-Independent-Var(s) | n.iter \|\| Npos \|\| Ntotal
PMF-Independent-Var(s)_Unit | 
PMF-Independent-Var(s)_Min | 1 \|\| 1 \|\| 1
PMF-Independent-Var(s)_Max | 100000000 \|\| 100000000 \|\| 100000000

### Data types
Name | Data type
---- | ---------
Name | Free text
Identifier | Free text
Organism(s) | Free text
Organisms(s) details | Free text
Environment(s) | Free text
Environment(s) details | Free text
Creator | Free text
Reference-Description | Free text
Created | DD/MM/YYYY date
Modified | DD/MM/YYYY date
Rights | Free text
PMF-General-Notes | Free text
PMF-Type | [PMF types](#pmf-type)
PMF-Subject | [PMF subjects](#pmf-subject)
PMF-Software | Free text
PMF-Link-URL | URL

### PMF-Type
|PMF types |
| -------- |
| Growth |
| Inactivation |
| Survival |
| Rate-Transfer |
| Growth / No-Growth |
| Spoilage |
| Production |
| Growth-Diff |
| Rate-Growth / Survival / Inactivation |
| MPD |
| Reduction due to processing |
| LPD |
| Time to X lag reduction |
| Relative rate of spoilage (RRS) |
| Dose-response |

### PMF-Subject
| PMF-Subject |
| ----------- |
| microbial growth / survival / inactivation |
| colonisation |
| toxin production |
| carry-over |
| dose-response |
| sporulation |
| germination |
| spoilage |
| metabolite production |