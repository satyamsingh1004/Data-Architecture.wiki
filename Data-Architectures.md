### Lambda Architecture
 * Dual Data Model
 * Single unified view
 * Decoupled/Dual processing layers
![image](https://github.com/user-attachments/assets/fdd8466f-8bdb-413d-9953-fbaab9507583)

* The Lambda architecture is designed for both batch and real-time processing, but it may not be as efficient at handling high volumes of real-time data as the Kappa architecture, which is specifically designed for real-time processing.

* The Lambda architecture is designed for stateless processing and may not be well suited for applications that require maintaining state across multiple events.

*  If you need stateful processing or to handle high volumes of real-time data, you may want to consider the Kappa architecture.

### Kappa Architecture
* As opposed to the Lambda architecture, which is designed to handle both real-time and batch data, Kappa is designed to handle just real-time data
* In the Kappa architecture, all processing is stateless. This means that each event is processed independently, without relying on the state of previous events. 
* The layers in the Kappa architecture are exactly the same as in the Lamba architecture, except that the Kappa architecture does not have a batch layer.

![image](https://github.com/user-attachments/assets/4143af7c-31ba-4b6f-bbae-7fadb32c92ba)

    

<img width="484" alt="image" src="https://github.com/user-attachments/assets/585c6c0a-510e-42fc-b412-4684403f49e0" />

* Predictive analysis is a type of data analysis that involves using statistical algorithms and machine learning to analyze historical data and make pre‐
dictions about future events and trends. This allows businesses to be proactive, not just reactive.


### Data Architectures

![image](https://github.com/user-attachments/assets/f943e7e2-c7c6-4568-8f55-7ba6c77106f9)


* Relational Datawarehouse
* Modern Datawarehouse -  combines an RDW with a data lake
* Data fabric - The data fabric architecture contains all of the components of the MDW but adds several features: data access policies, a metadata catalog, master data management (MDM), data virtualization, real-time processing, APIs, services, and products.
  Data fabric is a data management approach that focuses on providing a unified and integrated view of data across multiple sources, systems, and locations. It acts as a virtual layer that enables seamless access, integration, and analysis of data, regardless of its physical location or format. Data fabric leverages technologies such as data virtualization, data integration, and data governance to create a cohesive and agile data environment.
data fabric architecture, an advanced evolution of the MDW designed to enhance data accessibility, security, discoverability, and availability.
   
![image](https://github.com/user-attachments/assets/7c32d932-ff7e-403f-9e0a-359b70ab49d2)



### Data lake
* glorified file system
* In contrast to a relational data warehouse, a data lake is schema-on-read, meaning that no up-front work is needed to put data in the data lake

### Data Lakehouse
* This uses a transactional storage software layer that runs on top of an existing data lake and makes it work more like a relational database
* The competing open source options for this layer include Delta Lake, Apache Iceberg, and Apache Hudi.
* Delta Lake supports the Lambda architecture  
* Unlike processing ACID transactions in a relational database, such as SQL Server, Delta Lake ACID support is constrained to a single Delta Table. 
  Executing DML over more than one Delta Table in a Delta Lake will not guarantee ACID integrity. With a relational database, ACID integrity works with 
  DML transactions that span multiple tables.

### Data Mesh
* In a data mesh, data is kept within several domains within a company, such as manufacturing, sales, and suppliers. Each domain has its own
mini IT team that owns its data, cleans it, creates the analytical data, and makes it available. Each domain also has its own compute and storage infrastructure. This results in a decentralized architecture where data, people, and infrastructure are scaled out—the more domains you have, the more people and infrastructure you get. The system can handle more data, and IT is no longer a bottleneck.

![image](https://github.com/user-attachments/assets/fc1baeb0-f602-48d0-b07c-4e242b59569c)

* What a Data Warehouse Is Not
  * A data warehouse is not a just copy of a source database from an operational system

* RDW could be a data mart (which contains a subset of the RDW data for a specific group of people

### Data Lake
* The first best practice is to logically divide the data lake into multiple layers (also called zones) corresponding to increasing levels of data quality

### Data Marts
* A data mart is a subset of the data warehouse

### Data Hubs
* A centralized data storage and management system used for data exchange. It acts as an intermediary for data exchange, collaboration,
and governance. Its main goal is data integration and distribution.

### Master Data Management
* If you are creating a star schema (see Chapter 8), the mastered records would be your dimension tables, which would then be joined to your fact tables (which are not mastered).


* Like data virtualization, data federation creates a united view of data from multiple data sources. Data virtualization, however, is a broader concept that encompasses data federation as well as data transformation, caching, security, and governance. The better data virtualization tools provide features that help with performance, such as query optimization, query pushdown, and caching. You may see tools with these
features called data virtualization and tools without them called data federation.

![image](https://github.com/user-attachments/assets/2caa23d8-bddf-4e44-94d6-41ae3ad49ea9)


A data vault model is built around three kinds of entities:
Hubs:
Hubs are the central business entities in the model, representing key business concepts such as customers or products. Hubs are typically modeled as a single table with a unique identifier (such as a primary key) and a set of attributes.

Links:
Links model the relationships between hubs, typically as a separate table. A link table contains a set of foreign keys that reference the primary keys of the related hubs

Satellites:
Satellites store descriptive attributes about a hub or link, such as changes to the data over time. They are typically modeled as separate tables and linked to a hub or link table through a foreign key.

They are often used in conjunction with other data-modeling techniques, such as dimensional modeling, to provide a comprehensive and flexible data architecture that can be integrated easily with other systems and applications.

the main disadvantages of the data vault methodology:
Complexity
Data duplication
Performance

Inmon’s Top-Down Methodology:
![image](https://github.com/user-attachments/assets/4aeff025-8947-4cf5-bf14-72f62651977d)

Kimball’s Bottom-Up Methodology :

![image](https://github.com/user-attachments/assets/771832b0-8264-413d-a8c0-53a697de36b3)

It really boils down to two differences. First, the Inmon methodology creates a normalized DW before creating data marts, while the Kimball methodology skips the normalized DW. Second, the Inmon methodology uses a physical EDW, while the Kimball methodology uses a conformed EDW but no physical EDW

when data lakes started to become popular, both methodologies incorporated them. Kimball incorporates data lakes alongside data marts in the DW bus, and both Inmon and Kimball allow data lakes to replace relational staging tables.

![image](https://github.com/user-attachments/assets/a77ce25d-32f1-4d89-8843-6544dd240917)

You can do reporting from a cube or a data mart, but I recommend reporting from the cube where possible. 
The cube’s advantages include: 
It acts as a semantic layer. • It can handle many concurrent users. • Its data is aggregated for better performance. • You don’t have to deal with joins or relationships. • It can contain hierarchies and KPIs. • It has row-level security, which enhances data privacy by restricting user access to specific rows in a database. • It offers advanced time calculations, which help you understand patterns and trends in data over time, like year-over-year sales growth.

*Kimball’s bottom-up approach suggests building individual data marts first and then combining them into a full data warehouse, whereas Inmon’s top-down approach advocates creating a comprehensive data warehouse first, then deriving data marts from it.
















