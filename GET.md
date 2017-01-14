
### Get JSON

#### Compact form

```cs
Jolt.GET("Url").AsJSON().MakeRequest(
    OnComplete: (Result) =>
    {
        // do something...
    }
);
```

#### With optional callbacks

```cs
Jolt.GET("Url").AsJSON().MakeRequest(
    OnStart: () => { },
    OnComplete: (Result) => { },
    OnFail: (Error) => { }
);
```

#### With custom cookies

```cs
Jolt.GET("Url").AsJSON()
    .SetCookies("CookieName1", "CookieValue1")
    .SetCookies("CookieName2", "CookieValue2")
    .MakeRequest(
    OnComplete: (Result) => { }
);
```

#### With authentication

```cs
Jolt.GET("Url").AsJSON().SetCredentials("key", "value").MakeRequest(
    OnComplete: (Result) => { }
);
```
***
### Get Files

#### Compact form

```cs
Jolt.GET("Url").AsFile().SaveTo("C:\\image.jpg").MakeRequest(
    OnComplete: () => { }
);
```

#### With optional callbacks

```cs
Jolt.GET("Url").AsFile().SaveTo("C:\\image.jpg").MakeRequest(
    OnStart: () => { },    
    OnComplete: () => { },
    OnFail: (Error) => { },
    OnProgress: (BytesRecieved, TotalBytes, ProgressPercentage) => { }
);
```

#### With custom cookies

```cs
Jolt.GET("Url").AsFile().SaveTo("C:\\image.jpg")
    .SetCookies("CookieName1", "CookieValue1")
    .SetCookies("CookieName2", "CookieValue2")
    .MakeRequest(
    OnComplete: () => { }
);
```

#### With authentication

```cs
Jolt.GET("Url").AsFile().SaveTo("C:\\image.jpg")
    .SetCredentials("key", "value").MakeRequest(
    OnComplete: (Result) => { }
);
```
***

### Get text/string

#### Compact form

```cs
Jolt.GET("Url").AsText().MakeRequest(
    OnComplete: (Result) =>
    {
        // do something...
    }
);
```

#### With optional callbacks

```cs
Jolt.GET("Url").AsText().MakeRequest(
    OnStart: () => { },
    OnComplete: (Result) => { },
    OnFail: (Error) => { }
);
```

#### With custom cookies

```cs
Jolt.GET("Url").AsText()
    .SetCookies("CookieName1", "CookieValue1")
    .SetCookies("CookieName2", "CookieValue2")
    .MakeRequest(
    OnComplete: (Result) => { }
);
```

#### With authentication

```cs
Jolt.GET("Url").AsText().SetCredentials("key", "value").MakeRequest(
    OnComplete: (Result) => { }
);
```