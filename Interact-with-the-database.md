## First step with EvoDatabase

This page will explain to you how you can interact with the Database when you've imported the API in your project
which I explain how to get import [here](https://github.com/Palmuss/EvoliumRepo/wiki/Starting-with-Evolium-API#access-to-evoplugin)

EvoDatabase class has been added in the v1.2 of the API

### Send SQL request

Okay so imagine you want to send SQL request to the database and get the result of it, you can do:

```java
package fr.palmus.evoplugin;

import fr.palmus.evoplugin.persistance.mysql.EvoDatabase;

public class Example {
    
    public void test() {
        /**
         * To interact with the database, you'll use mainly one class called EvoDatabase,
         * you can do a lot with this class just with one function: EvoDatabase.sendSqlRequest()
         * it takes 2 parameters: 1 = The sql request || 2 = if the request return something true if so no if not
         */
        EvoDatabase.sendSqlRequest("A SQL REQUEST", false); 
        
        // I let you explore the rest of the class which contains 2 more very useful functions
    }
}
```

I let you discover the rest of the class by yourself, as i said this class is very usefull to interact with the database, i left some comments inside it ! You can take a look if you want to better understand how everything's working