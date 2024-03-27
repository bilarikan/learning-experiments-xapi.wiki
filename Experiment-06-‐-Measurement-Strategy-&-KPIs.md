# xAPI Statement Examples

## Statement 1: Assessment Initialization

- **Actor**: 
  ```json
  "account": {
    "homePage": "https://moodle.cybercompany.com",
    "name": "10 digit employee id"
  },
  "name": "User's Name"
  ```
- **Verb**:
  ```json
  "id": "http://adlnet.gov/expapi/verbs/initialized",
  "display": {"en-US": "initialized"}
  ```
- **Object**:
  ```json
  "id": "https://id.assessment/859e78da-f0f3-4ddc-aa03-d10573bad2c0",
  "type": "http://adlnet.gov/expapi/activities/assessment",
  "name": "Cybersecurity Pretest",
  "description": {
    "en-US": "This is the cybersecurity pretest"
  }
  ```
- **Activity Extensions**:
  ```json
  {
    "http://id.tincanapi.com/extension/assessment-type": "pretest"
  }
  ```
- **Result**: N/A
- **Timestamp**:
  ```json
  "timestamp": "YYYY-MM-DDT00:00:00+00:00"
  ```
- **Context Extensions**: N/A

## Statement 2: Assessment Termination

- **Actor**: 
  ```json
  "account": {
    "homePage": "https://moodle.cybercompany.com",
    "name": "10 digit employee id"
  },
  "name": "User's Name"
  ```
- **Verb**:
  ```json
  "id": "http://adlnet.gov/expapi/verbs/terminated",
  "display": {"en-US": "terminated"}
  ```
- **Object**:
  ```json
  "id": "https://id.assessment/859e78da-f0f3-4ddc-aa03-d10573bad2c0",
  "type": "http://adlnet.gov/expapi/activities/assessment",
  "name": "Cybersecurity Pretest",
  "description": {
    "en-US": "This is the cybersecurity pretest"
  }
  ```
- **Activity Extensions**:
  ```json
  {
    "http://id.tincanapi.com/extension/assessment-type": "pretest"
  }
  ```
- **Result**:
  ```json
  {
    "duration": "",
    "success": true,
    "completion": true,
    "score": {
      "scaled": "N",
      "raw": "N",
      "min": 0,
      "max": 100
    }
  }
  ```
- **Timestamp**:
  ```json
  "timestamp": "YYYY-MM-DDT00:00:00+00:00"
  ```
- **Context Extensions**: N/A

## Statement 3: Question Response

- **Actor**: 
  ```json
  "account": {
    "homePage": "https://moodle.cybercompany.com",
    "name": "10 digit employee id"
  },
  "name": "User's Name"
  ```
- **Verb**:
  ```json
  "id": "http://adlnet.gov/expapi/verbs/responded",
  "display": {"en-US": "responded"}
  ```
- **Object**:
  ```json
  "id": "https://id.question/b8a9dfda-e16c-4023-9166-ccc9e770ae3f",
  "type": "http://adlnet.gov/expapi/activities/cmi.interaction",
  "interactionType": "TBD - list all questions question types & distractors",
  "name": "Question Name",
  "description": {
    "en-US": "Actual Assessment Question/Interaction"
  }
  ```
- **Result**:
  ```json
  {
    "response": "user's response",
    "completion": true or false
  }
  ```
- **Timestamp**:
  ```json
  "timestamp": "YYYY-MM-DDT00:00:00+00:00"
  ```
- **Parent Activity**:
  ```json
  "type": "http://adlnet.gov/expapi/activities/assessment",
  "id": "https://id.assessment/859e78da-f0f3-4ddc-aa03-d10573bad2c0"
  ```
- **Context Extensions**: 
  ```json
 