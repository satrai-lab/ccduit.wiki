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

## Installation and Configuration

### Step 1: Download the Source Code

1. Download the provided source code archive.
2. Extract the archive into **separate directories**, each corresponding to one **'CCduit' node** for each federation described below.  
   **Important:** Extract each node from the original archive to avoid conflicts caused by duplication.
3. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

---

### Step 2: Run the Application

1. **Open a terminal** in the directory of the **'CCduit' node** you wish to configure.

2. **Modify the `app.py` Port:**  
   Each federation node should run on a **unique port** to avoid conflicts.

   - Open the `app.py` file in a text editor.
   - Locate the line defining the port (e.g., `Api_port = 5000`).
   - Change the port number for each federation. For example:

     ```python
     Api_port = 5001  # Federation 1
     Api_port = 5002  # Federation 2
     Api_port = 5003  # Federation 3
     Api_port = 5004  # Federation 4
     ```

3. **Run the application for each federation:**

   ```bash
   python3 app.py
   ```

4. **Access the API documentation** in your browser by visiting:
    http://127.0.0.1:<Api_port>/docs


5. **Configure the software** via the API’s **Configuration** section to assign unique ports and names to each Docker container.

---

### Example Configuration for Each Federation

#### Federation 1

```json
{
"federation_name": "Federation1",
"orionLd_port": 1028,
"mongo_db_port": 27018,
"mosquitto_port": 1884
}
```

#### Federation 2

```json
{
"federation_name": "Federation2",
"orionLd_port": 1029,
"mongo_db_port": 27019,
"mosquitto_port": 1885
}