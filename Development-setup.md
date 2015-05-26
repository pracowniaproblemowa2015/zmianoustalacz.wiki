This page contains instructions on how to setup development environment for working on scheduler.

#Initial setup
This steps are for linux users. I have no knowledge how to setup on windows. Maybe Przemek can help?

##Requirements
1. Java 7
2. Maven 3
3. Mysql 5.2



Clone the repository withe following command.
`git colone https://github.com/pracowniaproblemowa2015/zmianoustalacz.git`

## Database setup
1. Create database and user `scheduler`.

        CREATE USER 'scheduler'@'localhost' IDENTIFIED BY 'scheduler';
        CREATE DATABASE scheduler character set 'utf8';
        GRANT ALL ON scheduler.* TO 'scheduler'@'localhost';

## Backend setup
1. Go to backend folder `cd zmianoustalacz/backend`
2. Execute `mvn eclipse:eclipse` in the root directory.
3. Import backend project to Eclipse (do *not* use any Eclipse Maven plugins).
Filke > Import... > General > Existing project
4. Configure M2_REPO classpath variable to value `/home/you/.m2/repository`.
5. Import `eclipse-java-formatter.xml` to Eclise (Window > Preferences > Java > Code Style > Formatter > Import).
6. Set XML editor in Eclipse (Window > Preferences > XML > XML Files > Editor) to line width of 120 and indentation using spaces (size 4).
7. Start application on tomcat 7 server

## AngularJS setup
1. Install Node.js and npm using one of the scripts from this page: https://gist.github.com/isaacs/579814
2. Go to backend folder and install required packages:

        npm install
        npm install -g bower
        npm install -g yo
        npm install grunt
        bower install

3. Start serving the frontend:

        grunt serve