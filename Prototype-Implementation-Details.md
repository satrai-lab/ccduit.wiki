# Code Documentation
Our software is built on the **NGSI-LD framework**. To better understand the following sections, we encourage you to familiarize yourself with NGSI-LD.

**NGSI-LD** is a comprehensive **framework** that includes the **NGSI-LD Context Broker**, specifically focusing on the **Orion-LD** Context Broker. This broker provides a **built-in NGSI-LD API**, a **RESTful API** designed to query data represented in the **NGSI-LD data model**, primarily in **JSON-LD** format. The actual data is stored as JSON in a **MongoDB** database.

Within this framework, NGSI-LD entities follow a structured representation where `id`, `type`, and `@context` are mandatory fields. These entities adhere to the NGSI-LD data model, ensuring semantic interoperability.

For a deeper understanding of NGSI-LD, its framework, and the importance of the @context property in entity representation, refer to this [detailed guide](https://ngsi-ld-tutorials.readthedocs.io/en/latest/index.html).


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
  `"id": "urn:ngsi-ld:Federation:Federation2",`  _// Unique identifier for the federation_  
  `"type": "Federation",`  // Entity type
  `"name": { "type": "Property", "value": "Federation2" },` // Name of the federation 
  `"areaCovered": { "type": "Property", "value": "6000m2" },`  // Geographic area covered by the federation
  `"includesCommunities": { "type": "Relationship", "object": ["urn:ngsi-ld:Community:Community2"] },`  // Communities that are part of this federation
  `"numberOfNodes": { "type": "Property", "value": 1 },`  
  `"partOfFederation": { "type": "Relationship", "object": [] },`  
 ` "structure": { "type": "Property", "value": "hierarchical" },`  
 ` "topology": { "type": "Property", "value": "ring" },`  
  `"usesConnections": { "type": "Relationship", "object": [] }`  
`}`
Note that the `"usesConnections"` relationship is starting with empty table values and it will be filled automatically later when a data interaction is created. 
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
The Collaboration Initiation Service, implemented in the `Initiate_Collaboration_Service.py` file, enables the federation administrator to initiate collaboration with another federation. This process is managed through the `send_collaboration_request` function, which creates a **Collaboration request** that is stored in the local knowledge base (KB) and published to the destination federation’s Mosquitto broker on the topic:
`urn:ngsi-ld:Federation:{receiver_Fed_ID}/Collaboration/requests/{request_id}`
This service includes several functions to ensure that the collaboration process reaches a definitive outcome—either the successful establishment of collaboration between the two federations or the refusal of the request. However, since this section focuses on the **API aspect** of the service, the additional functions will be discussed later. 

### Interaction Handling Service
The `Interaction_Handling_Service.py` is a service that manages various functionalities related to data interactions. It enables a federation's user or admin to initiate an interaction, requesting data from a community within a collaborating federation. The retrieved data is then delivered to a specific community within the requesting federation. While CCDUIT automates this interaction, we will discuss its details later.

For now, our focus is on the **API aspect** of the service, which allows users to create, remove, and retrieve interactions using the `built-in NGSI-LD API`. When an interaction is initiated, an `Interaction` entity is created, represented in NGSI-LD, and stored in the knowledge base (KB). The representation of this entity is shown in the list below.

Once the entity is created, relationships with other entities are established, dynamically updating the overall property graph, as illustrated in the figure below.

`{`  
  `"@context": [`  
    `           "https://raw.githubusercontent.com/NiematKhoder/test/main/Context.json",`  
    `           "https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context-v1.6.jsonld"`  
  `            ],`  
  `"id": "urn:ngsi-ld:CommunityInteraction:Community2:Community1:80c250ce",`  
  `"type": "CommunityInteraction",`  
  `"connectionStatus": { "type": "Property", "value": "active" },`  
  `"connectionType": { "type": "Property", "value": "community" },`  
  `"initiatedBy": { "type": "Property", "value": "urn:ngsi-ld:Federation:Federation1" },`  
  `"SourceSpecificPath": { "type": "Property", "value": "/?type=OccupancyReading" },`  
  `"TargetSpecificPath": { "type": "Property", "value": "community2/occupancy" },`  
  `"fromC": { "type": "Property", "value": "Community2" },`  
  `"towardsC": { "type": "Property", "value": "Community1" },`  
  `"processId": { "type": "Property", "value": 29828 },`  
  `"source_data_model": { "type": "Property", "value": "NGSI-LD" },`  
  `"target_data_model": { "type": "Property", "value": "Brick" }`  
`}`  
![](https://github.com/satrai-lab/ccduit/blob/main/images/diagram4.png)
