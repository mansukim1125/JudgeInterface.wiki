## Prototype
```python
update(self, id: int, **data: Dict) -> None
```
## 설명
`id`로 지정되는 한 튜플을 `data`로 갱신합니다. `perform_update(self, id, **data)`와 다른 점이라면 오버라이드하여 `data`의 특정 field의 값을 가공할 수 있습니다.