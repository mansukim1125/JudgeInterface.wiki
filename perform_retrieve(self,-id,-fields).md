## Prototype
```python
perform_retrieve(self, id: int = None, fields: List[str] = []) -> List
```
## 설명
`id`가 지정될 경우 해당하는 한 튜플을, 주어지지 않을 경우 전체 튜플을 SELECT합니다. `fields`는 속성을 프로젝션할 수 있습니다. 주어지지 않을 경우 전체를 프로젝션합니다.