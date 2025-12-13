# 1. 복잡한 계산이 필요한경우에만 사용할것 단순히 화면에 표현하는 || 문자열 더하기로 처리할수 있는경우는 fragement처리할것

# 2. App 레벨 처리 (Enum.map)
* 로직 구현이 유연함, 복잡한 조건 분기 가능, DB 비종속적
* 대량 데이터 조회 시 반복문 비용 발생
* 비즈니스 로직이 포함된 복잡한 데이터 가공 시


# 3. Enum.map 예제
```
def list_users(params, user) do
  User
  |> select([u], %{
    value: u.id,
    label: u.display_name,
    # tag_label은 여기서 계산하지 않고 원본 데이터만 가져옵니다.
    display_name: u.display_name,
    employee_number: u.employee_number,
    email: u.email,
    organization: u.organization
  })
  |> Repo.all()                    # 1. DB에서 조회 실행
  |> Enum.map(&populate_tag_label/1) # 2. 조회된 결과 리스트를 순회하며 데이터 가공
end

# private 함수 혹은 모듈 함수 정의
defp populate_tag_label(user_map) do
  # 기존 맵에 tag_label 키를 추가
  Map.put(user_map, :tag_label, "#{user_map.display_name}(#{user_map.employee_number})")
end
```
