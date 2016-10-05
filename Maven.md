Maven Settings Configuration for Nexus and Sonar

       <mirror>
            <!--This sends everything else to /public -->
            <id>nexus</id>
            <mirrorOf>*</mirrorOf>
            <!--      <url>http://nexus.yourdomain.nl/content/groups/public</url> -->
            <url>http://ec2-52-11-197-18.us-west-2.compute.amazonaws.com:8081/nexus/content/groups/public</url>
        </mirror>
		
	<profile>
            <id>sonar</id>
            <properties>
                <sonar.jdbc.url>
                    jdbc:mysql://ec2-50-112-42-201.us-west-2.compute.amazonaws.com:3306/sonar
                </sonar.jdbc.url>
                <sonar.jdbc.driverClassName>com.mysql.jdbc.Driver</sonar.jdbc.driverClassName>
                <sonar.jdbc.username>sonar</sonar.jdbc.username>
                <sonar.jdbc.password>sonar</sonar.jdbc.password>
                <!--<sonar.host.url>
                      http://ec2-52-38-201-242.us-west-2.compute.amazonaws.com:9000
                  </sonar.host.url>-->
            </properties>
        </profile>
