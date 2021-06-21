## Prototype
```python
create(self, **data: Dict) -> None
```
## 설명
`data`를 self.**table_name** 테이블에 추가합니다. `perform_create(self, **data)`와 다른 점이라면 오버라이드하여 `data`의 특정 field의 값을 가공할 수 있습니다.
## 사용 예
다음은 Users의 오버라이드된 create입니다.
```python
def create(self, **data: Dict):
    if 'password' in data:
        password = data.get('password')
        hashed_password = bcrypt.hashpw(password.encode('utf-8'), bcrypt.gensalt())
        data['password'] = hashed_password.decode()

    return super().create(**data)
```
위 예시를 보면 입력된 `password`를 `bcrypt`를 통해 암호화한 값으로 덮어씀을 알 수 있습니다.