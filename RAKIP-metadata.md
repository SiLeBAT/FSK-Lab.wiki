# GenericModel

## Assay

| Properties | Type |
| ---------- | ---- |
| name | String |
| description | String |

## DataBackground

| Properties | Type |
| ---------- | ---- |
| study | Study |
| studySample | StudySample |
| dietaryAssessmentMethod | DietaryAssessmentMethod |
| laboratoryAccreditation | `List<String>` |
| assay | [`Assay`](https://github.com/SiLeBAT/FSK-Lab/wiki/RAKIP-metadata#assay) |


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
| modelCategory | [`ModelCategory`](https://github.com/SiLeBAT/FSK-Lab/wiki/RAKIP-metadata#modelcategory) |
| status | Status |
| objective | String |
| description | String |

## GenericModel

| Properties | Type |
| ---------- | ---- |
| generalInformation | [`GeneralInformation`](https://github.com/SiLeBAT/FSK-Lab/wiki/RAKIP-metadata#genericmodel) |
| scope | Scope |
| dataBackground | [`DataBackground`](https://github.com/SiLeBAT/FSK-Lab/wiki/RAKIP-metadata#databackground) |
| modelMath | [`ModelMath`](https://github.com/SiLeBAT/FSK-Lab/wiki/RAKIP-metadata#modelmath) |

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
| exposure | [`Exposure`](https://github.com/SiLeBAT/FSK-Lab/wiki/RAKIP-metadata#exposure) |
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

## Product

## Scope

## Simulation

## Study

## StudySample

