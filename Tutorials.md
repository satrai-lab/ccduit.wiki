# Getting Started with the CCDUIT Prototype
This section provides essential tutorials to help you set up and use the CCDUIT prototype efficiently. You'll find a step-by-step guide covering the initial configuration and usage, ensuring a smooth onboarding experience.

## Installation  
This tutorial guides you through the installation of the CCDUIT prototype on your system. It covers the required dependencies and provides clear instructions to ensure a smooth setup. CCDUIT is implemented in Python.
### Prerequisites

- **Operating System:**  
  - Tested on **Windows 11** and **Ubuntu 22.04.4 LTS**.  
  - The instructions should work on any system supporting Python and Docker.

Ensure the following are installed on your system:

- **Python 3:**  
  Verify the installation by running:

  ```bash
  python3 --version
  ```

- **Docker Engine:**  
  Install Docker Desktop for Windows or Docker Engine for Linux.  
  Ensure Docker is running:

  ```bash
  docker --version
  ```
### Installation Steps
**1. Download the Source Code**  
Retrieve the CCDUIT prototype source code from the GitHub repository [here](https://github.com/satrai-lab/ccduit/tree/completed_CCDUIT/CCDUIT%20Software)

**2. Extract the Archive**  
Unzip the downloaded archive, which corresponds to the CCDUIT node for your federation.
> [!IMPORTANT]
> **if you have **multiple CCDUIT node installed** on your system for testing purposes or based on your need we encourge you to extract each node from the **original archive** to avoid conflicts caused by duplication.** 

**3. Install Dependencies**  
Run the following command to install the required packages:
 ```bash
   pip install -r requirements.txt
   ```
## Configuration
This section provides instructions on setting up and using CCDUIT through its command-line interface (CLI) and FastAPI application. Follow the steps below to ensure proper configuration and seamless operation.
###  Run the Application
**1. Open a terminal** in the directory of your **'CCduit' node** you wish to configure.

**2. Modify the `app.py` Port:**  
> [!IMPORTANT]
> **If you have multiple CCDUIT nodes installed on your system and need to configure them, follow this step. Otherwise, it is optional.**  
> **Each federation node must run on a unique port to prevent conflicts.**
   - Open the `app.py` file in a text editor.
   - Locate the line defining the port (e.g., `Api_port = 5000`).
   - Change the port number for each federation. For example:

     ```python
     Api_port = 5001  # Federation 1
     Api_port = 5002  # Federation 2
     ```

**3. Run the application for CCDUIT node of your federation:**  
```bash
   python3 app.py
   ```

**4. Access the API documentation** in your browser by visiting:  
    http://127.0.0.1:<Api_port>/docs

**5. Configure the software**   via the API’s **Configuration** section to assign unique ports and names to each Docker container.
**Example Configuration for a Federation**:
```json
{
"federation_name": "Federation1",
"orionLd_port": 1028,
"mongo_db_port": 27018,
"mosquitto_port": 1884
}
```
> [!IMPORTANT]
>  **If you have multiple CCDUIT nodes installed on your system you need to configure them differently by choosing different ports for each container.**

**6. Start the Containers**  
   1. **Navigate to the `brokers` folder** of the federation:

   ```bash
   cd brokers
   ```

   2. **Start the Docker containers**:

   ```bash
   docker-compose up
   ```
   * To run the containers in **detached mode** (background), use:

      ```bash
       docker-compose up -d
       ```
**7.  Run the Monitoring Services**
1. Access the **Run Monitoring Services** section in the API documentation for the federation node.

2. **Execute the Run Monitoring** function to start monitoring services.

3. **Verify** that all monitoring processes are active and running as expected, you will see on the terminal two messages :
- Hello, Policy Synchronizer!
- Hello, collaboration monitoring!

***
**Congratulations! 🎉**
Your CCDUIT node is now configured and ready to use within your federation. You can start managing contextual data for your federation and explore collaborations with other federations to enable seamless data exchange. 🚀

## Demos
In this section, you'll learn how to set up and configure two CCDUIT nodes, manage their context, and enable collaboration between them.

We will set up:

* **Federation 1** using the **Brick** data model and **MQTT** as its communication protocol.
* **Federation 2** using the **NGSI-LD** data model to represent its data and **HTTP** as its communication protocol.  

By following these steps, you'll establish a simple interaction between the two federations, enabling seamless data exchange.

### Installation and Configuration

**Step 1: Download the Source Code**

1. Download the provided source code archive.
2. Extract the archive into **separate directories**, each corresponding to one **'CCduit' node** for each federation described below.  
   **Important:** Extract each node from the original archive to avoid conflicts caused by duplication.
3. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

---

**Step 2: Run the Application**

1. **Open a terminal** in the directory of the **'CCduit' node** you wish to configure.

2. **Modify the `app.py` Port:**  
   Each federation node should run on a **unique port** to avoid conflicts.

   - Open the `app.py` file in a text editor.
   - Locate the line defining the port (e.g., `Api_port = 5000`).
   - Change the port number for each federation. For example:

     ```python
     Api_port = 5001  # Federation 1
     Api_port = 5002  # Federation 2
     ```

3. **Run the application for each federation:**

   ```bash
   python3 app.py
   ```

4. **Access the API documentation** in your browser by visiting:
    http://127.0.0.1:<Api_port>/docs


5. **Configure the software** via the API’s **Configuration** section to assign unique ports and names to each Docker container.

---

**Example Configuration for Each Federation**

* **Federation 1**

```json
{
"federation_name": "Federation1",
"orionLd_port": 1028,
"mongo_db_port": 27018,
"mosquitto_port": 1884
}
```

* **Federation 2**

```json
{
"federation_name": "Federation2",
"orionLd_port": 1029,
"mongo_db_port": 27019,
"mosquitto_port": 1885
}
```
---

**Step 3: Start the Containers**

1. **Navigate to the `brokers` folder** of each federation:  

   ```bash
   cd brokers
   ```

2. **Start the Docker containers**:  

   ```bash
   docker-compose up
   ```

3. To run the containers in **detached mode** (background), use:  

   ```bash
   docker-compose up -d
   ```

---

**Step 4: Run the Monitoring Services**

1. Access the **Run Monitoring Services** section in the API documentation for each federation node.

2. **Execute the Run Monitoring** function to start monitoring services.

3. **Verify** that all monitoring processes are active and running as expected, you will see on the terminal two messages :  
    Hello, Policy Synchronizer!
    Hello, collaboration monitoring!

---

**Step 5: Context Registration for Each Federation**

Each federation node requires context registration to manage federations, communities, data models, and functions.
> [!NOTE]
> Make sure to follow the exact order [Federation, Data Model, Community, Function etc.] because there are bidirectional relationships created automatically by the system that assume that this order has been followed.

* **Federation 1**

**Register Federation:**

```json
{
  "federation_Id": "Federation1",
  "name": "Federation1",
  "topology": "star",
  "structure": "hierarchy",
  "areaCovered": "5000m2",
  "number_Of_Nodes": 1,
  "includes_Communities": [],
  "uses_Interactions": []
}
```
**Register Data Model:**

```json
{
  "dataModel_Id": "datamodel1",
  "name": "Brick Ontology",
  "description": "A metadata schema designed for buildings.",
  "format": "TTL",
  "specific_Ontology": "Brick",
  "ontology_Version": "1.3",
  "ontology_URL": "https://brickschema.org/ontology/1.3/Brick.ttl"
}
```

**Register Community:**

```json
{
  "community_Id": "Community1",
  "name": "Community1",
  "connection_Details": {
    "endpoint": "localhost:1888",
    "protocol": "MQTT"
  },
  "origin": "France",
  "role_In_Federation": "Occupancy Data Provider",
  "has_Data_Models": ["datamodel1"],
  "part_Of_Federation": "Federation1",
  "geographical_Location": ""
}
```

**Register Function:**

```json
{
  "function_Id": "convert_ngsi_ld_to_brick1",
  "call_Function": "convert_ngsi_ld_to_brick",
  "description": "Converts NGSI-LD data model to Brick.",
  "From_model": "NGSI-LD",
  "To_model": "Brick",
  "Version": "1.0",
  "usage_Guide": "Accepts JSON input, outputs TTL format.",
  "packages": ["rdflib", "datetime", "json"]
}
```



* **Federation 2**

**Register Federation:**

```json
{
  "federation_Id": "Federation2",
  "name": "Federation2",
  "topology": "ring",
  "structure": "hierarchical",
  "areaCovered": "6000m2",
  "number_Of_Nodes": 1,
  "includes_Communities": [],
  "uses_Interactions": []
}
```

**Register Data Model:**

```json
{
  "dataModel_Id": "datamodel2",
  "name": "NGSI-LD",
  "description": "A metadata schema for weather observations, facilitating semantic interoperability.",
  "format": "JSON",
  "specific_Ontology": "https://schema.org/Weather",
  "ontology_Version": "1.0",
  "ontology_URL": "https://schema.org/docs/weather.html"
}
```

**Register Community:**

```json
{
  "community_Id": "Community2",
  "name": "Community2",
  "connection_Details": {
    "endpoint": "http://localhost:1032/ngsi-ld/v1/entities",
    "protocol": "HTTP"
  },
  "origin": "France",
  "role_In_Federation": "Weather Data Provider",
  "has_Data_Models": ["datamodel2"],
  "part_Of_Federation": "Federation2",
  "geographical_Location": ""
}
```

**Register Function:**

```json
{
  "function_Id": "convert_brick_to_ngsi_ld2",
  "call_Function": "convert_brick_to_ngsi_ld",
  "description": "This function converts Brick data into NGSI-LD format.",
  "From_model": "Brick",
  "To_model": "NGSI-LD",
  "Version": "1.0",
  "usage_Guide": "Accepts TTL input, outputs JSON format.",
  "packages": ["rdflib", "datetime", "json"]
}
```

---

**Step 6: Policy Registration for Each Federation**

Each federation requires policies to control the sharing and forwarding of data. The following policies allow federations to share data publicly or with specific federations. These policies should be registered using the **Create Publish Policy** endpoint in the **Policy Management** section of each federation's API.

**Federation 1**

**Register Policy:**
```json
{
  "policy_ID": "Policy1",
  "name": "Policy1",
  "description": "This policy allows sharing and forwarding data publicly.",
  "permittedContextTypes": ["community", "federation", "policies", "functions", "datamodels"],
  "sharingRules": [
    {"federation": "Federation2", "canReceive": true, "canForward": true},
    {"federation": "public", "canReceive": true, "canForward": true}
  ],
  "modifiedBy": "",
  "Geographic_Restrictions": []
}
```

**Federation 2**

**Register Policy:**
```json
{
  "policy_ID": "Policy2",
  "name": "Policy2",
  "description": "This policy allows sharing and forwarding data publicly.",
  "permittedContextTypes": ["community", "federation", "policies", "functions", "datamodels"],
  "sharingRules": [
    {"federation": "public", "canReceive": true, "canForward": true}
  ],
  "modifiedBy": "",
  "Geographic_Restrictions": []
}
```
---

### **Collaboration Initiation Between Federations**

Collaboration initiation allows federations to exchange data and context. The following instructions outline how to initiate collaboration requests between federations using the **Initiate Collaboration** endpoint in the API documentation.

**Federation 1 → Federation 2**

**Request Body:**

```json
{
  "destination_broker": "localhost",
  "destination_port": 1885,
  "receiver_Fed_ID": "Federation2",
  "details": "Federation1 sends Collaboration Request to Federation2",
  "policy_ID": "Policy1"
}
```
---

**Manual Context Exchange (Fallback)**

Due to a recent critical bug, a **manual context exchange** is required for interactions to work correctly. Follow these steps to perform the manual context exchange:

1. In **Federation 1's `app.py`**, use the **Context Exchange After Collaboration** endpoint.

2. Specify **"Federation2"** as the target for context exchange and run the endpoint.

This will initiate a context exchange between **Federation 1** and **Federation 2** using the target federation's ID. The exchange respects the data exchange policy, so if the policy does not allow it, the exchange will fail.

To make sure that these two federations exchange the context:

1. In Federation 1's app.py, use the Context Exchange After Collaboration endpoint with "Federation2" as the target.

2. In Federation 2's app.py, run the endpoint with "Federation1" as the target.

---

### Testing Data Interaction Between Communities

This section describes how **Community1** in **Federation 1** can interact with **Community2** in **Federation 2** to get occupancy data and convert it from the **NGSI-LD** data model to the **Brick** data model.  

To enable data interaction between the federations, you first need to configure the community endpoints.

**Download the Community Endpoints**
Download the required community endpoint folders from the repository:
➡ [Community Endpoints](https://github.com/satrai-lab/ccduit/tree/completed_CCDUIT/Communities)

Ensure you have the following folders on your local machine:
`community1_endpoint`
`community2_endpoint`

These endpoints will facilitate communication between the federations, allowing them to exchange data efficiently.

---

**Step 1: Set Up Community2 Endpoint**

1. **Open a terminal** and navigate to the `community2_endpoint` folder:

    ```bash
    cd community2_endpoint
    ```

2. **Start the Docker container:**

   ```bash
   docker-compose up -d
   ```

3. **Run the script** to upload synthetic occupancy observations:

   ```bash
   python3 community2_Occupancy.py
   ```

   This uploads synthetic occupancy data in **JSON format** to the broker.

---

**Step 2: Set Up Community1 Endpoint**

1. **Open another terminal** and navigate to the `community1_endpoint` folder:

   ```bash
   cd community1_endpoint
   ```

2. **Start the Docker container:**

   ```bash
   docker-compose up -d
   ```

3. **Verify the data** in **TTL format** by running:

   ```bash
   python3 verify.py
   ```
---

**Step 3: Create Data Interaction**

1. Ensure that **Federation 1's `app.py`** is running.

2. Go to the **Data Interaction Management** section in the API and use the **Create Interaction** endpoint with the following request body:

   ```json
   {
     "initiated_By": "Federation1",
     "from_community": "Community2",
     "towards": "Community1",
     "Interaction_Type": "community",
     "Interaction_Status": "active",
     "source_data_model": "NGSI-LD",
     "target_data_model": "Brick",
     "sourcepath": "/?type=OccupancyReading",
     "destpath": "community2/occupancy"
   }
   ```

   This interaction converts the occupancy data from **NGSI-LD (JSON)** to **Brick (TTL)** and stores it in **Community1's endpoint**.
   You should be able to see the interaction happening in the terminal windows of each community that you have opened.

---

***

🔹 [Previous CCDUIT Implementation Details ](https://github.com/satrai-lab/ccduit/wiki/Prototype-Implementation-Details)  
🔹 [Next Publications](https://github.com/satrai-lab/ccduit/wiki/Publications)
