### Contents
* [Unsupported API Calls](#unsupported-api-calls)
* [Supported API Calls](#supported-api-calls)
* [Unsupported Action Function](#unsupported-action-function)

-----------------------------------------------------------------------------------

### Unsupported API Calls
You can still use this library to call unsupported actions. I can not support you if you have any issues.
```csharp

```

### Supported API Calls
You can call supported actions, your own way. Again, this isn't recommended and I will not support you if you have any issues.
```csharp

```

### Unsupported Action Function
The function [[UnsupportedAction()]] helps you make api calls that are not supported. This function cuts out most of the code from the 'Unsupported API Calls' section.

**Input:** NameValueCollection data

**Process:** Takes the input data and makes the api call.

**Return:** JObject result

**Example code for api call "AddProjectMessage"**
```csharp
public void AddProjectMessage(int ProjectId, string Message)
{
    NameValueCollection data = new NameValueCollection()
    {
        {"action", "AddProjectMessage"},
        {"projectid", ProjectId.ToString()},
        {"message", Message}
    };

    JObject result = UnsupportedAction(data);
    Console.WriteLine("Result: {0}\nMessage: {1}", result["result"], result["message"]);
}
```