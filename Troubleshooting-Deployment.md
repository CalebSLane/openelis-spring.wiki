# Overview
Below are some tips and tricks to try and get Maven, Eclipse, and Tomcat to work harmoniously in development

## Is Eclipse up to date?
This troubleshooting was written for Eclipse Photon (2018-2019)

## Is Maven installed in Eclipse?
Ensure m2e is installed on your Eclipse

## Is the build path configured properly?
Open project> properties > Java Build Path

Under libraries tab, ensure maven dependencies are included on the java build path along with your JRE

Under Source tab, ensure source folder is src/main/java and default output folder is {project_name}/target/classes

## Are the maven dependencies being made available to Tomcat?
Open project> properties > Deployment Assembly

Ensure there is Maven Dependencies under Source with a Deploy Path of WEB-INF/lib