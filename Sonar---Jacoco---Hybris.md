## Setting up sonar with jacoco for Hybris projects

Below are the steps for integration sonar with hybris system

Sonar Server Setup:

1.	Download Sonarqube 6.4 from https://www.sonarqube.org/
2.	Unzip downloaded Sonarqube
3.	Go to /sonarqube-6.4/bin/macosx-universal-64 or windows-x86-32/64 based on your Operating System.
4.	Run ./sonar.sh start or (StartSonar.bat for windows)
5.	Modify the sonar port to run on 19000 port (default port is 9000)
a.	Update the sonar property in sonar.properties(({localdirectorypath}\sonarqube-6.4\sonarqube-6.4\conf)
sonar.web.port=19000
b.	Add below property in sonar.properties 
sonar.search.port=9006
6.	Access http://localhost:19000
7.	Default username and password is admin/admin
8.	Click on Quality Profiles and navigate to Create->Restore Profile button as shown below:
IMAGE Missing



9.	Navigate to {HYBRIS_ROOT}/build-tools/sonarqube/ and import the relevant profile (e.g. java-hybris-profile.xml)

 

10.	Make sure it is set as the default Java profile.

 



Steps to update in Hybris:

Add below entries in local.properties file

sonar.language=java
sonar.projectName=Georgia Pacific
sonar.projectKey=GP
sonar.projectVersion=1.0-SNAPSHOT
sonar.sourceEncoding=UTF-8
sonar.excludedExtensions=yemptypackage,acceleratorserviceshmc,bmecat,bmecathmc,classificationsystems,cmsfacades,commerceservices,commerceserviceshmc,commercewebservicescommons,oci,acceleratorcmshmc,acceleratorcms,acceleratorfacades,acceleratorservices,acceleratorstorefrontcommons,addonsupport,captchaaddon,commercefacades
sonar.exclusions=file:**/gensrc/**,**/com/hybris/**,**/com/bazaarvoice/**,**/de/hybris/**,**/YEmptyConstants.java**,**/YEmptySystemSetup.java**
sonar.host.url=http://localhost:19000


Jacoco Setup For Sonar Code Coverage:

1)	Place the attached JAR file(download it from share file link: https://deloitteus.sharefile.com/d-s8b9e6c028d24787a) inside \hybris\bin\ext-accelerator\acceleratorservices\lib

2)	Modify the line as below in \hybris\bin\ext-accelerator\acceleratorservices\resources\acceleratorservices\ant\acc-ant-sonar.xml
<classpath path="${ext.acceleratorservices.path}/lib/jacocoant.jar"/>

3)	Add below properties in local.properties

sonar.dynamicAnalysis=reuseReports
sonar.surefire.reportsPath=${platformhome}/../../log/junit
sonar.java.coveragePlugin=jacoco
sonar.jacoco.reportPath=${platformhome}/../../log/junit/jacoco.exec

4)	Run below ant task
ant jacocoalltests -Dtestclasses.extensions="gpcommercewebservices,gpcommercecore,gpb2bstorefront,gpcommercefacades,gpcommercestorefront,gpintegration,gpcommonaddon,gpb2baccaddon,gpb2binitialdata,gpcommercecockpits,gpcommercefulfilmentprocess,gpcommerceinitialdata,gpcommercetest"

      1)   Run “ant sonar”

Once build is successful, you can verify the project quality report at http://localhost:19000/projects


SonarLint Setup in Eclipse:

Download sonarlint from eclipse marketplace and restart eclipse



## Steps from other implementation

* Add this in platform build.xml.
* change the package highlighted.
* Run “ant testall”
* Access hybris/log/junit/index.html
 
```
<target name="testall" description="executes only specific tests I provide">
              <callback extname="" target="before_testall"/>
        <annotationtests  packages="com.rnf.*" annotations="unittests,demotests,integrationtests" web="false" />
              <callback extname="" target="after_testall"/>
     </target>
```

