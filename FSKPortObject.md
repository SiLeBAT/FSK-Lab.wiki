FSK-Lab introduces a custom [KNIME port object](https://www.knime.com/docs/api/index.html?org/knime/core/node/port/class-use/PortObject.PortObjectSerializer.html) to exchange models across its nodes.

# Implementation
* Project: `de.bund.bfr.knime.fsklab.nodes`
* Class: `de.bund.bfr.knime.fsklab.FskPortObject`

# Contents
The `FSKPortObject` contains:
* Model script (`String`)
* Parameters script (`String`)
* Visualization script (`String`)
* Model metadata encoded as a RAKIP Generic model.
* R workspace file with the results of running the model. It may be `null` if the model has not been run.
* List of library files. Files of the libraries used by the model.

# Serializer
`FskPortObject` implements its own [PortObjectSpecSerializer](https://www.knime.com/docs/api/org/knime/core/node/port/PortObject.PortObjectSerializer.html) that loads and saves the contents of each `FskPortObject` in a workflow.

`Serializer` deals with the following ZipEntries.

| Order | Name | Is mandatory | Description |
| :---: | :--- | :----------: | :---------- |
| 1 | model.R | Mandatory | Model script |
| 2 | param.R | Mandatory | Parameters script |
| 3 | viz.R | Mandatory | Visualization script |
| 4 | metaData | Optional | RAKIP generic model |
| 5 | workspace | Optional | Workspace file |
| 6 | library.list | Optional | Libraries names |

The `Serializer#loadPortObject` method also installs, through [LibRegistry](https://github.com/SiLeBAT/FSK-Lab/wiki/LibRegistry), all the needed R libraries by the current FSK model. This way, the R libraries are obtained when the workflow is opened.

# Mapping of RAKIP and EMF metadata 1.0.3

## Predefined simple EMF types
In FSKML the implementation of the metadata is based on EMF and the following simple EMF types:
* *EString*
* *EBoolean*
* *EDate*
* *EInt*

## General structure
Every RAKIP model involves four main metadata components: general information, scope, data background and model math. In FSKML a JSON object contains four key-value pairs with the classes described in this document.

| Key | Class |
| :-- | :-- |
| "generalInformation" | GeneralInformation |
| "scope" | Scope |
| "dataBackground" | DataBackground |
| "modelMath" | ModelMath |

This translate to a JSON object with these four attributes:
```json
{
      "generalInformation" : {},
      "scope" : {},
      "dataBackground" : {},
      "modelMath" : {}
}
```

## Assay
Mapping of RAKIP Assay and FSKML Assay.

| Property | Type | Property | Type |
| :------- | :--- | :------- | :--- |
| Assay name | String | assayName | EString |
| Assay description	| String | assayDescription | EString |
| Percentage of moisture | String | percentageOfMoisture | EString |
| Percentage of fat	| String | percentageOfFat | EString |
| Limit of detection | String | limitOfDetection | EString |
| Limit of quantification | String | limitOfQuantification | EString |
| Left-censored data | String | leftCensoredData | EString |
| Range of contamination | String | rangeOfContamination | EString |
| Uncertainty value | String | uncertaintyValue | EString |

Example:
```json
{
      "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//Assay",
      "assayName" : "Bradford protein assay",
      "assayDescription" : "spectroscopic analytical procedure used to measure the concentration of protein in a solution. It is subjective, i.e., dependent on the amino acid composition of the measured protein",
      "limitOfDetection" : "30-300",
      "limitOfQuantification" : "5000 - 8000",
      "rangeOfContamination" : "500-4000"
}
```

## Contact

| Property | Type |
| :------- | :--- |
| title | EString |
| familyName | EString |
| givenName | EString |
| email | EString |
| telephone | EString |
| streetAddress | EString |
| country | EString |
| city | EString |
| zipCode | EString |
| region | EString |
| timeZone | EString |
| gender | EString |
| note | EString |
| organization | EString |

Example:
```json
{
      "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//Contact",
      "title" : "Dr.",
      "familyName" : "Romanov",
      "givenName" : "Natalia",
      "email" : "black_widow@marvel.com",
      "telephone" : "030 12345",
      "streetAddress" : "Nahmitzer Damm 40",
      "country" : "Russian Federation",
      "city" : "Berlin",
      "region" : "Berlin-Brandenburg",
      "organization" : "SHIELD"
}
```

## Data Background
Mapping of RAKIP Data_background and FSKML DataBackground.

| Property | Type | Property | Type |
| :------- | :--- | :------- | :--- |
| Study | RAKIP Study | study | Study |
| Study Sample | RAKIP StudySample | studySample | StudySample |
| Dietary assessment method | RAKIP DietaryAssessmentMethod | dietaryAssessmentMethod | DietaryAssessmentMethod |
| Laboratory | RAKIP Laboratory | laboratory | Laboratory |
| Assay | RAKIP Assay | assay | Assay |

Example:
```json
{
    "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//DataBackground",
    "study" : { … },
    "studysample" : […],
    "dietaryassessmentmethod" : […],
    "laboratory" : […],
    "assay" : […],
}
```

## DietaryAssessmentMethod
Mapping of RAKIP DietaryAssessmentMethod and FSKML DietaryAssessmentMethod.

| Property | Type | Property | Type |
| :------- | :--- | :------- | :--- |
| Methodological tool to collect data | String | collectionTool | EString |
| Number of non-consecutive one-day | String | numberOfNonConsecutiveOneDay | EString |
| Dietary software tool | String | softwareTool | EString |
| Number of food items | String | numberOfFoodItems | EString |
| Type of records | String | recordTypes | EString |
| Food descriptors | String | foodDescriptors | EString |

Example:
```json
{
      "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//DietaryAssessmentMethod",
      "collectionTool" : "food diaries",
      "numberOfNonConsecutiveOneDay" : 5,
      "softwareTool" : "FoodWorks",
      "recordTypes" : "Mean of consumption",
      "foodDescriptors" : "(Beet) Sugar"
}
```

## GeneralInformation
Mapping of RAKIP GeneralInformation and FSKML GeneralInformation.

| Property | Type | Property | Type |
| :------- | :--- | :------- | :--- |
Study/Data/Model name | String | name | EString |
Source | String | Source | EString |
Identifier | String | identifier | EString |
Author | VCard | author | Contact |
Creator | VCard | creators | Contact |
Creation date | Date | creationDate | EDate |
Last modified date | Date | modificationDate | ModificationDate |
Rights | String | rights  | EString |
Availability | String | available | EBoolean |
URL | String | 
Format | String | format | EString |
Reference | RAKIP Reference | reference | Reference |
Language | String | language | EString |
Software | String | software | EString |
Language written in | String | languageWrittenIn | EString |
Model category | RAKIP ModelCategory | modelCategory | ModelCategory |
Status | String | status | EString |
Objective | String | objective | EString |
Description | String | decription | EString |

Example:
```json
{
    "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//GeneralInformation",
    "name" : "Toy Model for Testing Purposes",
    "source" : "UNPUBLISHED STUDIES (EXPERIMENTS-OBSERVATIONS): Studies and surveys",
    "identifier" : "Toy_Model_Generic_01",
    "creationDate" : "2018-04-20T00:00:00",
    "rights" : "Creative Commons Attribution-NonCommercial 4.0",
    "format" : ".fskx",
    "language" : "English",
    "software" : "R",
    "languageWrittenIn" : "R 3",
    "status" : "Uncurated",
    "objective" : "Development of a dose-response models for Norwalk virus/ norovirus",
    "description" : "A norovirus dose response model is important for …",
    "modelCategory" : […],
    "creators" : […],
    "reference" : […]
}
```

## Hazard
Mapping of RAKIP Hazard and FSKML Hazard.

| Property | Type | Property | Type |
| :------- | :--- | :------- | :--- |
| Hazard type | String | hazardType | EString |
| Hazard name | String | hazardName | EString |
| Hazard description | String | hazardDescription | EString |
| Hazard unit | String | hazardUnit | EString |
| Adverse effect | String | adverseEffect | EString |
| Source of contamination | String | sourceOfContamination | EString |
| Benchmark Dose (BMD) | String | benchmarkDose | EString |
| Maximum Residue Limit (MRL) | String | maximumResidueLimit | EString |
| No Observed Adverse Affect Level (NOAEL) | String | noObservedAdverseAffectLevel | EString |
| Lowest Observed Adverse Effect Level (LOAEL) | String | lowestObservedAdverseAffectLevel | EString |
| Acceptable Operator Exposure Level (AOEL) | String | acceptableOperatorExposureLevel | EString |
| Acute Reference Dose (ARfD) | String | acuteReferenceDose | EString |
| Acceptable Daily Intake (ADI) | String | acceptableDailyIntake | EString |
| Hazard ind/sum | String | hazardIndSum | EString |

Example:
```json
{
      "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//Hazard",
      "hazardType" : "Organic contaminants",
      "hazardName" : "norovirus (Norwalk-like virus)",
      "hazardDescription" : "novovirus is described as nast and hard to get rid of",
      "hazardUnit" : "CFU",
      "adverseEffect" : "morbitity",
      "sourceOfContamination" : "sewage",
      "maximumResidueLimit" : "0.01 mg/kg",
      "noObservedAdverseAffectLevel" : "10 mg",
      "lowestObservedAdverseAffectLevel" : "40 mg",
      "acceptableOperatorExposureLevel" : "50 mg",
      "acuteReferenceDose" : "80 mg",
      "acceptableDailyIntake" : "20 mg"
}
```

## Laboratory
Mapping of RAKIP Laboratory and FSKML Laboratory.

| Property | Type | Property | Type |
| :------- | :--- | :------- | :--- |
| Laboratory accreditation | String | laboratoryAccreditation | StringObject |
| Laboratory name | String | laboratoryName | EString |
| Laboratory country | String | laboratoryCountry | EString |

Example:
```json
{
      "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//Laboratory",
      "laboratoryName" : "National High Magnetic Field Laboratory",
      "laboratoryCountry" : "United States",
      "laboratoryAccreditation" : [ {
        "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//StringObject",
        "value" : "Accredited"
      }]
}
```

## ModelCategory
Mapping of RAKIP ModelCategory and FSKML ModelCategory.

| Property | Type | Property | Type |
| :------- | :--- | :------- | :--- |
| Model Class | String | modelClass | EString |
| Model Sub-Class | String | modelSubClass | StringObject |
| Model Class comment | String | modelClassComment | EString |
| Basic process | String | basicProcess | EString |

Example:
```json
{
      "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//ModelCategory",
      "modelClass" : "Dose-response model",
      "modelClassComment" : "This Model Class is very special"
}
```

## ModelEquation
Mapping of RAKIP ModelEquation and FSKML ModelEquation.

| Property | Type | Property | Type |
| :------- | :--- | :------- | :--- |
| Model equation name | String | modelEquationName | EString |
| Model equation class/distribution | String | modelEquationClass | EString |
| Model equation reference | RIS | reference | Reference |
| Model equation / Script | String | modelEquation | EString |
| Hyphotesis of the model | String | hypothesisOfTheModel | StringObject |

## ModelMath
Mapping of RAKIP ModelMath and FSKML ModelMath.

| Property | Type | Property | Type |
| :------- | :--- | :------- | :--- |
| Parameter / Factor / Input / Output / “Data column” |RAKIP Parameter |parameter |Parameter |
| Quality measures |RAKIP Quality measures |qualityMeasures |StringObject |
| Model equation | |modelEquation |ModelEquation |
| Fitting procedure |String |fittingProcedure |EString |
| Exposure |RAKIP Exposure |exposure |Exposure |
| Events |String |event |StringObject |

Example:
```json
{
    "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//ModelMath",
    "parameter" : […],
    "qualityMeasures" : [ {
      "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//StringObject",
      "value" : "{\"SSE\":0.0,\"MSE\":0.2,\"RMSE\":0.3,\"Rsquared\":0.9,\"AIC\":0.0,\"BIC\":1.0}"
    } ]
  }
```

## Parameter
Mapping of RAKIP Parameter and FSKML Parameter.

| Property | Type | Property | Type |
| :------- | :--- | :------- | :--- |
| Parameter ID | String | parameterID | EString |
| Parameter classification | String | parameterClassification | ParameterClassification |
| Parameter name | String | parameterName | EString |
| Parameter description | String | parameterDescription | EString |
| Parameter unit | String | parameterUnit | EString |
| Parameter unit category | String | parameterUnitCategory | EString |
| Parameter data type | String | parameterDataType | ParameterType |
| Parameter source | String | parameterSource | EString |
| Parameter subject | String | parameterSubject | EString |
| Parameter distribution | String | parameterDistribution | EString |
| Parameter value | String | parameterValue | EString |
| Parameter Reference | String | reference | Reference |
| Parameter variability subject | String | parameterVariabilitySubject | EString |
| Parameter value max | String | parameterValueMin | EString |
| Parameter value min | String | parameterValueMax | EString |
| Parameter error | String | parameterError | EString |

### ParameterClassification

| Literal | Name | Value |
| :------ | :--- | :---- |
| null | null | -1 |
| Constant | Constant | 0 |
| Input | Input | 1 |
| Output | Output | 2 |

### ParameterType

| Literal | Name | Value |
| :------ | :--- | :---- |
| null | null | -1 |
| Integer | Integer | 0 |
| Double | Double | 1 |
| Number | Number | 2 |
| Date | Date | 3 |
| File | File | 4 |
| Boolean | Boolean | 5 |
| Vector[number] | VectorOfNumbers | 6 |
| Vector[string] | VectorOfStrings | 7 |
| Matrix[number,number] | MatrixOfNumbers | 8 |
| Matrix[string,string] | MatrixOfStrings | 9 |
| Object | Object | 10 |
| Other | Other | 11 |
| String | String | 12 |

```json
{
      "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//Parameter",
      "parameterID" : "Dose_matrix",
      "parameterClassification" : "Input",
      "parameterName" : "Dose_matrix",
      "parameterDescription" : "matrix with GEC NoV for each serving (rows=servings; columns = number of different employee-teams that prepare food)",
      "parameterUnit" : "Others",
      "parameterUnitCategory" : "Other",
      "parameterDataType" : "Matrix[number,number]",
      "parameterSource" : "Article",
      "parameterSubject" : "Animal",
      "parameterDistribution" : "Bernoulli 1",
      "parameterValue" : "as.matrix(read.table(file =\"Dose_matrix.csv\",sep=\",\", header = TRUE, row.names=1))",
      "parameterVariabilitySubject" : "days",
      "parameterValueMin" : "10000.0",
      "parameterValueMax" : "0.0",
      "parameterError" : "0.5"
}
```

## PopulationGroup
Mapping of RAKIP PopulationGroup and FSKML PopulationGroup.

| Property | Type | Property | Type |
| :------- | :--- | :------- | :--- |
Population name | String | populationName | EString
Target population | String | targetPopulation | EString
Population Span (years) | String | populationSpan | StringObject
Population description | String | populationDescription | StringObject
Population age | String | populationAge | StringObject
Population gender | String | populationGender | EString
BMI | String | bmi | StringObject
Special diet groups | String | specialDietGroups | StringObject
Pattern consumption | String | patternConsumption | StringObject
Region | String | region | StringObject
Country | String | country | StringObject
Risk and population factors | String | populationRiskFactor | StringObject
Season | String | season | StringObject

Example:
```json
{
      "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//PopulationGroup",
      "populationName" : "human consumer, no age specification",
      "targetPopulation" : "seniors",
      "populationGender" : "50% male ",
      "populationDescription" : [ {
        "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//StringObject",
        "value" : "80% are considered susceptible to infection"
}
```

## Product
Mapping of RAKIP Product and FSKML Product.

| Property | Type | Property | Type |
| :------- | :--- | :------- | :--- |
| Product/matrix name | String | productName | EString |
| Product/matrix description | String | productDescription | EString |
| Product/matrix unit | String | productUnit | EString |
| Method of production | String | productionMethod | EString |
| Packaging | String | packaging | EString |
| Product treatment | String | productTreatment | EString |
| Country of origin | String | originCountry | EString |
| Area of origin | String | originArea | EString |
| Fisheries area | String | fisheriesArea | EString |
| Date of production | Date | productionDate | EDate |
| Date of expiry | Date | expiryDate | EDate |

Example:
```json
{
      "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//Product",
      "productName" : "Lettuce",
      "productDescription" : "fresh german lettuce",
      "productUnit" : "g",
      "productionMethod" : "Organic production",
      "packaging" : "Packed",
      "productTreatment" : "Freezing",
      "originCountry" : "Germany",
      "originArea" : "Aachen, Kreisfreie Stadt",
      "fisheriesArea" : "Arctic Sea",
      "productionDate" : "3911-10-30T00:00:00",
      "expiryDate" : "3911-12-01T00:00:00"
}
```

## Reference
Mapping of RAKIP Reference and FSKML Reference.

| Property | Type | Property | Type |
| :------- | :--- | :------- | :--- |
| Is_reference_description? | Bolean  | isReferenceDescription | EBoolean
| Publication type | RIS | publicationType | PublicationType
| Publication year | RIS | publicationDate | EDate
| PubMed ID | RIS | pmid | EString
| Publication DOI | RIS | doi | EString
| Publication Author List | RIS | authorList | EString
| Publication Title | RIS | publicationTitle | EString
| Publication Abstract | RIS | publicationAbstract | EString
| Publication Journal/Vol/Issue etc | |publicationJournal | EString
| | | publicationVolume | EInt
| | | publicationIssue | EInt
| Publication Status | RIS | publicationStatus | EString
| Publication website | RIS | publicationWebsite | EString
| Comment | RIS | comment | EString

### PublicationType
Enumeration of publication types in FSKML taken from RIS.

| Literal | Name | Value |
| :------ | :--- | :---- |
| null | null | -1 |
| Abstract | ABST | 0 |
| Audiovisual material | ADVS | 1 |
| Aggregated Database | AGGR | 2 |
| Ancient Text | ANCIENT | 3 |
| Art Work | ART | 4 |
| Bill | BILL | 5 |
| Blog | BLOG | 6 |
| Whole book | BOOK | 7 |
| Case | CASE | 8 |
| Book chapter | CHAP | 9 |
| Chart | CHART | 10 |
| Classical Work | CLSWK | 11 |
| Computer Program | COMP | 12 |
| Conference proceeding | CONF | 13 |
| Conference paper | CPAPER | 14 |
| Catalog | CTLG | 15 |
| Data file | DATA | 16 |
| Online Database | DBASE | 17 |
| Dictionary | DICT | 18 |
| Electronic Book | EBOOK | 19 |
| Electronic Book Section | ECHAP | 20 |
| Edited Book | EDBOOK | 21 |
| Electronic Article | EJOUR | 22 |
| Web Page | ELECT | 23 |
| Encyclopedia | ENCYC | 24
| Equation | EQUA | 25 |
| Figure | FIGURE | 26 |
| Generic | GEN | 27 |
| Government Document | GOVDOC | 28 |
| Grant | GRANT | 29 |
| Hearing | HEAR | 30 |
| Internet Communication | ICOMM | 31 |
| In Press | INPR | 32 |
| Journal | JOUR | 33 |
| Journal (full) | JFULL | 34 |
| Legal Rule or Regulation | LEGAL | 35 |
| Manuscript | MANSCPT | 36 |
| Map | MAP | 37 |
| Magazine article | MGZN | 38 |
| Motion picture | MPCT | 39 |
| Online Multimedia | MULTI | 40 |
| Music score | MUSIC | 41 |
| Newspaper | NEWS | 42 |
| Pamphlet | PAMP | 43 |
| Patent | PAT | 44 |
| Personal communication | PCOMM | 45 |
| Report | RPRT | 46 |
| Serial publication | SER | 47 |
| Slide | SLIDE | 48 |
| Sound recording | SOUND | 49 |
| Standard | STAND | 50 |
| Statute | STAT | 51 |
| Thesis/Dissertation | THES | 52 |
| Unpublished work | UNPB | 53 |
| Video recording | VIDEO | 54 |

Example:
```json
{
      "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//Reference",
      "isReferenceDescription" : true,
      "publicationType" : "Pamphlet",
      "publicationDate" : "3805-07-02T00:00:00",
      "doi" : "10.1111/risa.12758",
      "authorList" : "Jack Bauer, Kiefer Sutherland",
      "publicationTitle" : "Quantitative Risk Assessment of Norovirus Transmission in Food Establishments: Evaluating the Impact of Intervention Strategies and Food Employee Behavior on the Risk Associated with Norovirus in Foods",
      "publicationAbstract" : "This research looks at the work of Margaret C. Anderson, the editor of the Little Review.  The review published first works by Sherwood Anderson, James Joyce, Wyndham Lewis, and Ezra Pound.  This research draws upon mostly primary sources including memoirs, published letters, and a complete collection of the Little Review. Most prior research on Anderson focuses on her connection to the famous writers and personalities that she published and associated with.  This focus undermines her role as the dominant creative force behind one of the most influential little magazines published in the 20th Century. This case example shows how little magazine publishing is arguably a literary art",
      "publicationStatus" : "Accepted",
      "publicationWebsite" : "https://www.nature.com",
      "comment" : "publisher demanded edits"
}
```

## SpatialInformation

Mapping of RAKIP SpatialInformation and FSKML PopulationGroup.

| Property | Type | Property | Type |
| :------- | :--- | :------- | :--- |
| Region | String | region | StringObject |
| Country | String | country | StringObject |

Example:
```json
{
      "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//SpatialInformation",
      "region" : "Bayern",
      "country" : "Germany"
}
```

## Scope

Mapping of RAKIP Scope and FSKML Scope.

| Property | Type | Property | Type |
| :------- | :--- | :------- | :--- |
| Product/Matrix | RAKIP Product/Matrix | product | Product |
| Hazard | RAKIP Hazard | hazard | Hazard |
| Population Group | RAKIP PopulationGroup | populationGroup | PopulationGroup |
| General comment | String | generalComment | EString |
| Temporal information | String | temporalInformation | EString |
| Spatial information | RAKIP SpatialInformation | spatialInformation | SpatialInformation |

Example:
```json
{
    "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//Scope",
    "generalComment" : "(General Comment) The Scope of this model is universal",
    "temporalInformation" : "1990 - 2000",
    "product" : [ {
      "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//Product",
      "productName" : "Lettuce",
      "productDescription" : "fresh german lettuce",
      "productUnit" : "g",
      "productionMethod" : "Organic production",
      "packaging" : "Packed",
      "productTreatment" : "Freezing",
      "originCountry" : "Germany",
      "originArea" : "Aachen, Kreisfreie Stadt",
      "fisheriesArea" : "Arctic Sea",
      "productionDate" : "3911-10-30T00:00:00",
      "expiryDate" : "3911-12-01T00:00:00"
    }
}
```

## Study
Mapping of RAKIP Study and FSKML Study.

| Property | Type | Property | Type |
| :------- | :--- | :------- | :--- |
| Study Identifier | String | studyIdentifier | EString |
| Study Title | String | studyTitle | EString |
| Study Description | String | studyDescription | EString |
| Study Design Type | String | studyDesignType | EString |
| Study Assay Measurement Type | String | studyAssayMeasurementType | EString |
| Study Assay Technology Type | String | studyAssayTechnologyType | EString |
| Study Assay Technology Platform | String | studyAssayTechnologyPlatform | EString |
| Accreditation procedure for the assay technology | String | accreditationProcedureForTheAssayTechnology | EString |
| Study Protocol Name | String | studyProtocolName | EString |
| Study Protocol Type | String | studyProtocolType | EString |
| Study Protocol Description | String | studyProtocolDescription | EString |
| Study Protocol URI | String | studyProtocolURI | URI |
| Study Protocol Version | String | studyProtocolVersion | EString |
| Study Protocol Parameters Name | String | studyProtocolParametersName | EString |
| Study Protocol Components Name | String | studyProtocolComponentsName | EString |
| Study Protocol Components Type | String | studyProtocolComponentsType | EString |

Example:
```json
{
      "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//Study",
      "studyIdentifier" : "Study_Generic_Sheet_1",
      "studyTitle" : "Quantitative Risk Assessment of Norovirus Transmission in Food Establishments: Evaluating the Impact of Intervention Strategies and Food Employee Behavior on the Risk Associated with Norovirus in Foods",
      "studyDescription" : "This Study will show, wether the FSK Lab will correctly read and run a generic and fully annotated model",
      "studyDesignType" : "Trial and Error",
      "studyAssayMeasurementType" : "It works or it doesn't",
      "studyAssayTechnologyType" : "Anatomic-pathologic Tests",
      "studyAssayTechnologyPlatform" : "Orbital Platform",
      "accreditationProcedureForTheAssayTechnology" : "ISO/IEC17025",
      "studyProtocolName" : "Extraction Protocol Of FSK",
      "studyProtocolType" : "Extraction Protocol",
      "studyProtocolDescription" : "The protocol is definitly not made up",
      "studyProtocolURI" : "https://url-for-study-protocol-location.bfr.bund.de",
      "studyProtocolVersion" : "version 1.0",
      "studyProtocolParametersName" : "Parameter 1",
      "studyProtocolComponentsName" : "windows pc",
      "studyProtocolComponentsType" : "hardware"
}
```

## StudySample
Mapping of RAKIP StudySample and FSKML StudySample.

| Property | Type | Property | Type |
| :------- | :--- | :------- | :--- |
| Sample Name (ID) | String | sampleName | EString |
| Protocol of sample collection | String | protocolOfSampleCollection | EString |
| Sampling strategy | String | samplingStrategy | EString |
| Type of sampling program | String | typeOfSamplingProgram | EString |
| Sampling method | String | samplingMethod | EString |
| Sampling plan | String | samplingPlan | EString |
| Sampling weight | String | samplingWeight | EString |
| Sampling size | String | samplingSize | EString |
| Lot size unit | String | lotSizeUnit | EString |
| Sampling point | String | samplingPoint | EString |

Example:
```json
{
      "eClass" : "http://BfR/bund/de/knime/model/metadata_V1.0.3#//StudySample",
      "sampleName" : "Sample 1",
      "protocolOfSampleCollection" : "SampleID_1",
      "samplingStrategy" : "Convenient sampling",
      "typeOfSamplingProgram" : "Diet study",
      "samplingMethod" : "According to Reg 152/2009",
      "samplingPlan" : "Random sampling",
      "samplingWeight" : "description of the method employed to compute sampling weight (nonresponse-adjusted weight)",
      "samplingSize" : "10000.0",
      "lotSizeUnit" : "log10(CFU/25g)",
      "samplingPoint" : "Catering"
}
```