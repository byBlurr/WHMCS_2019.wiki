### Contents
* [Unsupported API Calls](#unsupported-api-calls)
* [Unsupported Action Function](#unsupported-action-function)

-----------------------------------------------------------------------------------

### Unsupported API Calls
You can still use this library to call unsupported actions. I can not support you if you have any issues.

**Example code for api call "AddProjectMessage"**
```csharp
public string AddProjectMessage(int ProjectId, string Message)
{
    NameValueCollection data = new NameValueCollection()
    {
        {"action", "AddProjectMessage"},
        {"projectid", ProjectId.ToString()},
        {"message", Message}
    };

    string req = _call.MakeCall(data);
    JObject result = JObject.Parse(req);

    if (result["result"].ToString() == "success")
        return result["result"];
    else
        throw new Exception("An API Error Ocurred", new Exception(result["message"].ToString()));
}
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