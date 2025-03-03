# 📖 Code Documentation  

## 🧠 Knowledge Base (KB)  
Before exploring the details of the API modules, it's essential to first discuss the **storage unit**, as every API interacts with it to manage and store the context it is responsible for.

In **CCDUIT**, all context is represented using the **NGSI-LD data model** in **JSON-LD format**. To handle this efficiently, the **Knowledge Base (KB)** has been implemented as an **Orion-LD Docker container**, using the latest available version (`fiware/orion-ld:1.0.0`). This container provides a **built-in NGSI-LD API**, supporting CRUD operations to manage context.

When data is posted to **Orion-LD**, it is efficiently stored in a **MongoDB Docker container** (`mongo:3.6`), which serves as its backend storage. **Orion-LD** optimizes data handling within **MongoDB**, reducing the complexity of database management and ensuring seamless integration with **context management APIs**. This setup enables a streamlined development process, allowing us to focus on API functionalities without dealing with low-level database operations.

---

## 🌍 NGSI-LD Framework  
Our software is built on the **NGSI-LD framework**. To better understand the following sections, we encourage you to familiarize yourself with **NGSI-LD**.

**NGSI-LD** is a **comprehensive framework** that includes the **NGSI-LD Context Broker**, with a focus on the **Orion-LD** Context Broker. This broker provides a **RESTful API** that queries data represented in the **NGSI-LD data model**, primarily in **JSON-LD** format. The actual data is stored in a **MongoDB** database.

Within this framework, **NGSI-LD entities** follow a structured format where `id`, `type`, and `@context` are mandatory fields. These entities are designed to ensure **semantic interoperability** within the ecosystem.

