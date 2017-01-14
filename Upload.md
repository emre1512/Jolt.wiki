
### Upload files to a ftp

#### Compact form

```cs
Jolt.Upload("Url").AddFile("C:\\image.jpg")
    .SetCredentials("username", "password").MakeRequest(
    OnComplete: () =>
    {
        // do something...
    }
);
```

#### With optional callbacks

```cs
Jolt.Upload("Url").AddFile("C:\\image.jpg")
    .SetCredentials("username", "password").MakeRequest(
    OnStart: () => { },
    OnComplete: () => { },
    OnFail: (Error) => { }
);
```

