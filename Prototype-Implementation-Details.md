# Code Documentation
## **Administration API and Gateway API**

The codebase includes a service (`Context_Management_Service.py`) that primarily manages context about the federated data space within CCDUIT. Essentially, it leverages an NGSI-LD based RESTful API to manage context within the knowledge base, which is implemented as an Orion-LD Docker container.

These services hosts the NGSI-LD API responsible for registering, updating, retrieving, and deleting context data for federated data spaces. This includes managing entities such as federations, communities, data models. Additionally, the service implements the bidirectional relationships between these context entities—as illustrated in the diagram below.
![property graph diagram](https://github.com/satrai-lab/ccduit/blob/main/images/diagram1.png)

The code also includes another service called `Policy_Management_Service.py`, which is connected to two brokers: the Mosquitto broker, acting as the synergy engine, and Orion-LD broker. We will discuss its details later. This service allows the federation admin to create, delete, and retrieve policies.

When an admin creates a policy entity, it is published on the topic:
`Federation/urn:ngsi-ld:Federation:{providerFederation_ID}/Policy/urn:ngsi-ld:ContextPolicy:{policy_ID}`
Additionally, the policy is stored in the knowledge base (KB) using the built-in NGSI-LD API. Each policy entity maintains a relationship with its corresponding federation. The figure below illustrates how a policy is represented in NGSI-LD.

To update a policy, the admin recreates the policy entity. The existing policy is replaced with the updated version, ensuring that the latest information is reflected. This updated policy is then republished on the designated topic and stored in the knowledge base (KB) using the NGSI-LD API.