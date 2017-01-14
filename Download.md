
### Download files from ftp

#### Compact form

```cs
Jolt.Download("Url").SaveTo("C:\\image.jpg")
    .SetCredentials("username", "password").MakeRequest(
    OnComplete: () =>
    {
        // do something...
    }
);
```

#### With optional callbacks

```cs
Jolt.Download("Url").SaveTo("C:\\image.jpg")
    .SetCredentials("username", "password").MakeRequest(
    OnStart: () => { },
    OnComplete: () => { },
    OnFail: (Error) => { }
);
```

