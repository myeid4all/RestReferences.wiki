
**Deploying Service** - We need to write one simple class that extends javax.ws.rs.core.Application. This class tells our application server which JAX-RS components we want to register.

```
ackage javax.ws.rs.core;

import java.util.Collections;
import java.util.Set;

public abstract class Application {
   private static final Set<Object> emptySet = Collections.emptySet();

   public abstract Set<Class<?>> getClasses();


   public Set<Object> getSingletons() {
      return emptySet;
   }

}
```

The _**getClasses()**_ method returns a list of JAX-RS service classes (and providers. Any JAX-RS service class returned by this method will follow the **per-request model** mentioned earlier. When the JAX-RS vendor implementation determines that an HTTP request needs to be delivered to a method of one of these classes, an instance of it will be created for the duration of the request and thrown away. You are delegating the creation of these objects to the JAX-RS runtime.

The _**getSingletons()**_ method returns a list of JAX-RS service objects (and providers). You, as the application programmer, are responsible for creating and initializing these objects. **These two methods tell the JAX-RS vendor which services you want deployed**

The **@ApplicationPath** defines the relative base URL path for all our JAX-RS services in the deployment.

