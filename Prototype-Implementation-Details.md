# Code Documentation
## **Administration API**

The codebase includes two services(`Context_Management_Service.py`, `Function_Management_Service.py`)  that primarily manage context, conversion functions, policies, and interactions within CCDUIT among federations. Essentially, it leverages an NGSI-LD based RESTful API to manage context within the knowledge base, which is implemented as an Orion-LD Docker container.

These services hosts the NGSI-LD API responsible for registering, updating, retrieving, and deleting context data for federated data spaces. This includes managing entities such as federations, communities, data models, and data model converter functions. Additionally, the service implements the bidirectional relationships between these context entities—as illustrated in the diagram below, which shows how federations, communities, and data models are represented as NGSI-LD entities.
