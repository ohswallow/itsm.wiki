### 1.Workflow Context (상위)    
여러 도메인을 엮어 비즈니스 시나리오를 완성함.예: Service
예) Multi 사용하는 비즈니스 시나리오 
절대 절대 각 도메인의 특화되는 일을 하지말것
예) 
```
defmodule Service
... 생략
  def create_request(
        %User{} = user,
      ) do
    new_request = %Request{ 
      requestor: user,
      requestor_name: user.display_name,
     .. 생략 ...
    }  
```
- Service는 new_request 변수에 구조체 매핑작업은 Reqeusts에서 처리해야됨 이유는 도메인 특화된 작업입니다.

### 2.Domain Context (하위) 
각 도메인의 **단일 책임(CRUD)**만 수행.예: Requests, Approvals, Delegations
delegations Context모듈은  delegation에 특화된 로직만 구성되어 있음
예 : validate_delegator_overlap 메소드처럼 도메인 특화 메소드만 넣을것

### 3 Schema (최하위)
스키마 정의 및 간단한검증 예: Request, Approval, Delegation


호출 순서
Server -> Requests-> Request