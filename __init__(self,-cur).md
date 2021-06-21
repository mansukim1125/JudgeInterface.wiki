## Prototype
```python
__init__(self, cur)
```
## 설명
`cur`은 DB Connector의 cursor입니다. 또한 해당 함수를 오버라이드하여 다음의 Instance Variable을 정의할 수 있습니다.

1. self.**create_fields**  
INSERT할 때 필수적으로 필요한 Fields를 `List`로 정의할 수 있습니다.
2. self.**retrieve_fields**  
SELECT할 때 필요한 Fields를 `List`로 정의할 수 있습니다.
3. self.**update_fields**  
UPDATE할 때 필수적으로 필요한 Fields를 `List`로 정의할 수 있습니다.
4. self.**table_name**  
액세스할 테이블의 이름을 `str`로 정의할 수 있습니다.
## 사용 예
다음은 Users 테이블의 Interface입니다.
```python
class UsersInterface(AbstractInterface):
    def __init__(self, cur):
        super().__init__(cur)
        self.create_fields = ['username', 'password', 'email']
        self.retrieve_fields = ['id', 'username', 'email']
        self.update_fields = ['password', 'email']
        self.table_name = 'judge.USERS'
```
