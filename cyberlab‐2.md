### Installation and Configuration of System Incident and Event Management Tool(Splunk)

### Usage of SIEM Tool
Real-time Monitoring and Alerting

Log and Data Analysis

Custom Dashboards and Reporting

Real-Time Visualizations

### Components of SIEM Tool

Forwarders: Collect Data from various sources and send it to Splunk Indexer

Indexers: Store and Index the data for fast search and monitoring purpose

Search Head: Interface for users to search, visualize, and analyze data.

Splunk Apps/ Add-on: Plugin can be added for specific task.

Deployment Server: Manage configurations and updates across multiple Splunk Instances.

### Working of Components:

Forwarders - collect data from sources.

Indexers - store and index the data.

Search Heads - provide the interface for users to interact with and analyze the indexed data.

### Features:

Search Processing Language (SPL) which allows complex querying and analysis.

Customized dashboards enables creation of customizable visualizations and dashboards.

Machine Learning Toolkit allows predictive analytics and anomaly detection.

Data Ingestion supports various data sources and formats (logs, metrics, etc.).

### Advantages:

Real-time Monitoring.

Scalability.

Can add multiple Plug-ins so we can create our own customized dashboards.

Powerful search Capabilities.

### Disadvantages:

Licensing costs can be significant for large-scale deployments.

Setting up and maintaining Splunk in a distributed environment can be complex.

Requires significant hardware resources, especially for large deployments.

There should be enough knowledge to work with search queries and other apps so effectively one can resolve the security breaches.

### Configuration and Installation

Splunk Enterprise Edition (Windows)
We need to sign-in and download the Splunk Enterprise version in our windows(server machine)


![image](https://github.com/kishore0804/Cyber-lab-Assignment_1/assets/109405629/9efc8ab3-9e4b-4663-9364-3a5357fdd583)



### Splunk Universal Forwarder (Kali Linux)

We need to log-in and download the Splunk Universal Forwarder in our Linux(Host machine)

1.Extract the file.

2.Start the Splunk.

3.Add the Forward Server.

4.Set the deploy poll.

5.Give access to the /var/log files to Splunk.

6.Restart the Splunk.

7.Check The Status.

In Windows Machine if we open Splunk dashboard and navigate to Search & Reporting, we can see the logs.

If we need to view the entire logs of a system, then enter index="main" in the search section.

Lets do an sample demo to verify whether the logs are updating. We install tree in linux so that it will be updated in log files.


Its perfectly updating.


![image](https://github.com/kishore0804/Cyber-lab-Assignment_1/assets/109405629/35b4739d-345a-4527-953e-4d57569447eb)

![image](https://github.com/kishore0804/Cyber-lab-Assignment_1/assets/109405629/0152a119-faed-4f8b-b4de-4f0488cf3597)


