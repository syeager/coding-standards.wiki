### Should validators be injected or instantiated?
**Injected**

```
Task Create(ITaskValidator validator, ...)
```
**Pros**

1. Easier to unit test
2. Can change validators at runtime
3. This will actually be the better way since I'm using factories now
