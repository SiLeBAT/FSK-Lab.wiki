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
| assay | [`Assay`](https://github.com/SiLeBAT/FSK-Lab/wiki/_new#assay) |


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
| modelCategory | ModelCategory |
| status | Status |
| objective | String |
| description | String |

## GenericModel

| Properties | Type |
| ---------- | ---- |
| generalInformation | GeneralInformation |
| scope | Scope |
| dataBackground | [`DataBackground`](https://github.com/SiLeBAT/FSK-Lab/wiki/_new#DataBackground)
| modelMath | ModelMath |
