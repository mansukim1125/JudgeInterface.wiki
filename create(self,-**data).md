## Prototype
```python
create(self, **data: Dict) -> None
```
## 설명
`data`를 self.**table_name** 테이블에 추가합니다. `perform_create(self, **data)`와 다른 점이라면 오버라이드하여 `data`의 특정 field의 값을 가공할 수 있습니다.