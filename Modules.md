```
class UserJSON(BaseModel):
    authenticated: bool = True
    name: str = ''
    email: str = ''
    session_key: str = ''
```