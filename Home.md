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