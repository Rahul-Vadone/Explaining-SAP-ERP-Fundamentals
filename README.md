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
