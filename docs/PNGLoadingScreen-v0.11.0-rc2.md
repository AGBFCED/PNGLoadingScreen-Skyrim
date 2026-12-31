# PNG Loading Screen for Skyrim v0.11.0-rc2

**번호를 붙인 PNG나 GIF를 넣으면 빠진 번호가 `Tooltips.xml`에 자동 등록됩니다.** 기존 이미지별 설정은 그대로 유지합니다.

[설치 및 설정 안내](https://github.com/AGBFCED/PNGLoadingScreen-Skyrim/blob/v0.11.0-rc2/README.md) · [전체 기획서](https://github.com/AGBFCED/PNGLoadingScreen-Skyrim/blob/v0.11.0-rc2/docs/PROJECT-PLAN.ko.md)

## 사용 방법

1. `Data\SKSE\Plugins\PNGLoadingScreen\Images`에 `008.gif`처럼 번호를 붙인 파일을 넣으세요. PNG와 GIF가 `001`~`1000`을 공유합니다.
2. 모드가 활성화된 상태로 게임을 시작하면 이미지 목록과 XML을 비교합니다. 이 단계는 SKSE Menu Framework 없이도 동작합니다.
3. 008번이 등록되지 않았다면 아래 항목을 자동으로 추가합니다. 빈 문구는 게임 기본 설명을 유지합니다.

```xml
<Image id="008">
  <Tip></Tip>
</Image>
```

SKSE Menu Framework 3의 **PNG Loading Screen → XML 이미지 편집**에서 번호를 선택하고 문구, 확률, 배치, GIF 속도를 바꾼 뒤 **XML 저장**을 누르세요. 파일을 직접 편집할 때도 이미 등록된 번호의 내용을 수정하세요.

## 언제 자동으로 등록되나요?

- 게임 시작, XML 이미지 편집 페이지 열기, **다시 읽기** 때 검색합니다. 페이지가 열려 있고 저장하지 않은 변경이 없으면 약 3초마다 이미지 목록의 변화를 확인합니다.
- 일반 플레이 중에는 주기적으로 폴더를 검사하지 않습니다. MO2의 가상 폴더에 새 파일이 반영되지 않으면 게임을 재시작하세요.
- 인식한 파일이 있고 XML이 없으면 새로 만듭니다. 누락된 번호가 없으면 XML과 백업을 다시 쓰지 않습니다.

## 기존 설정 보호

기존 문구와 주석, 위치, 확률, GIF 속도는 유지합니다. 그림을 삭제해도 설정은 남아 있으므로 같은 번호를 다시 쓰면 이전 설정을 따릅니다. 기존 파일을 바꾸기 전에 `Tooltips.xml.bak`을 만듭니다. XML 문법 오류, 중복 번호, 저장 중 외부 변경 또는 쓰기 오류가 있으면 자동 등록을 중단합니다.

## 설치 파일

| 대상 | 파일 |
| --- | --- |
| 기존 사용자 | `PNGLoadingScreen-Steam-1.5.97-1.6.1170-v0.11.0-rc2-Update.zip` |
| 처음 설치하는 사용자 | `PNGLoadingScreen-Steam-1.5.97-1.6.1170-v0.11.0-rc2.zip` |

Steam Skyrim 1.5.97 및 1.6.1170용 공개 테스트판입니다. 게임 버전에 맞는 SKSE가 필요합니다. 기존 사용자는 DLL만 들어 있는 업데이트 ZIP을 MO2에서 별도 모드로 설치하고 원래 모드 아래에 두세요. 이미지 파일은 직접 준비하세요.

## 검증 범위

1,000개 일괄 등록, 중복 방지, XML 생성과 백업, 한글·주석 보존, 외부 변경 및 저장 오류 처리, 편집 중 자동 갱신 보류를 자동화 테스트로 확인했습니다. 실제 게임에서의 장시간 안정성과 MO2 환경별 실시간 파일 감지는 추가 확인이 필요합니다.
