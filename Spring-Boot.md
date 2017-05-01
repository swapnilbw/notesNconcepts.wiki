Spring boot war to JBOSS 6.2
1) extends SpringBootServletInitializer from application.java
2) pom.xml -- 
   A) change packing to war,
   B) exclude tomcat
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
			<exclusions>
				<exclusion>
					<groupId>org.springframework.boot</groupId>
					<artifactId>spring-boot-starter-tomcat</artifactId>
				</exclusion>
			</exclusions>

		</dependency>
    C) Add servlet dependecy
		<dependency>
			<groupId>javax.servlet</groupId>
			<artifactId>servlet-api</artifactId>
			<scope>provided</scope>
			<version>3.0</version>
		</dependency>

     D) Remove spring maven plug in 
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
			</plugin>

 3) FOR JBOSS 6.2 issue , add following to application.properties
server.servlet-path=/*
    