For a deeper understanding of **NGSI-LD**, its framework, and the importance of the `@context` property in entity representation, refer to this **[detailed guide](https://ngsi-ld-tutorials.readthedocs.io/en/latest/index.html)**.

---

## ⚙️ Administration API and Gateway API  

### 🏛️ Context Management Service  
The codebase includes a service (`Context_Management_Service.py`) that primarily manages **context about the federated data space** within CCDUIT. It leverages an NGSI-LD-based **RESTful API** to manage context within the **knowledge base**, which is implemented as an **Orion-LD Docker container**.

This service hosts the **NGSI-LD API**, responsible for **registering, updating, retrieving, and deleting context data** for federated data spaces. This includes managing entities such as **federations, communities, and data models**. Additionally, the service implements **bidirectional relationships** between these context entities, as illustrated in the diagram below:  

![Property Graph Diagram](https://github.com/satrai-lab/ccduit/blob/main/images/diagram1.png)

Below are examples of how **Federation, Community, and DataModel** are represented in NGSI-LD:

### 🏢 Federation NGSI-LD Entity:  
```json
{
  "@context": [
    "https://raw.githubusercontent.com/NiematKhoder/test/main/Context.json",
    "https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context-v1.6.jsonld"
  ],
  "id": "urn:ngsi-ld:Federation:Federation2",
  "type": "Federation",
  "name": { "type": "Property", "value": "Federation2" },
  "areaCovered": { "type": "Property", "value": "6000m2" },
  "includesCommunities": { "type": "Relationship", "object": ["urn:ngsi-ld:Community:Community2"] },
  "numberOfNodes": { "type": "Property", "value": 1 },
  "partOfFederation": { "type": "Relationship", "object": [] },
  "structure": { "type": "Property", "value": "hierarchical" },
  "topology": { "type": "Property", "value": "ring" },
  "usesConnections": { "type": "Relationship", "object": [] }
}
```

### 🏘️ Community NGSI-LD Entity:  
```json
{
  "@context": [
    "https://raw.githubusercontent.com/NiematKhoder/test/main/Context.json",
    "https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context-v1.6.jsonld"
  ],
  "id": "urn:ngsi-ld:Community:Community2",
  "type": "Community",
  "name": { "type": "Property", "value": "Community2" },
  "connectionDetails": {
    "type": "Property",
    "value": {
      "endpoint": "http://localhost:1032/ngsi-ld/v1/entities",
      "protocol": "HTTP"
    }
  },
  "geographicalLocation": { "type": "Property", "value": "" },
  "hasDataModels": { "type": "Relationship", "object": ["urn:ngsi-ld:DataModel:datamodel2"] },
  "lastUpdated": { "type": "Property", "value": "2025 10:13:47 GMT" },
  "origin": { "type": "Property", "value": "France" },
  "partOfFederation": { "type": "Relationship", "object": ["urn:ngsi-ld:Federation:Federation2"] },
  "roleInFederation": { "type": "Property", "value": "Weather Data Provider" }
}

```

### 📊 DataModel NGSI-LD Entity:
```json   
{
  "@context": [
    "https://raw.githubusercontent.com/NiematKhoder/test/main/Context.json",
    "https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context-v1.6.jsonld"
  ],
  "id": "urn:ngsi-ld:DataModel:datamodel2",
  "type": "DataModel",
  "name": { "type": "Property", "value": "NGSI-LD" },
  "description": { "type": "Property", "value": "A metadata schema for weather observations, facilitating semantic interoperability." },
  "modelFormat": { "type": "Property", "value": "JSON" },
  "ontology": { "type": "Property", "value": "https://schema.org/Weather" },
  "ontologyURL": { "type": "Property", "value": "https://schema.org/docs/weather.html" },
  "ontologyVersion": { "type": "Property", "value": "1.0" },
  "associated_Communities": { "type": "Relationship", "object": ["urn:ngsi-ld:Community:Community2"] }
}
```

## 🛡️ Policy Management Service  

The code includes a service called `Policy_Management_Service.py`, which is connected to two brokers:  

- **Mosquitto Broker** – Acts as the **synergy engine** for policy synchronization.  
- **Orion-LD Broker** – Serves as the **knowledge base (KB)** for storing policy entities.  

This service enables the **federation admin** to **create, delete, and retrieve policies** via the built-in **NGSI-LD API**.

### 📝 Policy Creation & Storage  
When an admin **creates a policy entity**, it is:  
1. **Published on the topic:**  
`Federation/urn:ngsi-ld:Federation:{providerFederation_ID}/Policy/urn:ngsi-ld:ContextPolicy:{policy_ID}`
2. **Stored in the Knowledge Base (KB)** using the **NGSI-LD API**.  
3. **Maintains a relationship** with its corresponding **federation entity**.

### 🔄 Policy Update  
To **update a policy**, the admin **recreates the policy entity**. The old version is **replaced** with the updated version, ensuring **only the latest policy information** is stored and published.

### 📜 Policy Representation in NGSI-LD  
```json
{
"id": "urn:ngsi-ld:ContextPolicy:Policy1",
"type": "ContextPolicy",
"name": { "type": "Property", "value": "Policy1" },
"description": { "type": "Property", "value": "Allows sharing and forwarding data publicly." },
"providerFederation": { "type": "Relationship", "object": "Federation1" },
"permittedContextTypes": { "type": "Property", "value": ["community", "federation", "policies", "functions", "datamodels"] },
"sharingRules": { "type": "Property", "value": [
   { "Federation2": { "canReceive": true, "canForward": true } },
   { "public": { "canReceive": true, "canForward": true } }
 ] 
},
"modificationPolicy": { "type": "Property", "value": { "lastModified": "2025-01-29T10:14:47Z", "modifiedBy": "" } },
"Geographic_Restrictions": { "type": "Property", "value": [] }
}
```

## 🔗 Policy Relationships  

Each **policy entity** maintains two key relationships with the **Federation entity**:  

1. **Provider Federation (`providerFederation`)**  
   - Indicates the **federation to which the policy belongs**.  
   
2. **Sharing Rules (`sharingRules`)**  
   - Defines whether the **policy allows other federations** to **receive and forward data**.  
   - Additionally, a policy can **grant public access** for **receiving and forwarding data**.

📌 **Diagram Representation:**  

![Policy Graph](https://github.com/satrai-lab/ccduit/blob/main/images/diagram2.png)

---

## ⚙️ Function Management Service  

The **`Function_Management_Service.py`** service allows the **federation admin** to:  
- **Create, update, delete, and retrieve** converter functions via the **NGSI-LD API**.  
- **Interact with the knowledge base (KB)** for function storage and retrieval.  

### 🛠️ Role of Functions  
These **converter functions** play a crucial role in **data transformation** between different formats.  
- Each function is **developed by a federation-affiliated developer** as a **callable function**.  
- The function's **source code** is stored in **`Function_Repository.py`**.  
- A **user/admin must register** the function’s **context** before initiating a **data interaction**.

### 🔄 Function Execution in Data Interactions  
- When **data interaction** occurs, the **`check_data_model_mapping`** function is invoked.  
- It **identifies a direct mapping** between the **source and target data models**.  
- **Future implementations** will support **indirect mappings** for enhanced flexibility.

### 📜 Function Representation in NGSI-LD  
```json
{
  "@context": [
    "https://raw.githubusercontent.com/NiematKhoder/test/main/Context.json",
    "https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context-v1.6.jsonld"
  ],
  "id": "urn:ngsi-ld:Function:convert_ngsi_ld_to_brick1",
  "type": "Function",
  "description": { "type": "Property", "value": "Converts NGSI-LD data model to Brick." },
  "version": { "type": "Property", "value": "1.0" },
  "callFunction": { "type": "Property", "value": "convert_ngsi_ld_to_brick" },
  "modelFrom": { "type": "Property", "value": "NGSI-LD" },
  "modelTo": { "type": "Property", "value": "Brick" },
  "packages": { "type": "Property", "value": ["rdflib", "datetime", "json"] },
  "usageGuide": { "type": "Property", "value": "Accepts JSON input, outputs TTL format." }
}
```
📌 **Diagram Representation:**  

![](https://github.com/satrai-lab/ccduit/blob/main/images/diagram3.png)



## 🤝 Collaboration Initiation Service  

The **Collaboration Initiation Service**, implemented in the `Initiate_Collaboration_Service.py` file, enables the **federation administrator** to **initiate collaboration** with another federation.  

### 🔄 How It Works  
- The process is managed through the **`send_collaboration_request`** function.  
- This function creates a **Collaboration Request** that is:  
  1. **Stored in the Local Knowledge Base (KB)**  
  2. **Published to the Destination Federation’s Mosquitto Broker** on the topic:  
     ```
     urn:ngsi-ld:Federation:{receiver_Fed_ID}/Collaboration/requests/{request_id}
     ```
- The service includes **multiple functions** to ensure the **collaboration process reaches a clear outcome**—either:  
  - ✅ **Successful collaboration establishment**, or  
  - ❌ **Request refusal**  

📌 **Additional functionalities beyond API management will be discussed later.**  

---

## 📜 Collaboration Request Representation in NGSI-LD  

When an admin **creates a collaboration request**, an **NGSI-LD request entity** is generated and stored in the **KB**. This ensures that **federation interactions** are efficiently managed.

```json
{
  "id": "urn:ngsi-ld:CollaborationRequest:339db4be-fe67-42dd-a770-459da7c9aadf",
  "type": "CollaborationRequest",
  "policiesTopics": {
    "type": "Relationship",
    "object": ["Federation/urn:ngsi-ld:Federation:Federation2/Policy/urn:ngsi-ld:ContextPolicy:Policy2"]
  },
  "policyID": { "type": "Property", "value": "urn:ngsi-ld:ContextPolicy:Policy1" },
  "receiver": { "type": "Property", "value": "urn:ngsi-ld:Federation:Federation2" },
  "requestDetails": { "type": "Property", "value": "Federation1 sends Collaboration Request to Federation2" },
  "sender": { "type": "Property", "value": "urn:ngsi-ld:Federation:Federation1" },
  "senderAddress": { "type": "Property", "value": "localhost:1884" },
  "timestamp": { "type": "Property", "value": "2025-01-29T10:18:38Z" },
  "status": { "type": "Property", "value": "Pending" }
}
```
📌 **Diagram Representation:**  

![](https://github.com/satrai-lab/ccduit/blob/main/images/diagram5.png)

## 🔄 Interaction Handling Service  

The **`Interaction_Handling_Service.py`** is responsible for managing **data interactions** between federations.  
This service enables a **federation's user or admin** to:  
- **Initiate an interaction**, requesting data from a **community within a collaborating federation**.  
- **Retrieve data** and **deliver it** to a specific community **within the requesting federation**.  

📌 **While CCDUIT automates this interaction, the following section focuses on its API functionalities.**  

---

## 🔧 API Functionalities  
The **built-in NGSI-LD API** allows users to:  
1. **Create** interactions  
2. **Remove** interactions  
3. **Retrieve** interactions  

### 🛠️ How Interactions Work  
- When an interaction is **initiated**, an **`Interaction` entity** is created.  
- This entity is:  
  - **Stored in the Knowledge Base (KB)**.  
  - **Represented in NGSI-LD format** (as shown below).  
  - **Linked dynamically** to relevant entities.  
- These relationships **update the overall property graph**, as seen in the **diagram below**.  

---

## 📜 Interaction Representation in NGSI-LD  

```json
{
  "@context": [
    "https://raw.githubusercontent.com/NiematKhoder/test/main/Context.json",
    "https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context-v1.6.jsonld"
  ],
  "id": "urn:ngsi-ld:CommunityInteraction:Community2:Community1:80c250ce",
  "type": "CommunityInteraction",
  "connectionStatus": { "type": "Property", "value": "active" },
  "connectionType": { "type": "Property", "value": "community" },
  "initiatedBy": { "type": "Property", "value": "urn:ngsi-ld:Federation:Federation1" },
  "SourceSpecificPath": { "type": "Property", "value": "/?type=OccupancyReading" },
  "TargetSpecificPath": { "type": "Property", "value": "community2/occupancy" },
  "fromC": { "type": "Property", "value": "Community2" },
  "towardsC": { "type": "Property", "value": "Community1" },
  "processId": { "type": "Property", "value": 29828 },
  "source_data_model": { "type": "Property", "value": "NGSI-LD" },
  "target_data_model": { "type": "Property", "value": "Brick" }
}
```
📌 **Diagram Representation:**  

![](https://github.com/satrai-lab/ccduit/blob/main/images/diagram6.png)

## ⚡ `app.py` – User API Layer  

The **`app.py`** module serves as the **FastAPI application** within the software, providing the **user API layer**.  

### 🔧 Functionality  
- **Acts as an interface** between the **user/admin** and the internal services.  
- **Handles API requests** but **does not contain any business logic**.  
- **Delegates requests** to the **business and data access layers**, ensuring:  
  - **Separation of concerns**  
  - **Modular and scalable architecture**  

This module ensures seamless interaction between the **user/admin** and the underlying **services**.  

📌 **Diagram Representation:**  
![API Service](https://github.com/satrai-lab/ccduit/blob/main/images/API_Sevice.png)

---

## 🛠️ Synergy Engine  

The **Synergy Engine** is a crucial component implemented through three distinct modules:  

- **`collaboration_monitoring.py`**  
- **`policy_monitoring.py`**  
- **`MQTT_Bridge.py`**  

### 🔄 Purpose  
These modules work together to ensure:  
✔ **Context synchronization** *(Future development)*  
✔ **Policy synchronization** *(Currently implemented)*  

At its core, the **Synergy Engine** operates as a **Mosquitto broker**, running as a **Docker container**. The three modules interact with this broker to **facilitate policy synchronization and enforce collaboration rules**.

---

## 🔍 Policy Monitoring Module  

The **`policy_monitoring.py`** module is responsible for:  
✔ **Monitoring, storing, and forwarding policies** between federations.  
✔ **Utilizing MQTT communication** for real-time policy updates.  

🚀 The process begins with the **`Policy_monitoring()`** function, which initializes an MQTT client (`policy_client`) and to detect **policy updates** it subscribes to **policy-related topics**  
``` bash
Federation/+/Policy/# 
```  
The logic behind this approach is that when a **federation creates a policy**, it **publishes it** on its **local broker** under the topic:  
```plaintext
Federation/Current_Federation_ID/Policy/Policy_ID
```  
Similarly, it identifies its collaborators who are eligible to receive policy updates based on the policy's permissions. If allowed, it locates these collaborators and publishes the updated policy to their respective local brokers under the same topic:

```plaintext
Federation/Current_Federation_ID/Policy/Policy_ID
```
This ensures that the **current federation receives and stores** the policies of its collaborating federations, allowing for **policy synchronization and enforcement** across the network. 
 
###  🔄 workflow of Policy Synchronization 
When a **policy update** is received, the **`on_message_policy(client, userdata, msg)`** function is triggered:
 - The function **parses the JSON policy**.  
   - Stores the policy in the **Orion-LD Context Broker** using:  

     ```python
     store_policy(policy)
     ```
   - Ensures **only newer versions** of the policy are retained by **comparing timestamps**.
  
Next, It determines whether the policy **should be forwarded** by calling **`forward_policies_to_federations(policy, topic, publisher_ID)`** :  
1. This function **retrieves all federations** that the receiving federation **collaborates with** by calling:

  ```python
  fetch_response_by_federation(federation_id, current_federation_id_in_collab, publisherID)
  ```

  * The above function, in turn, calls:
    
    ```python
    fetch_response_by_federation_receiver(federation_id)
    ```
      * The logic behind this approach is that **retrieving all collaborating federations** but not explicit retrieval from the **KB** in a single query. Instead, it **fetches collaboration responses** with status is **active** where the **current federation is the sender** that initiated the collaboration, extracting the **receiver ID** which represents the collaborating federation. Additionally, it **fetches collaboration requests** with status is **active** where the **current federation is the receiver**, extracting the **sender federation ID** that initiated the collaboration. This ensures that all **actively collaborating federations** are identified dynamically, without requiring a predefined list of collaborators. 
 
   * **To prevent redundant forwarding**, the function **excludes the publisher ID**, meaning the federation that originally provided the policy **will not receive it again** from the federation that is currently processing the update. This prevents policy loops, ensuring that policies do not circulate indefinitely in the network. 

2. **Establishing MQTT Bridges** for Forwarding Policy 
   If policy forwarding is **allowed**, **Creates MQTT bridges** between brokers, enabling seamless **policy synchronization** by calling the function:  
     ```python
     setup_bridge(SOURCE_BROKER, SOURCE_PORT, DESTINATION_BROKERS, SOURCE_TOPIC)
     ``` 
Once **policy forwarding is completed**, the bridge **disconnects** to:  
     - **Ensure efficient message propagation**  
     - **Avoid unnecessary network congestion**  

📌 **This workflow runs continuously, guaranteeing:**  
✔ **Real-time policy synchronization across federations**  
✔ **Compliance with policy-sharing rules**  
✔ **Prevention of redundant updates**   

***

## 🤝 Collaboration Phase  

The **collaboration phase** enables federations to **establish collaboration** and **retrieve data from communities** in a collaborating federation.  

### 🔧 Prerequisites for Collaboration  
Before collaboration can occur, both federations must:  
✔ **Run the `collaboration_monitoring.py` and `policy_monitoring.py` services**.  
✔ **Subscribe to MQTT topics for collaboration tracking:**  
   - `"urn:ngsi-ld:Federation/Federation_ID/Collaboration/requests/#"` *(listens for incoming collaboration requests)*  
   - `"urn:ngsi-ld:Federation/Federation_ID/Collaboration/responses/#"` *(receives responses from federations)*  

---

## 🔍 How Collaboration Requests Are Processed  

### 📡 Step 1: Request Creation by `Fed1` (Requesting Federation)  
- **Fed1** initiates a **collaboration request** and sends it to **Fed2 (Receiving Federation)**.  
- The request includes:  
  - **Request ID**
  - **Sender Federation ID (`Fed1`)**
  - **Sender Address** (Mosquitto broker details)
  - **Policy ID** that `Fed2` must comply with
  - **Status: `"Pending"`**
  - **PoliciesTopics**: List of policy topics **relevant to the collaboration**  

      *  **`policiesTopics`**, a field generated by **`create_topics_2_new_collaborators`**, which retrieves all **policy-related topics** relevant to the collaboration. This function **subscribes to `"Federation/+/policy/*"`** and processes each retrieved policy, adding topics that **allow forwarding to Fed2**. For example, if **Fed3 (an already collaborating federation with Fed1) has a policy that allows forwarding to Fed2**, its topic will be added to the request as `"federation/urn...:**Fed3**/policy/urn:..policy3"`. The completed request is then **published on Fed2’s Mosquitto broker**.

---

### 📩 Step 2: Request Processing by `Fed2` (Receiving Federation)  
- **Fed2** receives the request via **its subscription to collaboration request topics**.  
- It **stores the request in the Knowledge Base (KB)** and evaluates the policies:  
  - Calls:  

    ```python
    get_most_suitable_policy()
    ```
this function evaluates **Fed2’s policies** and scores them based on **sharing rules and permitted contexts**. If no valid policy exists, the function returns `False`, prompting Fed2 to update the request status to **"Refused"** and publish a response indicating rejection. Fed1, upon receiving this response, marks the request **"Refused"**, terminating the process.

---

### ✅ Step 3: Approval & Policy Synchronization  
If **a valid policy is found**, `Fed2`:  
1. Updates the **request status** to **"Active"**  
2. Generates a **response entity** with:  
   - **Status:** `"OK"`  
   - **Selected Policy ID**  
   - **PoliciesTopics** *(retrieved via `create_topics_2_new_collaborators`)*  
3. Fed2 retrieves **Fed1’s Mosquitto broker address** and performs two actions:  
  1. **Publishes the selected policy** on `"Federation/Fed2/policy/policy2"` to **Fed1's broker**.   
  2. **Publishes each policy on its respective topic** retrieved the dictionary generated by `create_topics_2_new_collaborators` to **Fed1's broker**.  

4. **Fed1**:  
   - Stores the response  
   - Updates the request status to **"Active"**  
   - Publishes its own policy to **Fed2’s broker**:   
      It reciprocates by **publishing its own policy** on **Fed2’s broker (`Federation/Fed1/policy/policy1`)** and calling `create_topics_2_new_collaborators` to retrieve **other policies** for **publication on Fed2’s broker**.

📌 **At this point, collaboration is complete, enabling data exchange between federations.**  

---

## 🔄 Policy Network Synchronization  
A key aspect of this process is that **federations must share policies from their collaborators** *(if allowed)*.  

### Why is this necessary?  
✔ It **initiates the policy synchronization network**.  
✔ Ensures **all federations have updated policies**.  

**Policy monitoring services** will now continue **automatic synchronization**.

---

## 📤 Context Exchange Between Federations  

**Currently, context exchange is not automated.**  
After **successful collaboration**, federations **manually exchange their context** 
1. The **federation admin accesses** the **context exchange service** via **`app.py`**.  
2. Provides the **collaborating federation’s ID** *(without the `"urn:..."` prefix)*.  
3. The API communicates with:  

   ```python
   Context_Exchange_Service.py
   ```
  * this service retrieves **all federations, communities, and data models** which represent the context of the current federation and its collaborating federations based on **policy permissions**. The module then **shares the current federation’s context** with the newly added federation, ensuring that all **context exchanges respect its policy rules**. Since the current federation also **stores context about other federations**, it verifies whether their **policies allow sharing** and **determines what type of context (federations, communities, or data models) can be exchanged**.

---

🔄 This structured workflow ensures that federations:
  - ✅ **Synchronize policies**
  - 🤝 **Establish collaboration**
  - 🔄 **Exchange contextual data efficiently**
  - 🔒 **Maintain compliance with access control rules**
  - 🌐 **Foster a distributed and interoperable federation ecosystem**

***

## 🔄 Interaction Handling  

The **`Interaction_Handling_Service.py`** module manages **real-time data exchanges** between **communities across federations**, ensuring **policy compliance**.  

### 🔧 Key Functionalities  
✔ **Initiates, validates, monitors, and terminates interactions**  
✔ **Ensures adherence to policy rules** before proceeding  
✔ **Tracks interactions using process IDs stored in the Knowledge Base (KB)**  

### 🛠️ How It Works  
1. **Validation Phase**  
   - Checks whether the interaction **meets policy rules**.  
   - Ensures that **specified communities exist** in the federations involved.  

2. **Interaction Process**  
   - If validation succeeds, two **parallel processes** are launched:  
     - **`interaction_process()`** → **Manages data exchange & transformation**  
     - **`monitor_Interaction()`** → **Monitors compliance with policies**  

3. **Policy Compliance Monitoring**  
   - **Listens for policy changes** affecting the interaction.  
   - If policy restrictions arise, **triggers `terminate_Interaction()`** to **stop data flow immediately**.  

### 📡 Data Transformation & Protocol Bridging  
The **`interaction_process()`** function:  
✔ **Supports MQTT & HTTP protocols**  
✔ **Handles NGSI-LD ↔ Brick format conversion**  
✔ **Uses `find_mapping()` to identify data transformation functions**  
✔ **Automatically applies conversion on each data transfer**  

---

## 🚀 Interaction Engine  

The **`create_interaction()`** function **initiates an interaction** by:  
- **Retrieving and validating the required information**  
- **Passing the request to `interaction_process()` for execution**  

### 🔗 Steps in the Interaction Engine  
1. **Retrieves:**  
   - **Data path** from the interaction entity  
   - **Source & destination protocols**  
   - **Endpoints** from the Knowledge Base (KB)  

2. **Validates:**  
   - **Source community** (provides data)  
   - **Destination community** (receives data)  
   - **Protocol type & connection details**  

3. **Applies Data Transformation (if needed):**  
   - Searches for a **mapping function**  
   - **Retrieves callable functions from the KB**  
   - **Uses code stored in `Function_Repository.py`**  

---

### 🔄 Data Flow Processing  

✔ **If the source protocol is MQTT:**  
   - Subscribes to the **MQTT topic**  
   - **Retrieves data using `on_message()`**  
   - Applies **mapping function** (if required)  
   - **Publishes transformed data** on the destination topic  

✔ **If the source protocol is HTTP:**  
   - Periodically retrieves data via **HTTP GET requests**  
   - **Applies transformations if necessary**  
   - **Forwards data via HTTP POST or MQTT publish**  

📌 **User must configure retrieval frequency to prevent excessive or insufficient data retrieval.**  

This ensures **seamless interoperability** by dynamically adapting **data formats and protocols** while respecting federation policies.  

---

## 🛡️ Interaction Monitoring  

The **`monitor_Interaction()`** function ensures **active interactions remain policy-compliant** by:  
✔ **Subscribing to policy topics** for real-time updates  
✔ **Detecting policy modifications** affecting ongoing interactions  
✔ **Triggering `terminate_Interaction()` if access is revoked**  

### 🔎 Monitoring Process  
1. **Retrieves the policy ID** from the **interaction entity** in the KB.  
2. **Subscribes to the relevant MQTT topic** for policy updates.  
3. If a policy **modifies, revokes, or restricts** access:  
   - **Immediately stops the interaction**  
   - **Updates the interaction status to `"Terminated"`**  

### ⚠️ Fault Tolerance  
✔ **Verifies that the interaction process is still running**  
✔ **Logs errors & notifies the system if failures occur**  
✔ **Attempts to restart or terminate faulty interactions**  

By enforcing **policy compliance and real-time interaction stability**, **`monitor_Interaction()`** safeguards federations from **unauthorized data exchanges** while enabling **dynamic, policy-driven interoperability**.  

---

🔹 [Previous: CCDUIT Architecture](https://github.com/satrai-lab/ccduit/wiki/CCDUIT-Architecture)  
🔹 [Next: Tutorials](https://github.com/satrai-lab/ccduit/wiki/Tutorials)  
