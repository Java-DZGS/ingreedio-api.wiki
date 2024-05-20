CORS configuration details is set in file `config/CorsConfig.java`.

Right now configuration allows for all requests from the specified origin (currently `localhost:3000`, soon origin at GCP). 

The configuration is set globally, however you can adjust the settings for individual controllers and their methods by using a `@CrossOrigin` annotation -- [example](https://spring.io/blog/2015/06/08/cors-support-in-spring-framework#controller-method-cors-configuration).

You can adjust the global configuration settings as well -- [example](https://spring.io/blog/2015/06/08/cors-support-in-spring-framework#global-cors-configuration).


