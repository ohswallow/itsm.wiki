### 1. 등록 (Insert) → Ecto.build_assoc 사용 O
> 이유: "이 데이터의 부모(주인)가 누구인지" ID를 자동으로 채워주기 위해 필수입니다.
> ITSM 예시: 로그인한 유저가 새 티켓 작성 시 (user_id 자동 주입).
> user |> Ecto.build_assoc(:tickets)

### 2. 수정 (Update) → Ecto.build_assoc 사용 X
> 이유: 이미 DB에 저장된 데이터는 부모 ID를 가지고 있습니다. 다시 맺어줄 필요가 없습니다.
> 방법: DB에서 조회(Repo.get)한 구조체를 바로 변경(changeset)합니다.

### 3. 한 줄 요약:
> "새끼(자식 데이터) 칠 때만 부모가 필요하고(build_assoc), 다 큰 놈 고칠 땐 부모가 필요 없다."


### 4. 예제
```
defmodule Itsm.Accounts.User do
..생략..
    has_many :requests, Itsm.Service.Request, foreign_key: :requestor_id
..생략..
end
```
서비스요청에 대한 요청자의 연관관계를 만들것 :requests로 1:N 연관 관계만들것
foreign_key를 지정하는 이유는 Itsm.Service.Request 기본키를 사용함 id를 사용 그래서 requestor_id를 지정해주어야함

```
defmodule Itsm.Service.Request do
..생략..
   belongs_to :requestor, Itsm.Accounts.User
..생략..
end
```
requestor 연관컬럼 , requestor_id(실제컬럼) 생성하기 위해서 꼭  belogs 1:1 관계를 설정해주어야함

```
defmodule Itsm.Service do
..생략..

  def create_request(user, attrs \\ %{}) do
    user
    |> Ecto.build_assoc(:requests)
    |> Request.changeset(attrs)
    |> Ecto.Changeset.put_change(:requestor_name, user.display_name)
    |> Repo.insert()
..생략..
end
```
user와 request의 연관관계인 :requests컬럼을 이용하여  Ecto.build_assoc통해 유저 ID가 저장됨
user의 정보에서 추가적으로 필요한 정보는 Ecto.Changeset.put_change(:request_name, user.display_name) 형식으로 추가 필요합니다.

user 테이블에 인사정보가 퇴직시 삭제됨으로 삭제되지 않는 이름과 부서명을 표출을 할때 Ecto.Changeset.put_change 메소드를 사용해서 입력해야합니다.