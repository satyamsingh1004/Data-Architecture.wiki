### Relational Data Warehouse

### Data Lake

### Modern Data Warehouse

* Modern Data Warehouse = Data lake + Data warehouse

![image](https://github.com/user-attachments/assets/4971737e-638e-4dca-9495-9684aa2a4c0c)

* It’s a “best of both worlds” approach: the data lake is for staging and preparing data, and data scientists use it to build machine learning models; 
  the data warehouse is for serving, security, and compliance, and business users do their querying and reporting with it.

### Data Fabric
* A Data Fabric is a way to seamlessly connect and manage all of a company's data, making it easily accessible and usable, no matter where it's stored.

### Data Lakehouse
*  Lakehouse has a transactional storage software layer that runs on top of an existing data lake and makes it work more like a relational database.
*  Open source options are Delta Lake, Apache Iceberg, and Apache Hudi

### Data Mesh
* The centralized data architecture approaches brings three main challenges: data ownership, data quality, and organizational/technical scaling
* In a data mesh, data is kept within several domains within a company, such as manufacturing, sales, and suppliers. Each domain has its own mini IT 
  team that owns its data, cleans it, creates the analytical data, and makes it available. Each domain also has its own compute and storage 
  infrastructure. This results in a decentralized architecture where data, people, and infrastructure are scaled out. Central IT is no longer a 
  bottleneck. This is very much an enterprise approach. Each domain gets to determine what technologies it will use to build out its part of the data 
  mesh, which could include building a modern data warehouse, data fabric, or data lakehouse. 




