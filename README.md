# Explaining-SAP-ERP-Fundamentals
After completing this lesson, you will be able to describe the fundamentals of SAP ERP.


### Objective

* Learn how to describe the foundational concepts and structures of SAP ERP as they relate to SAP Concur integrations.

---

### The Fundamentals of SAP ERP

**Client**

* A "Client" is a specific SAP system environment a user logs into (e.g., Production, Test, Development).
* Each Client is represented by a unique 3-digit number.
* Large organizations can have multiple operating/business units, and each unit can have multiple Clients with their own integrated SAP Concur entity.

**Master Data**

* This is the foundational, generally static data on which the database is built (e.g., employee data, cost objects).
* Accurate master data is essential for processing transactions and integrating SAP with SAP Concur.
* **Integration with Concur Solutions (ICS):** Allows for a bulk load of master data during implementation. Customers define exactly how much data is sent.
* Updates from SAP to SAP Concur can be scheduled, with a daily update being the recommended best practice.

**Transactional Data**

* Customers have full control over the volume and frequency of transactional data sent from SAP Concur to SAP using ICS.
* The frequency of data movement can range from on-demand to multiple times a day.
* SAP Concur configurations dictate the *amount* of data integrated, while ICS configurations control the *frequency*.

---

### SAP ERP Modules

Customers can pick and choose which SAP modules to use, each designed to manage specific datasets.

**Financial Accounting (FI)**

* A widely used module for tracking and recording financial data across the entire organization.
* Sub-divided into General Ledger (GL), Accounts Payable (AP), Accounts Receivable (AR), Asset Accounting, and Bank Management.

**Controlling (CO)**

* Used to plan, track, and monitor company costs, allowing businesses to compare actual versus planned results.
* Crucial for Concur integrations because this module originates master data like cost objects.

**Project Systems (PS)**

* Handles project planning, monitoring, and costing.
* Important for integration since many customers use SAP Concur to track project-related expenses.

**Human Capital Management (HCM)**

* Manages human resource processes and tracks the complete employee lifecycle.
* Maintains basic employee info, benefits, time, and training.
* Acts as the foundation for building user profiles within SAP Concur.
---
---

### The Fundamentals of Integration with SAP Concur Solutions

* **Built-in Integration:** Integration with SAP Concur Solutions (ICS) is not just a connector; it is built into and configured directly within the SAP system.
* **Supported Platforms:** ICS supports SAP ERP, SAP S/4HANA (cloud and on-premise), and SAP Business ByDesign.
* **Automation & Synchronization:** It enables automated end-to-end data synchronization between SAP and SAP Concur, automating the entire spending process.
* **Key Benefits:** Enables accurate posting of expense data, establishes continual communication, accelerates employee reimbursements, and frees up employee time.

### Delivering Value to Customers

* Ensures accurate financial postings.
* Provides a safe solution for transitioning to the cloud.
* Offers greater insights through connected systems.

### Process for Customers Not Using ICS

* **Isolated Systems:** Without ICS, systems exist in complete isolation and rely on middleware or complicated FTP processes.
* **Manual Master Data Management:** Exporting and importing master data requires extracting, formatting, encrypting, and transferring data via an FTP server, which demands significant and expensive developer resources.
* **Complex Financial Data Transfers:** Processing requires SAP Concur to generate a Standard Accounting Extract (SAE), which customers must download, decrypt, convert, and manually import into SAP.
* **Manual Corrections:** Errors must be corrected manually on the SAP side, causing data to fall out of sync with Concur and potentially leading to audit issues.
* **Major Drawbacks:**
* Reduced security and fraud prevention.
* Low flexibility due to fixed file formats.
* The process can run, at most, once per day.
* Lacks fault handling, meaning process failures can cause significant data issues.



### Process for Customers Using ICS

* **Direct Communication:** Core code is added to both SAP and SAP Concur to facilitate direct communication.
* **Automated Master Data Management:** ICS sends master data directly to Concur and provides feedback to the SAP system regarding any data issues (e.g., null values, invalid characters).
* **Automated Financial Posting:** ICS periodically pulls fully approved expense reports directly into the SAP system and sends failure feedback if an issue occurs.
* **Easy Corrections:** Expense processors can make corrections (like GL Codes or cost objects) directly in Concur Expense before they automatically move to SAP.
* **Major Advantages:**
* Reduces integration errors, maintenance time, and development costs.
* Increases security (data never leaves the two systems) and consistency (invalid expenses must be corrected before posting).
* The entire process is configured, scheduled, and monitored directly in the customer’s SAP system, allowing for custom integration schedules.



### Summary

* ICS provides direct, automated integration between SAP and SAP Concur.
* Customers benefit from accurate financial postings, enhanced data security, and faster reimbursements.
* It significantly reduces the manual effort, errors, and maintenance associated with traditional flat-file/FTP setups.
* Full control and monitoring of the integration process remain within the customer's SAP system.



