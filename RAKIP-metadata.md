# GenericModel

## Assay

| Properties | Type |
| ---------- | ---- |
| name | String |
| description | String |

## DataBackground

| Properties | Type |
| ---------- | ---- |
| study | [`Study`](https://github.com/SiLeBAT/FSK-Lab/wiki/RAKIP-metadata#study) |
| studySample | [`StudySample`](https://github.com/SiLeBAT/FSK-Lab/wiki/RAKIP-metadata#studysample) |
| dietaryAssessmentMethod | [`DietaryAssessmentMethod`](https://github.com/SiLeBAT/FSK-Lab/wiki/RAKIP-metadata#dietaryassessmentmethod) |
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
| product | [`Product`](https://github.com/SiLeBAT/FSK-Lab/wiki/RAKIP-metadata#product) |
| hazard | [`Hazard`](https://github.com/SiLeBAT/FSK-Lab/wiki/RAKIP-metadata#hazard) |
| populationGroup | [`PopulationGroup`](https://github.com/SiLeBAT/FSK-Lab/wiki/RAKIP-metadata#populationgroup) |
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