Its the first Spring Boot with Restful Web Service Project

build the project:

mvn clean install

Run the Project

java -jar demo-0.0.1-SNAPSHOT.jar

You can see following in the cons

2017-03-11 22:22:22.356  INFO 10602 --- [           main] o.s.j.e.a.AnnotationMBeanExporter        : Registering beans for JMX exposure on startup
2017-03-11 22:22:22.371  INFO 10602 --- [           main] o.s.c.support.DefaultLifecycleProcessor  : Starting beans in phase 0
2017-03-11 22:22:22.562  INFO 10602 --- [           main] s.b.c.e.t.TomcatEmbeddedServletContainer : Tomcat started on port(s): 8001 (http)


Test the Restful service from Browser

http://localhost:8001/customer/getCustomer?id=1

Output

{"id":1,"name":"Testing"

http://localhost:8001/customer/getCustomers

{"1":{"id":1,"name":"First"},"2":{"id":2,"name":"Second"},"3":{"id":3,"name":"Third"}}

Actuator

Its used to health check for the above services

Try the followings

http://localhost:<port>/metrics

http://localhost:<port>/env

http://localhost:<port>/trace

http://localhost:<port>/health
http://localhost:<port>/beans


