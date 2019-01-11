## Spring Core
#### Why Spring:
 - IOC /DI:
 - Good Integration : Struts, Hibernate. Its good integration but Its dont force you to use.. Its a flexibility.
 - Flexibility: Integration with other frameworks
#### Spring's Singleton:
- Java Singleton means: One instance per JVM
- Spring Singleton means: One Instance per application container.
#### Cross Cutting functionality: AOP
<pre>
We can achive by using ASPECT-POintcut AOP.

If we want to implements Logging whenever methods call like Before method.. end of the method
Point-CUt: Defining which are the methods are intercepted..

This is PointCut
//*save*
//*.get*

Aspect: what the code/functionality which we are we are trying to implement
Logger.logMsg(Logger.INFO, methodName + methodParams);
Different Types of AOP advices:
Before Advice
After returning 
After throw
..
..
</pre>
#### Caching implementation in Spring:
````Java
@Configuration
@EnableCaching
public class AppConfig{
} 
//Next step 
@Cacheable("players"){
public player findPlayer(int playerID){
}
@CachePut: Update existing cache.
@CacheEvict: Remove from Cache. EX: player is deleted.

//EhCache: anoother Caching framework
````
#### Spring Batch features:
- Restartability : Easy to restart a batch program from where it failed
- Different Readers and Writers : Provides great support to read from JMS, JDBC, Hibernate, iBatis etc. It can write to JMS, JDBC, Hibernate and more.
- Chunk Processing : If we have 1 Million records to process, these can be processed in configurable chunks (1000 at a time or 10000 at a time).
- Easy to implement proper transaction management even when using chunk processing.
- Easy to implement parallel processing. With simple configuration, different steps can be run in parallel.
- Spring also provides integration with well known cacheing frameworks like EHCache

### Spring Annotations:
<pre>
@Component/Service : Spring framework Wants to know which are the things/beans life cycle needs to be maintained by the IOC Container.
@AutoWired
@Configuration : Before it was XMls to launch application context. Now we can use @Configuration to lunch applicaiton context. 
@ComponentScan : Specifies where we can search for components/Services.
@RunWith
@ContextConfiguration : What's the context classs
</pre>

#### 1 ) @Component/Service : 
````java
// no need to specify here.
interface HiService{
public String SayHi();
}

@Component 
public class GoodMorningServiceImpl implements HiService{

  public String SayHi(){
  }
}
public class DependencyInjectionJavaContextexmp{

   @AutoWired
   Private Hiservice service;

}
````
#### 2) Configuration: will have the all the configuration information.
````java
@Configuration
public class JavaTestContext{
}
````
#### 3) @ComponenrScan:
````java
@Configuration
@ComponentScan(basPackages="Com.services")
public class JavaTestContext{
}
````
#### 4) ContextConfiguration:
````java
@Configuration
@ComponentScan(basPackages="Com.services")
public class JavaTestContext{

}

@RunWith(SpringJUnitClassRunner.class)
@ContextConfiguration(classes=JavaTestConext.class)
public class DependencyInjectionJavaContextexmp{
   @AutoWired
   Private Hiservice service;
}
````

#### @Inject:
Inject also serves same like as @Autowired. But @Inject is from JSR330. From Spring 3, it supports all JSR annotations.
JSR330 Annotations: 
@Inject, @Named, @Qualifier, @Scope and @Singleton.