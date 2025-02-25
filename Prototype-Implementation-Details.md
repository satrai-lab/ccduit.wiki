# Code Documentation
## **Administration API and Gateway API**
### Context Management Service

The codebase includes a service (`Context_Management_Service.py`) that primarily manages context about the federated data space within CCDUIT. Essentially, it leverages an NGSI-LD based RESTful API to manage context within the knowledge base, which is implemented as an Orion-LD Docker container.

These services hosts the NGSI-LD API responsible for registering, updating, retrieving, and deleting context data for federated data spaces. This includes managing entities such as federations, communities, data models. Additionally, the service implements the bidirectional relationships between these context entities—as illustrated in the diagram below.
![property graph diagram](https://github.com/satrai-lab/ccduit/blob/main/images/diagram1.png)

The lists below illustrates how Federation, Community and DataModel  are represented in NGSI-LD.

***

**Federation NGSI-LD entity:**    
`{`  
  `"@context": [`  
  `             "https://raw.githubusercontent.com/NiematKhoder/test/main/Context.json",`  
  `             "https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context-v1.6.jsonld"`  
  `             ],`  
  `"id": "urn:ngsi-ld:Federation:Federation2",`  
  `"type": "Federation",`  
  `"name": { "type": "Property", "value": "Federation2" },`  
  `"areaCovered": { "type": "Property", "value": "6000m2" },`  
  `"includesCommunities": { "type": "Relationship", "object": ["urn:ngsi-ld:Community:Community2"] },`  
  `"numberOfNodes": { "type": "Property", "value": 1 },`  
  `"partOfFederation": { "type": "Relationship", "object": [] },`  
 ` "structure": { "type": "Property", "value": "hierarchical" },`  
 ` "topology": { "type": "Property", "value": "ring" },`  
  `"usesConnections": { "type": "Relationship", "object": [] }`  
`}`

***

**Community NGSI-LD entity:**  
`{`  
 `"@context": [`  
 `              "https://raw.githubusercontent.com/NiematKhoder/test/main/Context.json",`  
 `              "https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context-v1.6.jsonld"`  
 `            ],`  
  `"id": "urn:ngsi-ld:Community:Community2",`  
  `"type": "Community",`  
  `"name": { "type": "Property", "value": "Community2" },`  
  `"connectionDetails": {`  
    `                     "type": "Property",`  
    `                     "value": { "endpoint": "http://localhost:1032/ngsi-ld/v1/entities", "protocol": "HTTP" }`  
  `                      },`  
  `"geographicalLocation": { "type": "Property", "value": "" },`  
  `"hasDataModels": { "type": "Relationship", "object": ["urn:ngsi-ld:DataModel:datamodel2"] },`  
  `"lastUpdated": { "type": "Property", "value": "2025 10:13:47 GMT" },`  
  `"origin": { "type": "Property", "value": "France" },`  
  `"partOfFederation": { "type": "Relationship", "object": ["urn:ngsi-ld:Federation:Federation2"] },`  
  `"roleInFederation": { "type": "Property", "value": "Weather Data Provider" }`  
`}`  

***

**DataModel NGSI-LD entity:**   
`{`  
  `"@context": [`  
    `           "https://raw.githubusercontent.com/NiematKhoder/test/main/Context.json",`  
    `           "https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context-v1.6.jsonld"`  
  `            ],`  
  `"id": "urn:ngsi-ld:DataModel:datamodel2",`  
  `"type": "DataModel",`  
  `"name": { "type": "Property", "value": "NGSI-LD" },`  
  `"description": { "type": "Property", "value": "A metadata schema for weather observations, facilitating semantic interoperability." },`  
  `"modelFormat": { "type": "Property", "value": "JSON" },`  
  `"ontology": { "type": "Property", "value": "https://schema.org/Weather" },`  
  `"ontologyURL": { "type": "Property", "value": "https://schema.org/docs/weather.html" },`  
  `"ontologyVersion": { "type": "Property", "value": "1.0" },`  
  `"associated_Communities": { "type": "Relationship", "object": ["urn:ngsi-ld:Community:Community2"] }`  
`}`  
 

### Policy Management Service

The code also includes another service called `Policy_Management_Service.py`, which is connected to two brokers: the Mosquitto broker, acting as the synergy engine, and Orion-LD broker. We will discuss their details later. This service allows the federation admin to create, delete, and retrieve policies.

When an admin creates a policy entity, it is published on the topic:
`Federation/urn:ngsi-ld:Federation:{providerFederation_ID}/Policy/urn:ngsi-ld:ContextPolicy:{policy_ID}`
Additionally, the policy is stored in the knowledge base (KB) using the built-in NGSI-LD API. Each policy entity maintains a relationship with its corresponding federation. 

To update a policy, the admin recreates the policy entity. The existing policy is replaced with the updated version, ensuring that the latest information is reflected. This updated policy is then republished on the designated topic and stored in the knowledge base (KB) using the NGSI-LD API.

The list below illustrates how a policy is represented in NGSI-LD.

`{  
  "id": "urn:ngsi-ld:ContextPolicy:Policy1",`   
  `"type": "ContextPolicy",`  
  `"name": { "type": "Property", "value": "Policy1" },`  
  `"description": { "type": "Property", "value": "Allows sharing and forwarding data publicly." },`  
  `"providerFederation": { "type": "Relationship", "object": "Federation1" },`  
  `"permittedContextTypes": { "type": "Property", "value": ["community", "federation", "policies", "functions", "datamodels"] },`  
  `"sharingRules": { "type": "Property", "value":`  
    `                 [{ "Federation2": { "canReceive": true, "canForward": true } },`  
    `                 { "public": { "canReceive": true, "canForward": true } }] },`    
  `"modificationPolicy": { "type": "Property", "value": { "lastModified": "2025-01-29T10:14:47Z", "modifiedBy": "" } },`  
  `"Geographic_Restrictions": { "type": "Property", "value": [] }`  
}`

The policy entity maintains two relationships with the Federation entity. The first, providerFederation, indicates the federation to which the policy belongs. The second, defined within sharingRules, specifies whether the policy allows other federations to receive and forward data. Additionally, a policy can grant public access for receiving and forwarding data.

The figure below illustrates the property graph of the entities in the knowledge base after adding the policy entity.
![](https://github.com/satrai-lab/ccduit/blob/main/images/diagram2.png)

### Function Management Service 
The code also includes a service called `Function_Management_Service.py`, which enables the federation admin to create, update, delete, and retrieve converter functions through the built-in NGSI-LD API, interacting with the knowledge base (KB).

Below, you will find a list illustrating how to represent a function in NGSI-LD, along with the overall property graph after adding the function.

These functions play a crucial role in converting data from one format to another. Each function is designed to be developed by a federation-affiliated developer as a callable function, with the source code stored in `Function_Repository.py`. Once implemented, a user/admin from the federation must register the function’s context, as this context will later be used when initiating a data interaction.

During data interaction, the `check_data_model_mapping` function from this service is invoked to identify a direct mapping. In the future, indirect mappings will also be implemented.

**Function NGSI-LD entity:**  
`{`  
  `"@context": [`  
    `           "https://raw.githubusercontent.com/NiematKhoder/test/main/Context.json",`  
    `           "https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context-v1.6.jsonld"`  
  `             ],`  
  `"id": "urn:ngsi-ld:Function:convert_ngsi_ld_to_brick1",`  
  `"type": "Function",`  
  `"description": { "type": "Property", "value": "Converts NGSI-LD data model to Brick." },`  
  `"version": { "type": "Property", "value": "1.0" },`  
  `"callFunction": { "type": "Property", "value": "convert_ngsi_ld_to_brick" },`  
  `"modelFrom": { "type": "Property", "value": "NGSI-LD" },`  
  `"modelTo": { "type": "Property", "value": "Brick" },`  
  `"packages": { "type": "Property", "value": ["rdflib", "datetime", "json"] },`  
  `"usageGuide": { "type": "Property", "value": "Accepts JSON input, outputs TTL format." }`  
`}`  

![](https://github.com/satrai-lab/ccduit/blob/main/images/diagram3.png)

### Collaboration Initiation Service
this service included in the code as `Initiate_Collaboration_Service.py` its main role is to let the admin of the federation initiate a collaboration with another federation. it initiate a collaboration with other Federation through`send_collaboration_request` function, this service provide many functions in order to make sure that the collaboration process is finished with collaboratin between the two federations or refusal of the collaboration request. 
but this collaboration cannot be completed without the running of two main monitoring services, `collaboration_monitoring.py` and `Policy_monitoring.py`,
and since we 
