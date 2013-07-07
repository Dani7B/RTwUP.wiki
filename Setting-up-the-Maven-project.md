If you haven't got **Eclipse IDE for Java EE Developers** - or for whatever reasons Maven is not part of your Eclipse installation, you should download and install the _M2E-Web Tool Project plugin for Eclipse_ from the Eclipse Marketplace.

In the Project Explorer, create a new Maven Project. Make sure only "Use default workspace location" is checked and press Next. Wait for the windows to download all the archetypes, then select maven-archetype-webapp. In the next screen you'll have to fill in some details, such as the group Id (e.g. ggd), archetype id (e.g. RTwUP). Then you can press "Finish" and the project will be created.   
It may depends on how your buildpath is configured, but if Eclipse highlights a problem with the Java version set in your buildpath, go fixing the issue.   
You can integrate the latest **Twitter4J** build easily by just including the following lines in your _pom.xml_ (We are using **Twitter Stream API**).   
   
    <dependencies>   
       <dependency>   
           <groupId>org.twitter4j</groupId>   
           <artifactId>twitter4j-stream</artifactId>   
           <version>[3.0,)</version>   
       </dependency>   
       ...   
    </dependencies>
  
If you use Eclipse to open and modify pom.xml, hit the Dependencies tab and click Add (on the left), then fill in the fields with the details given above in the XML format.
You should also integrate **Storm** in your Maven project. The first thing to do is to add a dependency in your pom.xml (before the ``<dependencies>`` tag) like this:   

    <repositories>   
       <repository>   
           <id>clojars.org</id>   
           <url>http://clojars.org/repo </url>   
       </repository>   
    </repositories>   

Then, like what you did before with the Twitter4J dependency, add the Storm dependency:
   
    <dependencies>   
      <dependency>   
          <groupId>storm</groupId>   
          <artifactId>storm</artifactId>   
          <version>[0.7.2,)</version>    
          <scope>test</scope>   
       </dependency>   
    </dependencies>   

Refresh your project if required.