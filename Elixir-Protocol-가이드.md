
***
### Protocol이 뭔가요?
Protocol은 "서로 다른 struct가 같은 함수 호출에 대해 각자 다르게 동작하게 만드는 방법" 입니다.
Java의 interface, TypeScript의 interface와 유사한 개념입니다.

### 왜 쓰나요?
Protocol이 없는 경우, Show 모듈에 타입별 변환 함수가 계속 늘어납니다:
```
# ❌ Protocol 없이 — Show 모듈이 모든 타입의 내부 구조를 알아야 함
defp build_os_data(os),   do: %{name: os.os_type, badge: os.os_version, ...}
defp build_db_data(db),   do: %{name: db.db_name, badge: db.engine_version, ...}
defp build_was_data(was), do: %{name: was.was_name, badge: was.was_version, ...}
# 타입이 추가될 때마다 Show 모듈 수정 필요
```

Protocol을 쓰면, 각 스키마가 자기 자신을 어떻게 표현할지 스스로 알고 있으므로 Show 모듈은 타입을 몰라도 됩니다.
```
# ✅ Protocol 사용 — Show 모듈은 build_items/1 하나로 모든 타입 처리
defp build_items(instance) when is_struct(instance),
  do: [ResourceCardData.to_card_item(instance)]
defp build_items(instances) when is_list(instances),
  do: Enum.map(instances, &ResourceCardData.to_card_item/1)
```

### 구조 한눈에 보기
```
┌─────────────────────────────────────────────────┐
│  resource_card_data.ex (Protocol 정의)          │
│  "to_card_item/1 함수를 구현해라" 라는 계약      │
└────────────────────────────┬────────────────────┘
                             │ 각 스키마 모듈에서 구현 (defimpl)
                             │
    ┌────────────────────────┼──────────────────────────┐
    ▼                        ▼                          ▼
os_instance.ex           db_instance.ex         was_instance.ex               
(os_type,os_version)    (db_name,engine_ver)   (was_name, was_version)
```

***

## 코드 예시
### 1단계: Protocol 정의 (한 번만)
```
# lib/itsm/assets/resource_card_data.ex
defprotocol Itsm.Assets.ResourceCardData do
  @doc "인스턴스를 resource_card가 이해하는 %{name, badge, details} 형태로 변환"
  def to_card_item(instance)
end
```
### 2단계: 각 스키마에서 구현 (타입마다)
```
# os_instance.ex 모듈 end 바깥에 추가
defimpl Itsm.Assets.ResourceCardData, for: Itsm.OsInstances.OsInstance do
  def to_card_item(os) do
    %{
      name: os.os_type,
      badge: os.os_version,
      details: [
        {"IP Address", os.ip},
        {"CPU Core", "#{os.cpu_core} Cores"},
        {"Memory", "#{os.memory_gb} GB"}
      ]
    }
  end
end
```
### 3단계: 호출 (타입을 몰라도 됨)
```
# OsInstance를 넘기든, DbInstance를 넘기든 동일한 함수로 호출
ResourceCardData.to_card_item(any_instance)
# → %{name: "...", badge: "...", details: [...]}
```
Elixir이 런타임에 struct 타입을 보고 해당하는 defimpl을 자동으로 찾아 실행합니다.
Java에서 interface를 implements한 클래스의 메서드가 자동 호출되는 것과 같은 원리입니다.
***
