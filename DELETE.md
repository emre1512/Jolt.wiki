
### Delete request

#### Compact form

```cs
Jolt.DELETE("Url").MakeRequest(
    OnComplete: (Result) =>
    {
        // do something...
    }
);
```

#### With optional callbacks

```cs
Jolt.DELETE("Url").MakeRequest(
    OnStart: () => { },
    OnComplete: (Result) => { },
    OnFail: (Error) => { }
);
```

#### With custom cookies

```cs
Jolt.DELETE("Url").
    .SetCookies("CookieName1", "CookieValue1")
    .SetCookies("CookieName2", "CookieValue2").MakeRequest(
    OnComplete: (Result) => { }
);
```
#### With authentication

```cs
Jolt.DELETE("Url").SetCredentials("key", "value").MakeRequest(
    OnComplete: (Result) => { }
);
```
