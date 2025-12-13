# App 레벨 처리 (Enum.map)
* 로직 구현이 유연함, 복잡한 조건 분기 가능, DB 비종속적
* 대량 데이터 조회 시 반복문 비용 발생
* 비즈니스 로직이 포함된 복잡한 데이터 가공 시

```
defmodule MyApp.Accounts.User do
  use Ecto.Schema
  import Ecto.Changeset

  schema "users" do
    field :display_name, :string
    field :employee_number, :string
    # DB에는 없지만 Struct에는 있는 가상 필드 (changeset에 필요시만 생성)
    field :tag_label, :string, virtual: true
  end

  # 데이터를 가져온 후 채워넣고 싶다면(**함수를 정의 하는 위치가 중요**)
  def populate_tag_label(user) do
    %{user | tag_label: "#{user.display_name} (#{user.employee_number})"}
  end
end
```
