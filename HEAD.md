
### Head request

#### Compact form

```cs
Jolt.HEAD("Url").MakeRequest(
    OnComplete: (Result) =>
    {
        // do something...
    }
);
```

#### With optional callbacks

```cs
Jolt.HEAD("Url").MakeRequest(
    OnStart: () => { },
    OnComplete: (Result) => { },
    OnFail: (Error) => { }
);
```

#### With custom cookies

```cs
Jolt.HEAD("Url").
    .SetCookies("CookieName1", "CookieValue1")
    .SetCookies("CookieName2", "CookieValue2").MakeRequest(
    OnComplete: (Result) => { }
);
```
#### With authentication

```cs
Jolt.HEAD("Url").SetCredentials("key", "value").MakeRequest(
    OnComplete: (Result) => { }
);
```
