SonarQube (formerly Sonar[1]) is an open source platform for continuous inspection of code quality.

##Installing Sonar on Ubuntu 👍 

1.	Create a fresh Ubuntu OS

2.	Follow below link for installing Java
 
	https://www.digitalocean.com/community/tutorials/how-to-install-java-on-ubuntu-with-apt-get

3.	Install MySQL using below link

	https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-14-04

4.	Install Sonar:

	http://dev.mamikon.net/installing-sonarqube-on-ubuntu/

5.	Default username and password for Sonar: admin/admin

***

##For configuring MYSQL:

While creating maven build using mvn sonar:sonar, we need to enable mysql as public access.

Helpful link:

Question: Failed to connect database cannot create pool connection factory

Answer: http://stackoverflow.com/questions/6865538/solving-a-communications-link-failure-with-jdbc-and-mysql

Building using Sonar:

MVN –e –X –Dsonar.host.url = http://localhost:9000/sonar sonar: sonar
(Replace localhost with appropriate sonar server location)


***

## Sonar configuration for Ant based projects

Windows:

1. Download sonar from [https://www.sonarqube.org/downloads/](https://www.sonarqube.org/downloads/)
2. Unzip downloaded sonar package into any of the folder
3. Sonar comes with embedded SQL which can be used for testing sample applications

