### Putt files

#### Compact form

```cs
Jolt.PUT("Url").AddFile("C:\\image.jpg").MakeRequest(
    OnComplete: () =>
    {
        // do something...
    }
);
```

#### With optional callbacks

```cs
Jolt.PUT("Url").AddFile("C:\\image.jpg").MakeRequest(
    OnStart: () => { },
    OnComplete: () => { },
    OnFail: (Error) => { },
    OnProgress: (BytesRecieved, TotalBytes, ProgressPercentage) = { }
);
```

#### With custom cookies

```cs
Jolt.PUT("Url").AddFile("C:\\image.jpg")
    .SetCookies("CookieName1", "CookieValue1").MakeRequest(
    OnComplete: () => { }
);
```

#### With authentication

```cs
Jolt.PUT("Url").AddFile("C:\\image.jpg")
    .SetCredentials("key", "value").MakeRequest(
    OnComplete: (Result) => { }
);
```
***