# 1. DB 레벨 처리 (fragment)	                 
* 성능이 빠름 (데이터 전송량 최적화), 코드가 간결함	
* SQL 문법이 복잡해질 수 있음, 디버깅이 어려움	
* 단순 포맷팅, 정렬, 필터링, 집계 함수 사용시

# 2. fragment 예제
```
User
  |> select([u], %{
    value: u.id,
    label: u.display_name,
    tag_label: fragment("? || '(' || ? || ')'", u.display_name, u.employee_number),   # fragment 사용
    display_name: u.display_name,
    employee_number: u.employee_number,
    email: u.email,
    organization: u.organization
  })
  |> Repo.all()
```
