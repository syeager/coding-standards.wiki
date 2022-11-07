### Should validators be injected or instantiated?
**Injected**

```
Task Create(ITaskValidator validator, ...)
```

1. Easier to unit test
2. Can change validators at runtime
3. This will actually be the better way since I'm using factories now
4. Pushes users to use the factory class since it doesn't require an IValidator to call
