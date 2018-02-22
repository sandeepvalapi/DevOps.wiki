1	Tech Review Questionnaire

1.1	Application name
	
1.2	All of the requirements stated in the Requirements Definition have been traced to components of the architecture (or their feature/functions) that satisfy the requirement.	

1.3	There is a clear split between presentation, business logic, data management, and application management services.
	
1.4	All the assumptions on which performance commitments are based have been documented.
	
1.5	Modelling or a benchmark of the design has been used to demonstrate that performance requirements (data traffic, throughput, and response times) will be met and had been documented.	

1.6	Potential performance bottlenecks/problems have been highlighted. Cost-effective paths for performance improvements have been provided for these problem areas.	

1.7	All the selected platforms are scalable to accommodate the anticipated growth for nyears after the system goes live (or the expected life of the system). This includes such things as processor, memory, disk, and communications.	

1.8	All the products selected for the architecture are from approved technology partners.	

1.9	The risks associated with the chosen vendors have been reviewed with, and are understood by, the Client.	

1.10	Has a source code analysis/scanner been performed against the application previously?  If so, please provide any details available about the scan.	

1.11	Language(s)/frameworks used in development	

1.12	What build tools are used?  E.g.  Ant or Maven for Java; Version of Microsoft Visual Studio for .NET	

1.13	Number of Lines of Code	

1.14	Number of Files	

1.15	If this is an object oriented language, how many classes are defined in the application?	

1.16	What is the average McCabe Cyclometric complexity value for the application?1	

1.17	What is the maximum McCabe Cyclometric complexity value for the application?1	

1.18	Are security requirements defined and available for the application?	

1.19	Is software architecture and/or design documentation available?	

1.20	Is a version control system used to manage the application source code?  If yes, what VCS software tool is being used?	

1.21	Is the performance testing done for all the exposed API’s. What are the tools used for performance testing. Are the results meeting SLA’s	

1.22	Is the application security testing performed. What are tools used for performing application security testing. Are all the reported security vulnerabilities closed?	

1.23	What is the most important / sensitive information stored in the application? e.g. SSN, PII, PHI, Credit Card Numbers, etc. And is it encrypted during message flows?	

1.24	Is the application always available? What type of failover mechanism used in the production\stage environments? 	

1.25	Is Operational Intelligence tools like Splunk setup in production environment? What are all the aspects monitored by the Operational Intelligence tool.	

1.26	Does the design addresses potential SQL injection issues.	

1.27	Does the design addresses potential cross-site scripting issues.	

1.28	Does the design does not rely on client-side validation.	

1.29	Does the design applies defense in depth to the input validation strategy by providing input validation across tiers?	

1.30	Does the design applies standard approach for caching? 
Are below aspects considered for caching.
•	 Volatile data is not cached.
•	Data is cached in ready to use format.
•	Unencrypted sensitive data is not cached.
•	distributed caching is used
•	Your application does not depend on data still being in cache.	

1.31	All are Business-critical operations are wrapped in transactions.	

1.32	Locks are not held for long periods during long-running atomic transactions.	

1.33	Does the design outlines a standardized approach to structured exception handling across the application.	

1.34	Does the design identifies the level of auditing and logging necessary for the application and identifies the key parameters to be logged and audited.	

1.35	Does the design considers how to flow caller identity across multiple tiers (at the operating system or application level) for auditing?	

1.36	Does the design identifies the storage, security, and analysis of the application log files?	

1.37	Application errors are logged to the error log. Log level in production should be set to ERROR.	

1.38	Private data (for example, passwords) is not logged.	

1.39	The input validation strategy that the application adopted is modular and consistent. All input parameters are validated (including form fields, query strings, cookies, and HTTP headers). Is Data validated 
for type, length, format, and range?	

1.40	Sensitive data is not passed in query strings or form fields.	

1.41	Passwords are stored as a salted hash, not plain text. Database connections, passwords, keys, or other secrets are not stored in plain text. Is security model like VAULT is used for maintaining passwords?	

