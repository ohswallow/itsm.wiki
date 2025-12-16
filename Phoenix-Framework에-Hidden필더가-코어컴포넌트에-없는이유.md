# Hidden Field 사용금지

** ITSM 프로젝트에서 hidden값은 socket.assings에 assings명령어로 데이터름 할당할것 **

### 1. Mass Assignment (대량 할당)
> 공격자가 hidden 필드에 isAdmin이나 role 같은 민감한 속성을 추가하면, 서버에서 이를 검증 없이 바인딩할 경우 권한 상승 등의 문제가 발생할 수 있습니다.
### 2. Parameter Tampering (파라미터 변조)
> 동일한 파라미터 이름을 여러 번 전송하여 서버의 파싱 로직을 혼란시키는 취약성입니다
### 3. Hidden Field Manipulation (hidden 필드 조작)
> Hidden 필드에 저장된 민감 정보(세션 ID, 사용자 ID 등)를 직접 조작하는 취약성입니다.
### 4. Insecure Direct Object Reference (IDOR) (기존의 연관관계 있는 키값조작)
> Hidden 필드에 있는 객체 참조(ID 등)를 변조하여 다른 사용자의 데이터에 접근하는 취약성입니다.

**10점 만점에  6.5~8.5 (High)  보안 취약성**
