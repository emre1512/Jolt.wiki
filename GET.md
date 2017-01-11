
### Get JSON

- Compact form

```cs
Jolt.GET("Url").AsJSON().MakeRequest(
    OnComplete: (Result) =>
    {
        // do something...
    }
);
```

- With optional callbacks

```cs
Jolt.GET("Url").AsJSON().MakeRequest(
    OnStart: () => { },
    OnComplete: (Result) => { },
    OnFail: (Error) => { }
);
```

- With custom cookies

```cs
Jolt.GET("Url").AsJSON().SetCookies("Name", "Value").MakeRequest(
    OnComplete: (Result) => { }
);
```

- With authentication

```cs
Jolt.GET("Url").AsJSON().SetCredentials("key", "value").MakeRequest(
    OnComplete: (Result) => { }
);
```