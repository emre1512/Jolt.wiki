### Post JSON

#### Compact form

```cs
Jolt.POST("Url").AsJSON(YourJSONObject).MakeRequest(
    OnComplete: (Result) =>
    {
        // do something...
    }
);
```

#### With optional callbacks

```cs
Jolt.POST("Url").AsJSON(YourJSONObject).MakeRequest(
    OnStart: () => { },
    OnComplete: (Result) => { },
    OnFail: (Error) => { }
);
```

#### With custom cookies

```cs
Jolt.POST("Url").AsJSON(YourJSONObject)
    .SetCookies("CookieName1", "CookieValue1")
    .SetCookies("CookieName2", "CookieValue2")
    .MakeRequest(
    OnComplete: (Result) => { }
);
```

#### With authentication

```cs
Jolt.POST("Url").AsJSON(YourJSONObject).SetCredentials("key", "value").MakeRequest(
    OnComplete: (Result) => { }
);
```
***

### Post application/x-www-form-urlencoded

#### Compact form

```cs
Jolt.POST("Url").AsForm().
    .AddField("Name", "myName")
    .AddField("Surname", "mySurname").MakeRequest(
    OnComplete: (Result) =>
    {
        // do something...
    }
);
```

#### With optional callbacks

```cs
Jolt.POST("Url").AsForm().
    .AddField("Name", "myName")
    .AddField("Surname", "mySurname").MakeRequest(
    OnStart: () => { },
    OnComplete: (Result) => { },
    OnFail: (Error) => { }
);
```

#### With custom cookies

```cs
Jolt.POST("Url").AsForm().
    .SetCookies("CookieName1", "CookieValue1")
    .AddField("Name", "myName")
    .AddField("Surname", "mySurname").MakeRequest(
    OnComplete: (Result) => { }
);
```

#### With authentication

```cs
Jolt.POST("Url").AsForm().
    .SetCredentials("key", "value")
    .AddField("Name", "myName")
    .AddField("Surname", "mySurname").MakeRequest(
    OnComplete: (Result) => { }
);
```
***

### Post multipart/form-data

#### Compact form

```cs
Jolt.POST("Url").AsMultipart()
    .AddFile(C:\\image.jpg)
    .AddField("Name", "myName")
    .AddField("Surname", "mySurname").MakeRequest(
    OnComplete: (Result) =>
    {
        // do something...
    }
);
```

#### With optional callbacks

```cs
Jolt.POST("Url").AsMultipart()
    .AddFile(C:\\image.jpg)
    .AddField("Name", "myName")
    .AddField("Surname", "mySurname").MakeRequest(
    OnStart: () => { },
    OnComplete: (Result) => { },
    OnFail: (Error) => { },
    OnProgress: (BytesRecieved, TotalBytes, ProgressPercentage) = { }
);
```

#### With custom cookies

```cs
Jolt.POST("Url").AsMultipart()
    .SetCookies("CookieName1", "CookieValue1")
    .AddFile(C:\\image.jpg)
    .AddField("Surname", "mySurname").MakeRequest(
    OnComplete: (Result) => { }
);
```

#### With authentication

```cs
Jolt.POST("Url").AsMultipart().
    .AddFile(C:\\image.jpg)
    .AddField("Surname", "mySurname")
    .SetCredentials("key", "value").MakeRequest(
    OnComplete: (Result) => { }
);
```
***

### Post text/string

#### Compact form

```cs
Jolt.POST("Url").AsText().MakeRequest(
    OnComplete: (Result) =>
    {
        // do something...
    }
);
```

#### With optional callbacks

```cs
Jolt.POST("Url").AsText().MakeRequest(
    OnStart: () => { },
    OnComplete: (Result) => { },
    OnFail: (Error) => { }
);
```

#### With custom cookies

```cs
Jolt.POST("Url").AsText()
    .SetCookies("CookieName1", "CookieValue1")
    .SetCookies("CookieName2", "CookieValue2")
    .MakeRequest(
    OnComplete: (Result) => { }
);
```

#### With authentication

```cs
Jolt.POST("Url").AsText().SetCredentials("key", "value").MakeRequest(
    OnComplete: (Result) => { }
);
```