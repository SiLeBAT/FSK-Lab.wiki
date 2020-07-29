# New technologies
- Embedded H2 database with RAKIP vocabularies.
- Internal microservice

## Embedded database
The RAKIP vocabularies have been rewritten to a tiny embedded H2 database that is initialized and stored in the ~/.fsk folder. This database includes the following tables:
* availability
* collection_tool
* country
* fish_area
* format
* hazard_type
* hazard
* ind_sum
* laboratory_accreditation
* language
* model_class
* model_subclass
* basic_process
* model_equation_class
* packaging
* parameter_distribution
* parameter_source
* parameter_subject
* population
* prodmeth
* prodTreat
* product_matrix
* publication_status
* publication_type
* region
* rights
* sampling_method
* sampling_point
* sampling_program
* software
* sources
* status
* unit_category
* accreditation_procedure
* parameter_datatype

For more information on the tables and their content please see https://github.com/RakipInitiative/vocabularies.

## Internal microservice
Located at de.bund.bfr.knime.fsklab.service.

The microservice included in FSK-Lab is started in a separated thread with KNIME and dies when KNIME closes. This service is running at port 8080 and allows to communicate the Java implementation of the nodes or backend with the Javascript views through AJAX calls. One of the uses currently is to expose the vocabularies DB to the editor that used to take a BLOB passed as a fake JS source to the JS view.

The service has three endpoints:

* getById/:vocabulary/:id
* getAll/:vocabulary
* getAllNames/:vocabulary

getById retrieves a single item from the passed :vocabulary with the passed id as an integer. If the item is not found, it returns an empty Optional.

getAll retrieves all the information of all the items in the passed :vocabulary. If the table is empty, it returns an empty array.

getAllNames is similar to getAll but only returns the names of all the items in the passed :vocabulary. If the table is empty, it returns an empty array.

Finally, the :vocabulary parameter only takes one of the following values:
* availability
* collection_tool
* country
* fish_area
* format
* hazard_type
* hazard
* ind_sum
* laboratory_accreditation
* language
* model_class
* model_subclass
* basic_process
* model_equation_class
* packaging
* parameter_distribution
* parameter_source
* parameter_subject
* population
* prodmeth
* prodTreat
* product_matrix
* publication_status
* publication_type
* region
* rights
* sampling_method
* sampling_point
* sampling_program
* software
* sources
* status
* unit_category
* accreditation_procedure
* parameter_datatype

# Swagger metadata definition
The metadata classes are generated with Swagger Codegen 2 for an Swagger YAML definition and located in the de.bund.bfr.knime.fsklab.metadata.model for version 1.0.4.

All the model classes are extending a generic Model class with the only requirement to set the *modelType* attribute. Each model class has an unique value and this value is later used in the nodes to identify the model classes.

| Java class | modelType |
| - | - |
| GenericModel | genericModel |
| DataModel | dataModel |
| PredictiveModel | predictiveModel |
| OtherModel | otherModel |
| ToxicologicalModel | toxicologicalModel |
| DoseResponseModel | doseResponseModel |
| ExposureModel | exposureModel |
| ProcessModel | processModel |
| ConsumptionModel | consumptionModel |
| HealthModel | healthModel |
| RiskModel | riskModel |
| QraModel | qraModel |

# BfR JS libraries
Located at de.bund.bfr.knime.fsklab.nodes/js-lib/bfr.

Basic UI elements used in the nodes EditorJS, SimulationConfiguratorJS & Joiner:
- fskmetadata.js: UI schema
- fskutil.js: tiny UI framework, widgets, etc.

## UI schema
JS source that defines all the metadata schemas. The schemas share common metadata elements like parameter or reference. Every metadata element describe each property with attributes:
* id: Name of the property in the metadata schema (Swagger). These must match exactly or otherwise it will not access or save the metadata.
* label: Name of the property in the UI.
* type: Input type in the UI. It defines the kind of input that this property takes.
* description: Originally from the tooltips of the Google spreadsheet defining the schemas. These spreadsheets are not maintained and suggestions and updates are performed directly here.
* vocabulary: Optional property for those metadata definitions that have an asssociated vocabulary. It takes one of the values for the vocabulary parameter of the microservice.
* required: Optional boolean property. It is only included for mandatory properties. When missing, the property is considered non mandatory.

TODO: List of supported types:
- text. Free text. It can have an associated vocabulary.
- text-array. Array of free text. It can have an associated vocabulary.
- url.
- boolean: true/false.
- date: full-date notation as defined by [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339#section-5.6), for example, 2017-07-21
- date-array: Array of dates.
- number. Any number.
- enum. It has an associate vocabulary from which it takes a value. No other values are allowed.


Example property: rights from general information
```json
{
  "id": "rights",
  "label": "Rights",
  "type": "text",
  "description": "Rights granted for usage, distribution and modification of this FSKX file",
  "vocabulary": "right",
  "required": true
}
```

These definitions are piped into the widgets at fskutil to generate automically the UI of the editor node.

## UI framework
fskutil includes a number of HTML widgets and UI handler for each model class. Some of the UI classes are:

| Class | Description |
| - | - |
| SimpleTable | Table for holding multiple values (text-array or date-array) in a single column. |
| AdvancedTable | Multi-column table (eg. parameter table) |
| InputForm | Basic horizontal Bootstrap form for a single property. Supports different types. |
| ArrayForm | Div for editing string arrays. |
| SelectForm | HTML select with an associated vocabulary. |
| Dialog | Modal dialog to enter an item into an AdvancedTable (a parameter). |
| FormPanel | Generic panel for a top-level metadata like general information, scope, model math, etc. |
| TablePanel | Panel for elements with multiple cardinality. It hosts a table for multiple items like products, parameters, references, etc.

Other utility methods are:
* createLabel
* createSubMenu
* addControlledVocabulary

### Handlers
Every model class has an associated handler class that creates the UI for that model class, validates the entered metadata and returns the entered metadata. Every handler has the methods:
* constructor
* get metaData
* validate
* _createPanels
* _createMenus

This methods are later used by the client (editor) transparently independently of the model class.