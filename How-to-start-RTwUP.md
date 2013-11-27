1. Make sure Redis is active (in Ubuntu, `redis-server` command on shell) and Storm is installed
1. Start Node.js server (`node server.js`)
1. Open `index.html` page on your browser
1. Start Storm topology (`storm jar RTwUP-jar-with-dependencies.jar storm.RtwupTopology`)
 1. if packaged as executable jar: ```java -jar target/RTwUP-jar-with-dependencies.jar src/test/resources/config.properties```