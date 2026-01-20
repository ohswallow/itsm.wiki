### 1.Workflow Context (상위)    
여러 도메인을 엮어 비즈니스 시나리오를 완성함.예: Service
예) Multi 사용하는 비즈니스 시나리오 
절대 절대 각 도메인의 특화되는 일을 하지말것

### 2.Domain Context (하위) 
각 도메인의 **단일 책임(CRUD)**만 수행.예: Requests, Approvals, Delegations<br>
delegations Context모듈은  delegation에 특화된 로직만 구성되어 있음<br>
예 : Requests는 request만 수정 입력하는 기능만 있어야함, 다른 Approvals를 입력하거나 수정하는 로직은 없어야합니다~<br>
예 : validate_delegator_overlap 메소드처럼 도메인 특화 메소드만 넣을것<br>

### 3 Schema (최하위)
스키마 정의 및 간단한검증 예: Request, Approval, Delegation


호출 순서
Server -> Requests-> Request