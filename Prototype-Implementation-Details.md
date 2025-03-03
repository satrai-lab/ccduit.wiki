# Code Documentation  

## Knowledge Base KB
Before exploring the details of the API modules, it's essential to first discuss the storage unit, as every API interacts with it to manage and store the context it is responsible for.

In **CCDUIT**, all context is represented using the **NGSI-LD data model** in **JSON-LD format**. To handle this efficiently, **the Knowledge Base (KB)** has been implemented as an **Orion-LD Docker container**, using the latest available version (`fiware/orion-ld:1.0.0`). This container provides a **built-in NGSI-LD API**, supporting CRUD operations to manage context.

When data is posted to **Orion-LD**, it is efficiently stored in a **MongoDB Docker container** (`mongo:3.6`), which serves as its backend storage. **Orion-LD** optimizes data handling within **MongoDB**, reducing the complexity of database management and ensuring seamless integration with **context management APIs**. This setup enables a streamlined development process, allowing us to focus on API functionalities without dealing with low-level database operations.

***

### NGSI-LD Framework
As discussed, our software is built on the **NGSI-LD** **framework**. To better understand the following sections, we encourage you to familiarize yourself with **NGSI-LD**.

**NGSI-LD** is a **comprehensive framework** that includes the **NGSI-LD Context Broker**, with a focus on the **Orion-LD** Context Broker. This broker provides a **built-in NGSI-LD API**, a **RESTful API** that queries data represented in the **NGSI-LD data model**, primarily in **JSON-LD** format. The actual data is stored in a **MongoDB** database.

Within this framework, **NGSI-LD entities** follow a structured format where `id`, `type`, and `@context` are mandatory fields. These entities are designed to ensure semantic interoperability within the ecosystem.

