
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

- Add optional callbacks

```cs
Jolt.GET("Url").AsJSON().MakeRequest(
    OnStart: () => { },
    OnComplete: (Result) => { },
    OnFail: (Error) = { }
);
```