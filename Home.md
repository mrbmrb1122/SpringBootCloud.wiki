Welcome to the SpringBootCloud wiki!

- Create user- 201 user created. Response.created(). 
- Delete User-> 200 success. No content method. Response.nocontent(); 

### ResponseEntity
```java
  @PostMapping("/jpa/users")
  public ResponseEntity<Object> createUser(@Valid @RequestBody User user) {
  User savedUser = userRepository.save(user);
  URI location = ServletUriComponentsBuilder.fromCurrentRequest().path("/{id}").buildAndExpand(savedUser.getId())
				.toUri();
   return ResponseEntity.created(location).build();
  }
```
### ControllerAdvice and ExceptionHandling
```java
@ResponseStatus(HttpStatus.NOT_FOUND)
public class UserNotFoundException extends RuntimeException {
	public UserNotFoundException(String message) {
		super(message);
	}
}

@ControllerAdvice
@RestController
public class CustomizedResponseEntityExceptionHandler extends ResponseEntityExceptionHandler {

	@ExceptionHandler(Exception.class)
	public final ResponseEntity<Object> handleAllExceptions(Exception ex, WebRequest request) {
		ExceptionResponse exceptionResponse = new ExceptionResponse(new Date(), ex.getMessage(),
				request.getDescription(false));
		return new ResponseEntity(exceptionResponse, HttpStatus.INTERNAL_SERVER_ERROR);
	}

	@ExceptionHandler(UserNotFoundException.class)
	public final ResponseEntity<Object> handleUserNotFoundException(UserNotFoundException ex, WebRequest request) {
		ExceptionResponse exceptionResponse = new ExceptionResponse(new Date(), ex.getMessage(),
				request.getDescription(false));
		return new ResponseEntity(exceptionResponse, HttpStatus.NOT_FOUND);
	}
}

public class ExceptionResponse {
private Date timestamp;
private String message;
private String details;

public ExceptionResponse(Date timestamp, String message, String details) {
	super();
	this.timestamp = timestamp;
	this.message = message;
	this.details = details;
}

public Date getTimestamp() {
	return timestamp;
}

public String getMessage() {
	return message;
}

public String getDetails() {
	return details;
}

}

@DeleteMapping("/users/{id}")
public void deleteUser(@PathVariable int id) {
	User user = service.deleteById(id);
		
	if(user==null)
	throw new UserNotFoundException("id-"+ id);		
}

```
### Validation and Validation Exception messages:
- #### ResponseEntityExceptionHandler  - Take a look there are couple of methods. 
- #### BindingResult - Take a look there are couple of methods.
```java
import org.springframework.web.servlet.mvc.method.annotation.ResponseEntityExceptionHandler;
import com.in28minutes.rest.webservices.restfulwebservices.user.UserNotFoundException;

@ControllerAdvice
@RestController
public class CustomizedResponseEntityExceptionHandler extends ResponseEntityExceptionHandler {

@Override
protected ResponseEntity<Object> handleMethodArgumentNotValid(MethodArgumentNotValidException ex,
	HttpHeaders headers, HttpStatus status, WebRequest request) {
	ExceptionResponse exceptionResponse = new ExceptionResponse(new Date(), "Validation Failed",
		ex.getBindingResult().toString());
	return new ResponseEntity(exceptionResponse, HttpStatus.BAD_REQUEST);
 }	
}

@Entity
public class User {

@Id
@GeneratedValue
private Integer id;

@Size(min=2, message="Name should have atleast 2 characters")
@ApiModelProperty(notes="Name should have atleast 2 characters")
private String name;
}

@PostMapping("/jpa/users")
public ResponseEntity<Object> createUser(@Valid @RequestBody User user) {
	User savedUser = userRepository.save(user);
	URI location = ServletUriComponentsBuilder.fromCurrentRequest().path("/{id}").buildAndExpand(savedUser.getId())
		.toUri();
	return ResponseEntity.created(location).build();
}
```
Like @size we have some other java validations where we can use:
```java
@AssertFalse
@AssertTrue
@DecimalMax
@DecimalMin
@Digits
@Future   (for dates)
@Past     (for dates)
@Max, @Min, @Null, @NotNull, @Pattern, @Size
```

### HATEOAS
HATEOAS (Hypermedia as the Engine of Application State) is a constraint of the REST application architecture that keeps the RESTful style architecture unique from most other network application architectures. The term “hypermedia” refers to any content that contains links to other forms of media such as images, movies, and text.

#### For example, below given JSON response may be from an API like HTTP GET 
http://api.domain.com/management/departments/10
```Jason
{
    "departmentId": 10,
    "departmentName": "Administration",
    "locationId": 1700,
    "managerId": 200,
    "links": [
        {
            "href": "10/employees",
            "rel": "employees",
            "type" : "GET"
        }
    ]
}
```
Implementation:
pox.xml dependency:
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-hateoas</artifactId>
    <version>1.2.2.RELEASE</version>
</dependency>
```
```java
import static org.springframework.hateoas.mvc.ControllerLinkBuilder.linkTo;
import static org.springframework.hateoas.mvc.ControllerLinkBuilder.methodOn;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.hateoas.Resource;
import org.springframework.hateoas.mvc.ControllerLinkBuilder;

@GetMapping("/jpa/users/{id}")
	public Resource<User> retrieveUser(@PathVariable int id) {
		Optional<User> user = userRepository.findById(id);

		if (!user.isPresent())
			throw new UserNotFoundException("id-" + id);

		// "all-users", SERVER_PATH + "/users"
		// retrieveAllUsers
		Resource<User> resource = new Resource<User>(user.get());

		ControllerLinkBuilder linkTo = linkTo(methodOn(this.getClass()).retrieveAllUsers());

		resource.add(linkTo.withRel("all-users"));

		// HATEOAS

		return resource;
	}
```
### Internationalization

##### Configuration 
- LocaleResolver
   - Default Locale - Locale.US
- ResourceBundleMessageSource

Implementation:
```java
/src/main/resources/messages.properties
good.morning.message=Good Morning
/src/main/resources/messages_fr.properties
good.morning.message=Bonjour

/src/main/resources/application.properties
spring.messages.basename=messages

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.web.servlet.LocaleResolver;
import org.springframework.web.servlet.i18n.AcceptHeaderLocaleResolver;

@SpringBootApplication
public class RestfulWebServicesApplication {
 public static void main(String[] args) {
	SpringApplication.run(RestfulWebServicesApplication.class, args);
}

@Bean
public LocaleResolver localeResolver() {
	AcceptHeaderLocaleResolver localeResolver = new AcceptHeaderLocaleResolver();
	localeResolver.setDefaultLocale(Locale.US);
	return localeResolver;
}
}

@GetMapping(path = "/hello-world-internationalized")
 public String helloWorldInternationalized() {
	return messageSource.getMessage("good.morning.message", null, 
			LocaleContextHolder.getLocale());
}


```
