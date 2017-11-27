To use the serialization feature, you have to structure your classes in a specific way.
All classes that represent an object must have the `JSONRoot` annotation and should implement the interface `JSONTypeSerializationHandler`.
The interface `JSONTypeSerializationHandler` takes lets you define how certain non-JSON data types are handled.
Finally, you have to mark all methods and/or fields that represent a JSON attribute with the `JSONAttribute` annotation.
The `JSONAttribute` wants you to give it a name and decide the read and write permission.
The given name will be used in the JSON.

## Example
```java
@JSONRoot
public class Person implements JSONTypeSerializationHandler {

	private static final DateFormat DATE_FORMAT = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
	
	private Date birthDate;
	private String firstName;
	private String lastName;
	private int age;
	
	@JSONAttribute(name = "birth_date", type = JSONAttribute.Type.SETTER);
	public void setBirthDate(Date birthDate) {
	
		this.birthDate = birthDate;
	}
	
	@JSONAttribute(name = "first_name", type = JSONAttribute.Type.SETTER);
	public void setFirstName(String firstName) {
	
		this.firstName = firstName;
	}
	
	@JSONAttribute(name = "last_name", type = JSONAttribute.Type.SETTER);
	public void setLastName(String lastName) {
	
		this.lastName = lastName;
	}
	
	@JSONAttribute(name = "age", type = JSONAttribute.Type.SETTER);
	public void setAge(int age) {
	
		this.age = age;
	}
	
	@JSONAttribute(name = "birth_date", type = JSONAttribute.Type.GETTER);
	public Date getBirthDate() {
	
		return this.birthDate;
	}
	
	@JSONAttribute(name = "first_name", type = JSONAttribute.Type.GETTER);
	public String getFirstName() {
	
		return this.firstName;
	}
	
	@JSONAttribute(name = "last_name", type = JSONAttribute.Type.GETTER);
	public String getLastName() {
	
		return this.lastName;
	}
	
	@JSONAttribute(name = "age", type = JSONAttribute.Type.GETTER);
	public int getAge() {
	
		return this.age;
	}

	@Override
	public Object serialize(Class<?> type, Object value) {
	
		if(type == Date.class) {
		
			return DATE_FORMAT.format((Date)value);
		}
		
		return null;
	}
	
	public Object deserialize(Class<?> type, Object value) {
	
		if(type == Date.class) {
		
			try {
			
				return DATE_FORMAT.parse(String.valueOf(value));
			
			} catch(Exception exception) {
			
				exception.printStackTrace();
			}
		}
		
		return null;
	}
}
```

Once you have done all that you can use the `JSONSerializer` to turn this class into an instance of `JSONObject` or the other way arround.