## 1. Dependencies
1. Java SDK 11
2. Install Tomcat 9.0 [click here](https://tomcat.apache.org/download-90.cgi), and register an account by adding `<user username="admin" password="admin" roles="manager-gui" />` to the `tomcat-users.xml` under `C:\Program Files\Apache Software Foundation\Tomcat 9.0\conf`.
3. Install Maven [click here](https://maven.apache.org/download.cgi). Please follow the instruction here [click here](https://www.baeldung.com/install-maven-on-windows-linux-mac)

## 2. Database configuration
1. Run the SQL script `databaseconfig.sql` under folder `database` in the project.
2. Run every SQL scripts under the path `/Database/procedure` in the project.
3. Run the SQL script `Mockdata.sql` to create mock data for testing.

## 3. Tomcat configuration
1. To declare a JNDI DataSource for the MySQL database above, you must create a Resource XML element.
2. Go to Tomcat configuration folder, usually at `C:\Program Files\Apache Software Foundation\Tomcat 9.0\conf`.
3. Open the `content.xml` on that configuration folder.
4. Add the following code in `<Content> *add here* </Content>` tags. Replace your `username` and `password` with your SQL username and password.

`<Resource name="jdbc/pe2018" auth="Container" type="javax.sql.DataSource"
              maxTotal="100" maxIdle="30" maxWaitMillis="10000"
              username="<your-mysql-username>" password="<your-mysql-password>" driverClassName="com.mysql.cj.jdbc.Driver"
              url="jdbc:mysql://localhost:3306/pe2018?allowPublicKeyRetrieval=TRUE&amp;useSSL=FALSE"/>`

## 4. Maven Tomcat deploy
1. Go to server's folder: `cd server`.
2. Compile the project: `mvn package`.
3. Deloy with cargo plugin by: `mvn cargo:deploy`.
4. Run Tomcat's server by running `startup.bat` from your Tomcat directory. Example: `C:\Program Files\Apache Software Foundation\Tomcat 9.0\bin\startup.bat`.
5. __Further information:__ [click here](https://www.baeldung.com/tomcat-deploy-war)
6. **Optional:** IntelliJ IDEA run/debug web application on Tomcat: [click here](https://mkyong.com/intellij/intellij-idea-run-debug-web-application-on-tomcat/)

## 5. Possible errors
1. Cannot run Tomcat 9.0, when you click the `startup.bat` under `\Tomcat9.0\bin` but it doesn't turn on. Probably, the port 8080 is occupied by some process in the operating system. To close the process occupying the port, you need to execute the following commands via CMD, `netstat -ano | findStr :8080` gives you the PID occupying the port number 8080 (it should be in the last column) and then execute `taskkill \PID <PID-to-kill> \F` to force terminate the process with the given process ID (PID).
2. If the above approach is not working, you should try to open `startup.bat` via CMD by accessing to the Tomcat folder `C:\Program Files\Apache Software Foundation\Tomcat 9.0\bin` and open CMD from that path, then write `startup.bat` and enter to turn the Tomcat on.
3. I cannot see any data returning from back-end, please once again, check your mock data.