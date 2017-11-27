It is possible to format JSON data with the `JSONFormatter` class and the `format` method.
You just put your JSON data into it and it should return something like this:

Original:
```json
{"first_name":"John","last_name":"Doe"}
```

Formatted:
```json
{
	"first_name":"John",
	"last_name":"Doe"
}
```

The method `minimize` has the opposite effect.
There are also some parameters for the `format` method.
The parameter `indent` is the number of tabs or white spaces inserted for each level of indent.
The parameter `useTabs` decides if tabs or white spaces are used.
The parameter `useWindowsLineBreak` decides if `\r\n` or `\n` will be used as line break.