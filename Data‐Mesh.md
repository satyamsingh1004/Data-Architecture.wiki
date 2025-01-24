* **Data Mesh a decentralized data architecture model that helps scale analytics adoption beyond a single platform or team**
* Ecosystem of data products instead of centralized data platform
* Data as asset --> Data as product
* The technology used to build a data mesh could follow the modern data warehouse, data fabric, or data lakehouse architecture or domains could even 
  follow different architectures.

### Principals of data mesh
  * Domain driven data ownership:
     It requires independent teams within designated domains to own their analytical data. 
  * Data as product:  data is treated and served as a product to help the data consumer to discover, trust, and utilize it for whatever purpose they 
    like.
  * Self-serve data infrastructure: it relies on automated infrastructure provisioning
  * Federated computational governance:  it uses governance to ensure that all the independent data products are secure and follow global rules.
  * Data contracts  

![image](https://github.com/user-attachments/assets/c3ce2df6-59ed-4c7b-8f5c-075232fa6e3d)

***

* modern data warehouse, data fabric, and data lakehouse are all centralized architectures where all analytical data is created and owned by the IT team.  
* A big difference between data mesh and those other data architectures is that data mesh is decentralized.  
* Data products are consumed through data contracts, which are agreements between data domains or data products that define the format and structure of 
  the data exchange between a producer and a consumer.
* The data contract is a very rich document that typically contains metadata, data schemas, data transformation info, and data access rules. It also 
  contains information on how other domains, products, or consumers will access the data product, typically through APIs, a database, a standard
  file format, an event stream, or a graph.
 


