There are multiple ways to parse JSON.
If you already know what the data is, you can parse it type safe.
The `JSONObject` and `JSONArray` class have constructors that parse JSON to construct the object.
This will throw a `ClassCastException` if JSON which represents an array is parsed by the constructor of `JSONObject`.

If you don't know what type of data the JSON is containing, you can use the `JSONParser` class.
Its `parse` method will return an instance of either `JSONObject`, `JSONArray`, `String`, `Boolean`, `Number` or `null`.
You just have to check what it really is with `instanceof` and then cast it.

If invalid JSON is thrown into the `JSONParser`, it will throw a `JSONParseException`.

## Examples
```java
try {

	JSONObject object = new JSONObject(myJSONData);
	// or
	JSONObject object = (JSONObject)new JSONParser().parse(myJSONData);
	
	// works the same for JSONArray

} catch(JSONParseException exception) {

	exception.printStackTrace();
}
```