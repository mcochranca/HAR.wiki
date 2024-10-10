
_Provide in-depth information about each significant part of the project._

#### **5.1. Classification**

- **Files:**
  - `classifier.ts`

- **Description:**
  - Contains algorithms for classifying low-level activities based on extracted features.
  - Implements probabilistic models to associate probabilities with each potential activity.

- **Key Functions:**
  - `classifyLowLevelActivity(features): { [activity: string]: number }`

#### **5.2. Preprocessing**

- **Files:**
  - `dataPreprocessing.ts`
  - `featureExtraction.ts`

- **Description:**
  - Handles cleaning raw sensor data and extracting relevant features for classification.

- **Key Functions:**
  - `processData()`
  - `extractFeatures(data): FeatureSet`

#### **5.3. Sensors**

- **Files:**
  - `sensorCollection.ts`

- **Description:**
  - Manages data collection from sensors.
  - Simulates sensor data if physical sensors are not available.

- **Key Functions:**
  - `startCollection()`
  - `stopCollection()`
  - `getSensorData()`

#### **5.4. Ontology**

- **Files:**
  - `ontologyDefinition.ts`
  - `ontologyPopulation.ts`

- **Description:**
  - Defines the structure of the ontology used to model activities and relationships.
  - Populates the ontology with instances based on sensor data and reasoning results.

- **Key Functions:**
  - `defineOntology()`
  - `addInstance(instance)`