For a deeper understanding of **NGSI-LD**, its framework, and the importance of the `@context` property in entity representation, refer to this [detailed guide](https://ngsi-ld-tutorials.readthedocs.io/en/latest/index.html).

***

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
  `"id": "urn:ngsi-ld:Federation:Federation2",   `  _// Unique identifier for the federation_    
  `"type": "Federation",`  // Entity type  
  `"name": { "type": "Property", "value": "Federation2" },   ` _// Name of the federation_   
  `"areaCovered": { "type": "Property", "value": "6000m2" },   `  _// Geographic area covered by the federation_  
  `"includesCommunities": { "type": "Relationship", "object": ["urn:ngsi-ld:Community:Community2"] },   `  _// Communities that are part of this federation_  
  `"numberOfNodes": { "type": "Property", "value": 1 },   ` _// Number of communities in the federation_    
  `"partOfFederation": { "type": "Relationship", "object": [] },   `  _// If this federation is part of a larger federation (empty if independent)_  
 ` "structure": { "type": "Property", "value": "hierarchical" },   `  _// Structural organization of the federation (e.g., hierarchical, flat)_  
 ` "topology": { "type": "Property", "value": "ring" },   ` // _Network topology of the federation (e.g., mesh, ring, star)_   
  `"usesConnections": { "type": "Relationship", "object": [] }   `   _// Initially empty; will be updated automatically when a data interaction is created_

***

**Community NGSI-LD entity:**  
`{`  
 `"@context": [`  
 `              "https://raw.githubusercontent.com/NiematKhoder/test/main/Context.json",`  
 `              "https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context-v1.6.jsonld"`  
 `            ],`  
  `"id": "urn:ngsi-ld:Community:Community2",   `  _// Unique identifier for the community_  
  `"type": "Community",   `  _// Entity type_  
  `"name": { "type": "Property", "value": "Community2" },   ` _// Name of the community_   
  `"connectionDetails": {`  
    `                     "type": "Property",`  
    `                     "value":`   
    `                             { "endpoint": "http://localhost:1032/ngsi-ld/v1/entities",`  _// The endpoint where this community's actual data resides_  
    `                              "protocol": "HTTP" }` _// Communication protocol used for data exchange_   
  `                      },`  
  `"geographicalLocation": { "type": "Property", "value": "" },   `  _// Optional field for geographic details_  
  `"hasDataModels": { "type": "Relationship", "object": ["urn:ngsi-ld:DataModel:datamodel2"] },   ` _// Associated data models_ 
  `"lastUpdated": { "type": "Property", "value": "2025 10:13:47 GMT" },   `  _// Timestamp of the last update_  
  `"origin": { "type": "Property", "value": "France" },   `  _// Country or location where the community originates_
  `"partOfFederation": { "type": "Relationship", "object": ["urn:ngsi-ld:Federation:Federation2"] },   `  _// Federation to which this community belongs_  
  `"roleInFederation": { "type": "Property", "value": "Weather Data Provider" }   `  _// Community's role within the federation_  
`}`  

***

**DataModel NGSI-LD entity:**   
`{`  
  `"@context": [`  
    `           "https://raw.githubusercontent.com/NiematKhoder/test/main/Context.json",`  
    `           "https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context-v1.6.jsonld"`  
  `            ],`  
  `"id": "urn:ngsi-ld:DataModel:datamodel2",   ` _// Unique identifier for the data model_    
  `"type": "DataModel",   ` _// Entity type_   
  `"name": { "type": "Property", "value": "NGSI-LD" },   `  _// Name of the data model_  
  `"description": { "type": "Property", "value": "A metadata schema for weather observations, facilitating semantic interoperability." },`  
  `"modelFormat": { "type": "Property", "value": "JSON" },   `_// Format in which the model is represented_    
  `"ontology": { "type": "Property", "value": "https://schema.org/Weather" },   `  _// Ontology defining the data model's semantics_    
  `"ontologyURL": { "type": "Property", "value": "https://schema.org/docs/weather.html" },   `  _// URL linking to ontology documentation_  
  `"ontologyVersion": { "type": "Property", "value": "1.0" },   ` _// Version of the ontology used_   
  `"associated_Communities": { "type": "Relationship", "object": ["urn:ngsi-ld:Community:Community2"] }   `  _// Communities using this data model_  
`}`   

***

### Policy Management Service

The code also includes another service called `Policy_Management_Service.py`, which is connected to two brokers: the Mosquitto broker, acting as the synergy engine, and Orion-LD broker. We will discuss their details later. This service allows the federation admin to create, delete, and retrieve policies.

When an admin creates a policy entity, it is published on the topic:
`Federation/urn:ngsi-ld:Federation:{providerFederation_ID}/Policy/urn:ngsi-ld:ContextPolicy:{policy_ID}`
Additionally, the policy is stored in the knowledge base (KB) using the built-in NGSI-LD API. Each policy entity maintains a relationship with its corresponding federation. 

To update a policy, the admin recreates the policy entity. The existing policy is replaced with the updated version, ensuring that the latest information is reflected. This updated policy is then republished on the designated topic and stored in the knowledge base (KB) using the NGSI-LD API.

The list below illustrates how a policy is represented in NGSI-LD.

`{  
  "id": "urn:ngsi-ld:ContextPolicy:Policy1",   ` // _Unique identifier for the policy_  
  `"type": "ContextPolicy",   `  _// Entity type_  
  `"name": { "type": "Property", "value": "Policy1" },   `  _// Name of the policy_  
  `"description": { "type": "Property", "value": "Allows sharing and forwarding data publicly." },`  
  `"providerFederation": { "type": "Relationship", "object": "Federation1" },   ` _// Federation that owns this policy_    
  `"permittedContextTypes": { "type": "Property",`   
`                             "value": `  
`                                      ["community",`  
`                                       "federation",`   
`                                       "policies", `  
`                                       "functions",`   
`                                       "datamodels"] },   `_// Types of contexts this policy allow to share_  
  `"sharingRules": { "type": "Property", "value":`  
    `                 [{ "Federation2": { "canReceive": true, "canForward": true } },   ` _// Defines sharing permissions with Federation2_   
    `                 { "public": { "canReceive": true, "canForward": true } }] },   `  _// Allows public data sharing and forwarding_     
  `"modificationPolicy": { "type": "Property",`   
`                          "value":`   
`                                 { "lastModified": "2025-01-29T10:14:47Z",   ` _// Timestamp of the last modification_  
 `                                  "modifiedBy": "" } },   `  _// Admin or system modifying the policy_  
  `"Geographic_Restrictions": { "type": "Property", "value": [] }   `  _// Geographic limitations for applying this policy (empty means no restrictions)_   
`}`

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
  `"id": "urn:ngsi-ld:Function:convert_ngsi_ld_to_brick1",   `  _// Unique identifier for the function_  
  `"type": "Function",  `  _// Entity type_  
  `"description": { "type": "Property", "value": "Converts NGSI-LD data model to Brick." },   `_// Function purpose_    
  `"version": { "type": "Property", "value": "1.0" },   ` _// Version of the function_   
  `"callFunction": { "type": "Property", "value": "convert_ngsi_ld_to_brick" },  `  _// Function name to be executed in data interaction_  
  `"modelFrom": { "type": "Property", "value": "NGSI-LD" },   `  _// Source data model_  
  `"modelTo": { "type": "Property", "value": "Brick" },   `  _// Target data model_  
  `"packages": { "type": "Property", "value": ["rdflib", "datetime", "json"] },   ` _// Required dependencies/packages_   
  `"usageGuide": { "type": "Property", "value": "Accepts JSON input, outputs TTL format." }   ` _// Instructions for using the function_   
`}`  

![](https://github.com/satrai-lab/ccduit/blob/main/images/diagram3.png)

***

### Collaboration Initiation Service
The Collaboration Initiation Service, implemented in the `Initiate_Collaboration_Service.py` file, allows the **federation administrator** to initiate collaboration with another federation. This process is managed through the `send_collaboration_request` function, which creates a **Collaboration Request** that is both **stored in the local knowledge base (KB)** and **published to the destination federation’s Mosquitto broker** on the following topic:
`urn:ngsi-ld:Federation:{receiver_Fed_ID}/Collaboration/requests/{request_id}`
This service includes multiple functions to ensure that the collaboration process reaches a clear outcome—either a successful collaboration establishment or a request refusal. However, as this section focuses on the **API aspect**, the additional functionalities will be discussed later.

When an admin creates a **collaboration request**, a corresponding **NGSI-LD request entity** is generated and stored in the **KB**, ensuring that the interaction is managed efficiently within the federation framework.  

`{`  
  `"id": "urn:ngsi-ld:CollaborationRequest:339db4be-fe67-42dd-a770-459da7c9aadf",`  
  `"type": "CollaborationRequest",`  
  `"policiesTopics": { "type": "Relationship", "object": ["Federation/urn:ngsi-ld:Federation:Federation2/Policy/urn:ngsi-ld:ContextPolicy:Policy2"] },  
 ` _// To be discussed later_    
  `"policyID": { "type": "Property", "value": "urn:ngsi-ld:ContextPolicy:Policy1" },   `_// Policy to be respected by the destination federation_  
  `"receiver": { "type": "Property", "value": "urn:ngsi-ld:Federation:Federation2" },   ` _// Federation receiving the request_  
  `"requestDetails": { "type": "Property", "value": "Federation1 sends Collaboration Request to Federation2" },   ` _// Description of the request_  
  `"sender": { "type": "Property", "value": "urn:ngsi-ld:Federation:Federation1" },   `  _// Federation initiating the request_  
  `"senderAddress": { "type": "Property", "value": "localhost:1884" },  `_// Address of the sender, used by the receiver federation to post its collaboration response_  
  `"timestamp": { "type": "Property", "value": "2025-01-29T10:18:38Z" },   `_// Timestamp of the request_  
  `"status": { "type": "Property", "value": "Pending" }   `_// Current status of the request (e.g., Pending, Active, Refused); will be updated automatically based on the corresponding response_  
`}`  
 
![](https://github.com/satrai-lab/ccduit/blob/main/images/diagram5.png)

### Interaction Handling Service
The `Interaction_Handling_Service.py` is a service that manages various functionalities related to data interactions. It enables a federation's user or admin to initiate an interaction, requesting data from a community within a collaborating federation. The retrieved data is then delivered to a specific community within the requesting federation. While CCDUIT automates this interaction, we will discuss its details later.

For now, our focus is on the **API aspect** of the service, which allows users to create, remove, and retrieve interactions using the `built-in NGSI-LD API`. When an interaction is initiated, an `Interaction` entity is created, represented in NGSI-LD, and stored in the knowledge base (KB). The representation of this entity is shown in the list below.

Once the entity is created, relationships with other entities are established, dynamically updating the overall property graph, as illustrated in the figure below.

`{`  
  `"@context": [`  
    `           "https://raw.githubusercontent.com/NiematKhoder/test/main/Context.json",`  
    `           "https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context-v1.6.jsonld"`  
  `            ],`  
  `"id": "urn:ngsi-ld:CommunityInteraction:Community2:Community1:80c250ce",   `  _// Unique identifier for the community interaction_  
  `"type": "CommunityInteraction",   `   _// Entity type_  
  `"connectionStatus": { "type": "Property", "value": "active" },   `  _// Status of the interaction (e.g., active, inactive)_    
  `"connectionType": { "type": "Property", "value": "community" },   `  _// Indicates that this interaction occurs between two communities_    
  `"initiatedBy": { "type": "Property", "value": "urn:ngsi-ld:Federation:Federation1" },   ` _// Federation that initiated the interaction_     
  `"SourceSpecificPath": { "type": "Property", "value": "/?type=OccupancyReading" },   `  _// Path for retrieving source data_  
  `"TargetSpecificPath": { "type": "Property", "value": "community2/occupancy" },   `  _// Path for storing/transmitting data to the target_  
  `"fromC": { "type": "Property", "value": "Community2" },   ` _// Source community providing the source data_   
  `"towardsC": { "type": "Property", "value": "Community1" },   ` _// Target community receiving the data (belongs to the initiating federation)_    
  `"processId": { "type": "Property", "value": 29828 },   ` _// ID of the interaction process handling the lifecycle of the interaction_   
  `"source_data_model": { "type": "Property", "value": "NGSI-LD" },   `_// Data model used by the source community_   
  `"target_data_model": { "type": "Property", "value": "Brick" }   `  _// Data model used by the target community_  
`}`    
![](https://github.com/satrai-lab/ccduit/blob/main/images/diagram6.png)

### `app.py`
The `app.py` module serves as the **FastAPI** application within the software, providing the **user API layer**. This module acts as an **interface** between the **user/admin** and the mentioned **services**, ensuring seamless interaction.

It does not contain any business logic; instead, it facilitates communication by handling user requests on one side and delegating them to the **business and data access layers** on the other. This structure ensures a clear separation of concerns and maintains a modular, scalable architecture.this is the module in the software that hosts a fastAPI, where ut allows user/admin to interact with, this is the user api layer that does not include any logic it interact with the user from a side and with the services that act as a buisiness and data access layer on the other side.  
![](https://github.com/satrai-lab/ccduit/blob/main/images/API_Sevice.png)

***

## Synergy Engine
The **Synergy Engine** is a crucial component implemented through three distinct modules:  
`collaboration_monitoring.py`  
`policy_monitoring.py`  
`MQTT_Bridge.py`  

These modules work together to ensure **context and policy synchronization** during the **collaboration** and **interaction** processes.   

At its core, the Synergy Engine is a Mosquitto broker, running as a Docker container, with these modules interacting with it to fulfill its primary role.    

Currently, **only policy synchronization has been implemented**, while **context synchronization** is yet to be developed.   

***

### Policy Monitoring Module

The `policy_monitoring.py` module is responsible for **monitoring, storing, and forwarding policies** between federations using **MQTT communication**. The process begins with the **`Policy_monitoring()`** function, which initializes an MQTT client (`policy_client`) and subscribes to **policy-related topics** (`Federation/+/Policy/#`) to detect **policy updates**. The logic behind this approach is that when a **federation creates a policy**, it **publishes it** on its **local broker** under the topic:  
```plaintext
Federation/Current_Federation_ID/Policy/Policy_ID
```  
Similarly, when the **current federation collaborates with another federation**, the **collaborating federation** **publishes its policy on the current federation’s broker** under the same topic:  
```plaintext
Federation/Current_Federation_ID/Policy/Policy_ID
```  
This ensures that the **current federation receives and stores** the policies of its collaborating federations, allowing for **policy synchronization and enforcement** across the network.  

When a **policy update** is received, the **`on_message_policy(client, userdata, msg)`** function is triggered, which **parses the JSON policy** and processes it accordingly. First, the function **stores the policy** in the **Orion-LD Context Broker** using **`store_policy(policy)`**, ensuring only **newer versions** of the policy are retained by comparing timestamps. Next, it determines whether the policy **should be forwarded** by calling **`forward_policies_to_federations(policy, topic, publisher_ID)`**. This function **retrieves all federations** that the receiving federation **collaborates with** by calling **`fetch_response_by_federation(federation_id, current_federation_id_in_collab, publisherID)`**, which in turn calls **`fetch_response_by_federation_receiver(federation_id)`**. The logic behind this approach is that the function does not explicitly retrieve all collaborating federations from the KB in a single query. Instead, it **fetches collaboration responses** where the **current federation is the sender** that initiated the collaboration and the **status is active**, extracting the **receiver ID** which represents the collaborating federation. Additionally, it **fetches collaboration requests** where the **current federation is the receiver** and the **status is active**, extracting the **sender federation ID** that initiated the collaboration. This ensures that all **actively collaborating federations** are identified dynamically, without requiring a predefined list of collaborators.  
To prevent redundant forwarding, the function **excludes the publisher ID**, meaning the federation that originally provided the policy **will not receive it again** from the federation that is currently processing the update. This prevents policy loops, ensuring that policies do not circulate indefinitely in the network. If policy **forwarding is allowed**, the function **`setup_bridge(SOURCE_BROKER, SOURCE_PORT, DESTINATION_BROKERS, SOURCE_TOPIC)`** is called to **establish MQTT bridges** between brokers, enabling **seamless policy synchronization** across federations. Once the policy is successfully **forwarded**, the **bridge disconnects**, ensuring **efficient message propagation** without creating unnecessary network congestion. The **entire workflow runs continuously**, guaranteeing **real-time policy synchronization** across federations while ensuring compliance with **policy-sharing rules** and **preventing redundant updates**.

***

### Collaboration Phase
The **collaboration phase** is a crucial step where a federation initiates collaboration with another to enable **data interaction** and **retrieval from communities** in the destination federation. As discussed in the [[Collaboration Initiation Service section](https://github.com/satrai-lab/ccduit/wiki/Prototype-Implementation-Details#collaboration-initiation-service)](https://github.com/satrai-lab/ccduit/wiki/Prototype-Implementation-Details#collaboration-initiation-service), successful collaboration requires both federations to run the **`collaboration_monitoring`** and **`policy_monitoring`** services. The **collaboration monitoring** service subscribes to two MQTT topics:  
- `"urn:ngsi-ld:Federation/Federation_ID/Collaboration/requests/#"` to listen for incoming collaboration requests.  
- `"urn:ngsi-ld:Federation/Federation_ID/Collaboration/responses/#"` to receive responses from other federations.  

To simplify the explanation, **Fed1** represents the requesting federation and **Fed2** the receiving federation. Fed1 sends a **collaboration request** to Fed2, including the **request ID**, **sender federation ID (Fed1)**, **sender address** (Mosquitto broker details), the **policy ID** Fed2 must comply with, and the **request status set to `"Pending"`**. Additionally, the request contains **`policiesTopics`**, a field generated by **`create_topics_2_new_collaborators`**, which retrieves all **policy-related topics** relevant to the collaboration. This function **subscribes to `"Federation/+/policy/*"`** and processes each retrieved policy, adding topics that **allow forwarding to Fed2**. For example, if **Fed3 has a policy that allows forwarding to Fed2**, its topic will be added to the request as `"federation/urn...:Fed3/policy/urn:..policy3"`. The completed request is then **published on Fed2’s Mosquitto broker**.

Since Fed2 is already subscribed to the request topic, it **receives and stores the request in its Knowledge Base (KB)**. It extracts **Fed1’s ID** and calls **`get_most_suitable_policy`**, which evaluates **Fed2’s policies** and scores them based on **sharing rules and permitted contexts**. If no valid policy exists, the function returns `False`, prompting Fed2 to update the request status to **"Refused"** and publish a response indicating rejection. Fed1, upon receiving this response, marks the request **"Refused"**, terminating the process.

If **a valid policy is found**, Fed2 updates the request status to **"Active"** and generates a response entity with **status `"OK"`**, the **selected policy ID**, and **policiesTopics** (generated by `create_topics_2_new_collaborators`). Fed2 retrieves **Fed1’s Mosquitto broker address** and performs two actions:  
1. **Publishes the selected policy** on `"Federation/Fed1/policy/policy1"` to **Fed1's broker**.   
2. **Publishes each policy on its respective topic** retrieved the dictionary generated by `create_topics_2_new_collaborators` to **Fed1's broker**. 

Fed1 then **stores the response and updates the request status to `"Active"`**, finalizing the collaboration. It reciprocates by **publishing its own policy** on **Fed2’s broker (`Federation/Fed2/policy/policy1`)** and calling `create_topics_2_new_collaborators` to retrieve **other policies** for **publication on Fed2’s broker**. This marks the **completion of the collaboration**, enabling **data exchange and interaction**.

A key aspect of this process is that **sharing only the policy ID of the two federations is not enough**; it is also necessary to share policies from **other federations they collaborate with** (if those policies allow sharing). This is **essential for initiating the policy synchronization network**, as **policy monitoring** services will now continue the **synchronization process**, ensuring all federations remain updated.

After **successful collaboration**, federations must **manually exchange their context** since **automatic exchange has not yet been implemented**. Each federation’s admin must access the **context exchange service via `app.py`**, providing the **newly collaborated federation’s ID** (excluding the `"urn:..."` prefix). The API **communicates with `Context_Exchange_Service.py`**, which retrieves **all federations, communities, and data models** from the collaborating federation based on **policy permissions**. The module then **shares the current federation’s context** with the newly added federation, ensuring that all **context exchanges respect the policy rules**. Since the current federation also **maintains context about other federations**, it verifies whether their **policies allow sharing** and **determines what type of context (federations, communities, or data models) can be exchanged**.

This structured workflow ensures that federations **synchronize policies**, **establish collaboration**, and **exchange contextual data efficiently**, **maintaining compliance with access control rules** while fostering **a distributed and interoperable federation ecosystem**. 

***

### Interaction Handling
The **`Interaction_Handling_Service.py`** module is responsible for managing **real-time data exchanges between communities** in different federations while ensuring compliance with **existing policies**. It achieves this by **initiating, validating, monitoring, and terminating interactions**. When an interaction is created, it first undergoes a **validation process** where the system checks whether the interaction adheres to **policy rules** and verifies that the **specified communities exist** within the federations involved. Only if these conditions are met does the system proceed to the actual **interaction process** and **monitoring phase**. At this stage, two separate processes are **spawned**: one to handle the **data exchange** (`interaction_process()`) and another to **monitor policy compliance** (`monitor_Interaction()`). The system retrieves the **process ID** and registers it in the **interaction entity** stored in the **Knowledge Base (KB)** to track the interaction throughout its lifecycle.  

The **`interaction_process()`** function is the core component responsible for managing **data exchange, protocol conversion, and data model transformation**. In its current implementation, it supports **MQTT and HTTP protocols** and handles data transformation between **NGSI-LD and Brick formats**. The function begins by retrieving the **source and target communities**, determining their **communication protocols**, and establishing **connections accordingly**. If the data models differ, it calls **`find_mapping()`**, which searches for a **conversion function** capable of transforming data from the **source format** to the **target format**. Once identified, this **conversion function** is stored as a **callable function**, which will be automatically applied **in each iteration** of the interaction.   

The **monitoring process** (`monitor_Interaction()`) ensures that the interaction remains **compliant with policies** throughout its execution. The function **subscribes to policy topics** and listens for **any updates or modifications** to the governing policies. If a policy change **revokes permission** for data exchange, `monitor_Interaction()` detects this and triggers **`terminate_Interaction()`**, which **immediately stops the data exchange** and updates the **interaction entity in the KB** to reflect the termination status.  

In essence, the **`Interaction_Handling_Service.py`** module provides a **fully automated mechanism** for **protocol bridging, data model conversion, and policy-based data exchange**, ensuring that **federated systems remain interoperable while enforcing access control rules dynamically**. The **interaction process** continuously transforms data while ensuring it adheres to federated **governance policies**, and the **monitoring process** safeguards against **unauthorized data sharing**, making the entire exchange **secure, efficient, and policy-compliant**. 🚀

***

### Interaction Engine
The **`create_interaction()`** function is responsible for **initiating an interaction** by retrieving and validating the necessary information before passing it to **`interaction_process()`**, which acts as the interaction engine. When an interaction is created, it retrieves the **data path from the interaction entity**, as well as the **protocols and endpoints** by querying the **Knowledge Base (KB)** for the **source and destination communities**. The **source community** is the entity that **provides the data**, while the **destination community** belongs to the **federation that initiated the interaction** and is responsible for **receiving the data**. The **protocol type and connection details** (such as the **server address and port**) are extracted from the **`connectionDetails`** property of each community entity. Additionally, the function retrieves the **source and destination data models** and searches the KB for the corresponding **mapping function**, which is a **callable function stored in the KB**, while its **actual source code** resides in **`Function_Repository.py`**. This function is then provided as an **input to `interaction_process()`**, ensuring that any necessary **data transformation** occurs dynamically throughout the interaction.  

Once `interaction_process()` is launched, it **handles protocol bridging** and **data transformation** based on the retrieved configurations. If the **source protocol is MQTT**, the function subscribes to the **MQTT topic** specified in the interaction entity as source path and **retrieves the actual data using the `on_message` function**. If a **data model conversion** is required, the stored **mapping function is applied** before sending the data to the destination. If the **destination protocol is also MQTT**, the converted data is **published on the topic specified as destination path**. However, if the **destination protocol is HTTP**, the data is **sent using an HTTP POST request** to the **destination path provided in the interaction entity**.  

If the **source protocol is HTTP**, `interaction_process()` periodically retrieves the data via an **HTTP GET request** from the **source path**. It is important to note that **the user should configure the retrieval period based on the expected data update frequency** to avoid excessive or insufficient data retrieval. Once the data is fetched, the function **determines whether a data model conversion is needed** before forwarding it. If the **destination protocol is MQTT**, an **MQTT client is created** to **publish the data to the destination topic**. If the **destination protocol is HTTP**, the data is **sent via an HTTP POST request** to the designated **destination path**.  

This entire process ensures **seamless interoperability** between communities by **dynamically adapting data formats and protocols** while respecting federation-defined policies. 


***

### Interaction Monitoring 
The **`monitor_Interaction()`** function is responsible for continuously **monitoring an active interaction** to ensure that it **remains compliant with federation policies**. Once an interaction is initiated, this function **subscribes to the policy topic** associated with the interaction to detect **any updates or modifications** to the governing policies. Since interactions are governed by predefined **sharing rules**, any change in the policy—such as **revoking access, modifying sharing permissions, or restricting data flow**—can **invalidate the interaction**, requiring immediate action.  

The **monitoring process** begins by retrieving the **policy ID** from the **interaction entity** stored in the **Knowledge Base (KB)** and subscribing to the relevant **MQTT topic** where policy updates are published. If a **policy update is detected**, the function **retrieves the new policy definition** and evaluates whether the **interaction is still permitted** under the updated rules. If the new policy **restricts or prohibits data exchange**, `monitor_Interaction()` triggers **`terminate_Interaction()`**, which **immediately stops the interaction**, removes it from the KB, and **updates its status** to `"Terminated"` in the federation’s records.  

Additionally, **monitor_Interaction() ensures fault tolerance** by periodically verifying that the **interaction process is still active** and that no unexpected failures have occurred. If the interaction process crashes or encounters errors, this function **logs the event**, **notifies the system**, and attempts to **restart or safely terminate** the interaction.  

By continuously enforcing **policy compliance and interaction stability**, **monitor_Interaction()** guarantees that federations maintain **secure and controlled data exchanges**, preventing unauthorized interactions and ensuring **dynamic policy enforcement in real time**. 

***

[Previous CCDUIT Architecture](https://github.com/satrai-lab/ccduit/wiki/CCDUIT-Architecture)
[Next Tutorials](https://github.com/satrai-lab/ccduit/wiki/Tutorials)