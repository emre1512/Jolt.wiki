### Post JSON

#### Compact form

```cs
Jolt.POST("Url").AsJSON().MakeRequest(
    OnComplete: (Result) =>
    {
        // do something...
    }
);
```

#### With optional callbacks

```cs
Jolt.POST("Url").AsJSON().MakeRequest(
    OnStart: () => { },
    OnComplete: (Result) => { },
    OnFail: (Error) => { }
);
```

#### With custom cookies

```cs
Jolt.POST("Url").AsJSON()
    .SetCookies("CookieName1", "CookieValue1")
    .SetCookies("CookieName2", "CookieValue2")
    .MakeRequest(
    OnComplete: (Result) => { }
);
```

#### With authentication

```cs
Jolt.POST("Url").AsJSON().SetCredentials("key", "value").MakeRequest(
    OnComplete: (Result) => { }
);
```
***