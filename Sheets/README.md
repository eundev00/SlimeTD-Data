# 시트 편집 가이드

이 폴더가 기획 데이터의 원본이다. 서버와 클라이언트는 여기서 받아 쓰고, 각자 복사본을 고치지 않는다.

스테이지별 웨이브는 `Waves/` 폴더에 스테이지마다 파일 하나씩 둔다. 시트는 UTF-8(BOM) CSV, CRLF 줄바꿈이고 **1줄이 영문 열 이름**이다. 새 시트도 같은 형식으로 만든다.

클라이언트는 서버 연결 전까지 이 시트를 임시 ScriptableObject 에셋으로 옮겨 쓴다. 클라이언트 프로젝트에는 CSV 복사본도 임포트 메뉴도 없고, 클라이언트 저장소의 `sheets-to-so` 스킬이 시트를 읽어 에셋 값을 직접 고친다. 클라이언트에서 숫자를 인스펙터로 고치면 다음 반영 때 덮어써진다.

## 거리 단위

**모든 거리 값은 Unity 월드 단위이고, 1 = 그리드 한 칸이다** (클라이언트 `GridMapData.FixedCellSize = 1`, 서버 전투 코어 `Fixed.Unit` = 월드 1). 사거리(`Towers.attackRange`), 슬라임 반지름(`Slimes.radius`), 투사체 속도·판정 반지름(`TowerProjectiles`), 스킬 범위(`Splash`, `Cross` 등), 맵 파일(`Maps/*.json`)이 모두 이 단위다. 예) 사거리 2 = 두 칸, 반지름 0.5 = 반 칸.

- 프리팹에서 값을 옮길 때는 **월드 크기**로 잰다. 충돌체 값에 부모들의 크기 배율을 모두 곱한다 (예: 보스 모델을 2배로 키웠으면 충돌체 반지름도 2배)
- 맵 프리팹을 씬에서 키우거나 줄이지 않는다. 그리드는 한 칸 1로 고정이라 맵 모델만 커지면 보이는 칸과 판정 칸이 어긋난다
- **자릿수**: 거리 값은 소수 첫째 자리까지 (0.1 = 한 칸의 10%), 시간 값(초)은 소수 둘째 자리까지 쓴다. 서버는 1초를 30틱(1틱 = 0.033초)으로 계산하므로 시간을 첫째 자리로 자르면 최대 1.5틱까지 어긋난다

## ID 규칙

모든 데이터의 ID는 종류와 상관없이 겹치면 안 된다. 한 번 정한 ID는 바꾸지 않는다.

| 종류 | 규칙 |
|---|---|
| 등급 | 1~4 |
| 타워 | 101~ (3자리) |
| 스킬 | 타워ID×100+순번 (궁수 10101~, 일병 10301~). 추가는 그 타워의 다음 빈 번호 |
| 뽑기 팩 | 1001~ (4자리) |
| 프로필 이미지 | 2001~ (4자리, 뽑기 팩과 앞자리로 나눈다). 기본 이미지 2001. 클라이언트 그림은 `Art/UI/ProfileImage/ProfileImage_{ID}.png` (시트는 예정) |
| 스테이지 | 협동 11~19 (난이도 순서, `CoopStages.csv`), 싱글 21~ (맵마다 하나, 계속 늘어남, `SingleStages.csv`). 2026-11-27에 번호를 바꿨다 (그전에는 11 싱글 보통, 21 멀티 보통) |
| 슬라임 | 6자리. 일반 100001~, 보스 100101~ (등장 순서대로 번호를 붙인다) |
| 아이템 | 7자리. 재화 1000001~, 특정 헌터 카드 2000000+타워ID (예정, 궁수 101 → 2000101). 2026-11-24에 없앤 번호는 다시 쓰지 않는다: 1000005(경험치, 유저 레벨과 함께 삭제), 2100000~ 대역(헌터 카드 팩 아이템) |

`Enums.csv`의 `value`는 ID가 아니다. 이넘 안에서만 겹치지 않으면 된다.

## 열 용도

변환 도구는 열 용도에 따라 서버용과 클라이언트용 데이터를 나눠 내보낸다. **아래 표에 없는 열은 `both`**(서버와 클라이언트 모두 사용)다. 전투 결과에 영향을 주는 수치는 서버가 계산하므로 `both`다.

| 시트 | 열 | 용도 | 이유 |
|---|---|---|---|
| Grades | name | client | 화면 표시용 |
| Towers | name | client | 화면 표시용 |
| Skills | name | client | 화면 표시용 |
| Slimes | renderGroup | client | 렌더링 순서용 |
| CoopStages, SingleStages | name | client | 화면 표시용 |
| SingleStages | iconName, backgroundName, order | client | 로비 맵 아이콘·맵 배경 이미지 이름, 로비 표시 순서 |
| Enums | description | client | 설명용 |
| Items | name | client | 화면 표시용 |
| NewAccount | (전체) | server | 새 계정 생성은 서버만 한다 |

프리팹, 썸네일, 머티리얼 같은 Unity 에셋 연결은 시트에 넣지 않는다. 타워·슬라임 프리팹은 클라이언트가 `codeName`과 같은 이름의 프리팹을 로드하고, 썸네일 같은 나머지는 인스펙터에서 연결한다.

- 예외: 스테이지 아이콘·배경 이미지 이름은 시트에 둔다 (`SingleStages.csv`의 `iconName`, `backgroundName`, 2026-12-10)

## Enums.csv

이넘 정의. 이넘은 **코드가 값에 따라 다르게 동작하는 종류**이고, 새 값을 추가하면 서버·클라이언트 코드도 같이 바꿔야 한다. 행을 늘리는 목록(타워, 아이템, 재화, 스테이지 등)은 이넘이 아니라 시트(ID)로 둔다. 재화가 이넘이 아닌 이유도 같다 (`Items.csv`).

| 열 | 설명 |
|---|---|
| enumName | 이넘 이름 |
| name | 값 이름. **다른 시트의 선택지 열에는 이 이름을 적는다** |
| value | 정수 값. DB와 코드에 숫자로 저장되므로 **한 번 정하면 바꾸지 않는다**. 새 값은 맨 뒤 번호로 추가한다 |
| description | 설명 |

- 새 이넘은 1부터 시작하고 0은 "없음"으로 비워 둔다
- 클라이언트에 이미 있는 이넘(`SkillTrigger`, `SkillEffectType`, `VfxAnchor`, `SlimeVfxAnchor`, `SlimeRenderGroup`, `TowerAttackType`)은 에셋·프리팹에 숫자로 저장돼 있을 수 있어 **클라이언트 값(0부터)을 그대로** 쓴다

| 시트.열 | 이넘 |
|---|---|
| CoopStages.difficulty | Difficulty |
| (클라이언트 `StageData` 에셋) | GameMode (`Single` 1 / `Coop` 2. 시트가 모드별로 나뉘어 시트 열로는 쓰지 않는다) |
| Towers.attackType | TowerAttackType |
| Skills.trigger | SkillTrigger |
| SkillEffects.effectType | SkillEffectType |
| Slimes.kind | SlimeKind |
| Slimes.renderGroup | SlimeRenderGroup |
| Items.itemType | ItemType |
| Items.openMode | OpenMode |
| Items.scope | ItemScope |

## Grades.csv

| 열 | 설명 |
|---|---|
| gradeId | 등급 ID |
| name | 등급 이름. 헌터 상세 팝업의 등급 배지와 태그에 표시된다 |
| baseAttack | 기준 공격력 |
| attackGrowthRate | 레벨당 공격력 증가율(%) |
| gachaWeight | 뽑기 등급 가중치. 보유 헌터가 없는 등급은 빼고 남은 가중치끼리 비율을 다시 계산한다. 0이면 뽑기에서 나오지 않는다 (전설은 0: 다이아 구매·이벤트로만 얻는다) |
| sellItemId | 협동 전투에서 이 등급 헌터를 판매할 때 받는 전투 재화 (`Items.csv` itemId: `1000004` 골드, `1000003` 젤리). 비우면 판매할 수 없다 (신화 등) |
| sellAmount | 판매 보상 수량 (1 이상). sellItemId가 비면 비운다 |

- 판매 (협동만, 2026-12-01): 하위 등급(일반)은 골드, 희귀 이상은 젤리. 판매해도 소환 횟수(다음 소환 비용)는 줄지 않는다. 젤리는 전투 안 강화 재화이고 쓰는 곳은 추후 작업이다

## LevelUpCosts.csv

등급별 레벨업 비용. 한 행이 "그 등급의 한 레벨" 비용이다.

| 열 | 설명 |
|---|---|
| gradeId | 등급 ID |
| level | 올리기 전 레벨. 등급마다 1부터 14까지 빠짐없이 있어야 한다 (1이면 1 -> 2) |
| cards | 필요한 그 헌터의 카드 수. 0이면 카드 없이 코인만 쓴다 (전설은 뽑기에서 나오지 않으므로 0) |
| coin | 필요 코인 |

값은 클라이언트 저장소 `Doc/슬라임TD_메타재화밸런스.md` 6장(2026-11-24 확정)을 옮긴 것이다. 레벨 15가 최대이고, 최대 레벨 헌터 카드는 뽑기에서 코인으로 환급한다 (`HunterCardGachaSettings.maxLevelRefundCoin`).

## Towers.csv

| 열 | 설명 |
|---|---|
| towerId | 타워 ID (101~) |
| codeName | 영문 코드명. 에셋 이름 `TowerData_<코드명>`에 쓰인다 |
| name | 화면에 보이는 이름 |
| gradeId | 등급 ID |
| attackType | 공격 방식 `TowerAttackType`: `Melee`(근접) / `Projectile`(투사체) / `Beam`(즉시 타격 빔). `Projectile`이면 `TowerProjectiles.csv`에 행이 있어야 한다. 투사체가 어떻게 생겼는지(프리팹)는 클라이언트가 정한다 |
| enabled | 활성 (1/0) |
| attackRange | 사거리 |
| attackInterval | **공격 간격**(초, 공격속도 1 기준): 공격 시작부터 다음 공격 시작까지. 헌터의 공격 템포(DPS)는 이 값 하나로 정해진다 (2026-11-27 사용자 결정. 그전 `attackCooldown`은 모션이 끝난 뒤 흐르는 쿨다운이라 애니메이션이 길수록 손해였다). 실제 간격 = 값 ÷ 공격속도 |
| critChance | 치명타 확률(%) |
| critBonus | 치명타 보너스(%) |
| startUnlocked | 시작 해금 (1/0). 타워마다 지정한다. 비우면 잠금. **기본 정책: 일반·희귀·영웅·전설 헌터는 모두 1(레벨 1로 보유한 채 시작). 신화·각성은 0 (다이아 구매 또는 보상으로 획득)** |
| unlockDiamondPrice | 해금 다이아 가격 (0 = 구매 불가). 시작 해금(startUnlocked 1) 헌터는 0. 신화·각성 가격은 미정 |
| inGacha | 뽑기 대상 (1/0). 비우면 1. 뽑기에서는 해금(보유)한 헌터 카드만 나온다 (잠긴 헌터는 나오지 않는다) |
| attackHitDelay | 공격 시작부터 타격(투사체는 발사)까지 걸리는 시간(초, 공격속도 1 기준). **비우면 `GameConstants` `hunter.attackHitDelay`** |
| attackDuration | 공격 모션 전체 길이(초, 공격속도 1 기준). **연출용**이고 서버 판정에는 쓰지 않는다. 간격보다 길면 타격 뒤 남은 모션(후딜레이)을 다음 공격이 끊거나 클라이언트가 뒷부분만 빠르게 재생한다. **비우면 `GameConstants` `hunter.attackDuration`** |

**공격 시점은 시트가 기준이다** (2026-11-27 사용자 결정). 서버는 애니메이션을 돌리지 않으므로 이 값으로 판정한다 (협동). 공격 시작 → `attackHitDelay ÷ 공격속도` 뒤 타격(투사체는 발사) → 공격 시작부터 `attackInterval ÷ 공격속도` 뒤 다음 공격. **`attackHitDelay`는 `attackInterval`보다 짧아야 한다.** 클라이언트는 클립의 `OnAttackHit` 이벤트가 타격 시점에 오도록 재생 속도를 맞춘다 (재생 속도 = 클립 타격 시각 ÷ (`attackHitDelay` ÷ 공격속도)). 그래서 **애니메이션을 고쳐도 시트는 고치지 않는다.** 시트는 공격 템포를 밸런스로 바꿀 때만 고친다. 대부분의 헌터는 비워 기본값을 쓰고, 템포가 특별한 헌터만 값을 넣는다. 처음 값은 2026-11-27 클립에서 옮겼다 (궁수·레인저는 당기기 클립 81.25%에서 놓기로 넘어가 0.033초 뒤 타격, 기본값은 칼 계열 `Sword_Attack`, 모션 길이 1.07은 1로 맞췄다).

## TowerProjectiles.csv

투사체를 쓰는 타워(`attackType=Projectile`)만 한 행씩 둔다. 키는 `towerId`이고, 타워와 1:1이라 별도 ID가 없다. 투사체 관련 값이 늘어나면 `Towers.csv`가 아니라 여기에 열을 추가한다. 투사체는 발사 시점의 목표 위치로 직진하며 추적하지 않는다 (경로상 다른 슬라임과 부딪히면 그쪽을 맞힌다).

| 열 | 설명 |
|---|---|
| towerId | 타워 ID (`Towers.csv`) |
| speed | 비행 속도 (초당 거리) |
| hitRadius | 충돌 판정 **반지름**(월드 단위, 폭은 두 배). 투사체 기준점(루트 원점)이 날아간 경로에서 슬라임까지 거리 ≤ 이 값 + 슬라임 `radius`이면 맞는다. **투사체 프리팹은 앞 끝(화살촉 등)이 루트 원점에 오게 둔다** (기준점이 가운데면 몸에 반쯤 박힌 뒤 맞는다). 보이는 크기도 이 반지름에 맞춘다. 2026-11-27: 전부 0.1 (폭 0.2) |
| lifetime | 수명(초). 이 시간 안에 아무것도 못 맞히면 사라진다 |

- 값은 클라이언트 투사체 프리팹(`ArcherArrow`, `CrossbowBolt`, `GoodSlimeBall`)의 `Projectile` 컴포넌트에서 옮겼다. 모노리스(301)는 빔처럼 보이는 투사체이고 값은 착한 슬라임과 같다. 클라이언트는 이 시트 값을 `TowerData`로 받아 투사체에 적용하고, 프리팹은 모양만 정한다
- 빔 전용 값이 생기면 같은 방식으로 `TowerBeams.csv`를 만든다

## HunterCardGachaPacks.csv

| 열 | 설명 |
|---|---|
| packId | 팩 ID (1001~) |
| cardCount | 카드 장수 |
| price | 팩 티켓(`PackTicket`) 가격. 카드 1장 = 티켓 10 (1장 팩 10, 10장 팩 100) |
| guaranteeGradeId | 이 등급 이상 1장 보장 (0 = 보장 없음). 팩 안에 없으면 마지막 장을 이 등급 이상에서 다시 뽑는다 (그 등급 보유 헌터가 없으면 그대로) |

뽑기 규칙 (2026-11-24): 장마다 등급을 `Grades.gachaWeight`로 정하고, 그 등급의 보유(해금) 헌터 중 하나가 나온다. **천장과 잠긴 카드 규칙은 없다.**

## HunterCardGachaSettings.csv

`key,value` 두 열이다.

| key | 설명 |
|---|---|
| maxLevelRefundCoin | 최대 레벨 헌터의 카드가 나오면 대신 주는 코인 (장당) |

## Skills.csv

스킬이 언제, 얼마나 자주 발동하는지를 둔다. 스킬이 발동하면 대상에게 하는 일(능력)은 `SkillEffects.csv`에 있고, 스킬 하나에 능력이 여러 개일 수 있다 (2026-12-11, 그전에는 이 시트의 effectType·value·duration 열이 효과 하나였다). 서버와 같이 쓰는 값과 이름만 둔다. 화면에 보이는 이름·설명과 연출은 클라이언트의 스킬 연출 SO(`Assets/SODatas/SkillVisual/SkillVisual_{스킬ID}`)에 있다.

| 열 | 설명 |
|---|---|
| skillId | 스킬 ID |
| name | 작업자가 알아보는 이름 (화면 이름은 클라이언트 스킬 연출 SO) |
| towerId | 귀속된 타워 |
| unlockLevel | 해금 레벨 (비우면 1) |
| upgradeOf | 대체하는 스킬 ID. 업그레이드일 때만. 같은 타워의 더 낮은 해금 레벨 스킬이어야 한다 |
| trigger | 발동 시점: `Always` / `OnAttack` / `OnHit` (아래 "OnHit"). 다른 값이 있으면 서버가 시작하지 않는다 |
| chance | 발동 확률(%). 비우면 확률 판정 없음 |
| cooldown | 쿨타임(초). 비우면 없음 |
| attackHitDelay | 이 스킬이 발동한 공격의 타격 시점(초, 공격속도 1 기준). 전용 모션(스킬 연출 SO의 `animTrigger`)이 있는 스킬만. **비우면 그 타워의 값** (`Towers.csv`, 거기도 비면 기본값) |
| attackDuration | 이 스킬이 발동한 공격의 모션 길이(초). 비우면 그 타워의 값 |
| projectile | 이 스킬이 발동한 공격이 투사체로 날아가는가 (0/1, OnAttack만. 비우면 0). 1이면 헌터 투사체(`TowerProjectiles`, 없으면 에러)가 날아가 **도착할 때** 스킬 효과가 들어가고, 0이면 투사체 없이 타격 순간 바로 들어간다. 효과 종류와 상관없다. 투사체 모양은 클라이언트 스킬 연출 SO의 `projectile`이고, 1이면 채우고 0이면 비운다 |

스킬 발동과 치명타는 공격 시작 시점에 판정한다. 연출은 클립의 `OnAttackCast`(없으면 `OnAttackHit`)에서, 데미지는 `OnAttackHit`에서 들어간다.

스킬 아이콘은 시트에 적지 않는다. `Assets/Art/UI/SkillIcon/SkillIcon_{스킬ID}.png`(128x128)를 두고 스킬 아이콘 아틀라스로 묶어 로드한다. 스프라이트 이름은 파일 이름이고 코드에서는 `TowerSkillData.IconName`으로 얻는다.

## SkillEffects.csv

스킬의 능력. 한 줄이 능력 하나이고, 한 스킬의 능력은 `skillId`를 같이 쓴다 (능력은 따로 ID가 없다). Unreal GAS의 GameplayEffect에 해당한다 (클라이언트 Doc/슬라임TD_타워스킬설계.md "스킬 · 능력 · 연출").

| 열 | 설명 |
|---|---|
| skillId | 이 능력의 스킬 (`Skills.csv`) |
| effectType | 능력 종류 (아래) |
| value | 수치. `%`를 붙이면 퍼센트, 없으면 고정값 |
| duration | 지속 시간(초). 비우면 상시 |
| interval | `DamageOverTime`의 피해 간격(초). 다른 종류는 비운다 |

- `Skills.csv`의 스킬마다 능력이 한 줄 이상 있어야 하고, `Skills.csv`에 없는 skillId는 쓸 수 없다 (서버가 시작하지 않는다)
- 한 스킬에 같은 effectType을 두 번 쓸 수 없다. `Cross`와 `Splash`는 한 스킬에 같이 쓸 수 없다
- 업그레이드 스킬(`upgradeOf`)도 자기 능력 줄을 따로 갖는다 (하위 스킬 능력을 물려받지 않는다)

### effectType과 수치 해석

| effectType | 허용 단위 | 의미 |
|---|---|---|
| Attack | 고정 / 퍼센트 | 공격력 +N, 또는 레벨 반영 기본 공격력의 +N% |
| AttackSpeed | 퍼센트만 | 공격속도 +N% |
| CritChance | 고정만 | 치명타 확률 +N%p |
| CritBonus | 고정만 | 치명타 보너스 +N%p |
| MultiShot | 고정만 | **추가로** 쏘는 발수 (2연발이면 1) |
| DamageMultiplier | 퍼센트만 | 공격력의 **총** 배율 (300%는 3배). 발동 시 치명타 판정을 하지 않는다 |
| Pierce | 고정만 | **추가로** 관통하는 대상 수 (1이면 총 2마리). 맞은 모든 대상에게 같은 데미지 |
| Slow | 퍼센트만 | 적의 이동속도 N% 감소. `duration`(초) 필수. 1등급 타워는 최대 20%. **같은 스킬**은 헌터가 여러 마리여도 하나이고, 다시 걸리면 남은 시간만 처음으로 되돌린다. **다른 스킬**은 곱해서 쌓인다 (Doc/슬라임TD_타워스킬설계.md 5장). 상태 능력이다 (아래). duration초는 건 다음 틱부터 duration × 30틱 동안 적용된다 (감속 1초 = 30틱). 끝나는 틱에 같은 스킬이 다시 걸리면 풀리지 않고 이어진다. |
| Splash | 고정만 | 맞은 대상 중심 반경 N 안의 다른 슬라임에게 **같은 데미지**를 준다 (중심 대상 제외, 화살은 첫 타격 때 한 번만) |
| GoldGain | 고정만 | 골드 +N (인게임). `OnHit`이면 맞은 슬라임마다 확률을 굴려 터질 때마다 얻는다. `OnAttack`이면 공격 1회에 한 번, 처음 맞힐 때 얻는다 (맞히지 못하면 없음) |
| Stun | 고정만 | 적을 `duration`(초) 동안 기절시킨다. **value는 쓰지 않는다.** 비우지 않고 1을 넣어 둔다. 같은 스킬은 남은 시간과 비교해 긴 쪽. 상태 능력이다 (아래). duration초는 건 다음 틱부터 duration × 30틱 동안 적용된다 (감속 1초 = 30틱). 끝나는 틱에 같은 스킬이 다시 걸리면 풀리지 않고 이어진다. |
| Cross | 고정만 | 맞은 대상과, 그 위치에서 앞뒤좌우 N칸(한 칸 = 1) 안의 슬라임에게 **같은 데미지**를 준다 (십자 모양) |
| DamageOverTime | 고정만 | 지속 피해. `interval`초마다 피해 N을 `duration`초 동안 준다 (예: duration 3, interval 1 → 3번). `duration`·`interval` 필수, interval ≤ duration. 치명타가 없고 헌터 레벨과 무관하다. 첫 피해는 건 뒤 interval초. **같은 스킬**은 헌터가 여러 마리여도 하나이고 다시 걸리면 남은 시간만 처음으로 되돌린다. **다른 스킬**은 따로 쌓인다. 처치는 마지막에 건 헌터. 상태 능력이다 (아래). duration초는 건 다음 틱부터 duration × 30틱 동안 적용된다 (감속 1초 = 30틱). 끝나는 틱에 같은 스킬이 다시 걸리면 풀리지 않고 이어진다. |
| BossPriority | 고정만 | 보스 우선 공격. 타겟을 고를 때 사거리 안에 보스(`Slimes.kind=Boss`)가 있으면 보스를 고르고, 없으면 원래 규칙대로 고른다. `Always`만 쓴다. **value는 쓰지 않는다.** 비우지 않고 1을 넣어 둔다 |

**상태 능력**은 Slow, Stun, DamageOverTime이다. 맞은 슬라임에 상태를 건다.

**공격 1회에 OnAttack 스킬은 하나만 발동한다.** 해금 레벨이 높은 스킬부터(같으면 skillId가 큰 것부터) 확률을 굴리고, 하나가 터지면 나머지는 굴리지 않는다(쿨타임도 쓰지 않는다). **스킬이 발동한 공격은 종류와 상관없이(GoldGain, Stun 포함) 치명타 판정을 하지 않는다.** 그 공격의 화살 전부가 치명타 없이 같은 데미지가 된다. Always 패시브는 해당하지 않는다. chance와 cooldown은 함께 쓸 수 있고, 쿨타임은 공격속도와 무관하게 발동했을 때부터 흐른다.

**OnHit(타격 시)** 스킬은 공격에 맞은 슬라임마다 확률과 쿨타임을 굴린다. 여러 마리를 맞히면(쌍발·관통·광역·십자) 맞은 수만큼 굴리고, 헌터의 OnHit 스킬마다 따로 굴린다. OnAttack 스킬·치명타와 따로 굴리므로 OnHit 스킬이 터진 공격도 치명타가 날 수 있다. 지속 피해는 공격이 아니라 굴리지 않는다. 터지면 골드를 주고 상태를 건다. **OnHit 스킬은 GoldGain과 상태 능력만 쓸 수 있고**, `attackHitDelay`·`attackDuration`·`projectile`은 비운다 (어기면 서버가 시작하지 않는다).

**스킬이 발동한 공격은 그 스킬의 능력만 적용한다.**
- 능력이 **모두 상태 능력**이면 피해를 주지 않고 타겟에 상태만 건다 (`projectile`이 1이면 투사체가 도착할 때)
- 상태가 아닌 능력이 있으면 피해를 준다 (DamageMultiplier면 그 배율, Splash·Cross면 그 범위). 그리고 맞은 슬라임 모두에 그 스킬의 상태를 건다 (예: DamageMultiplier 200% + Stun 1초 = 2배 피해 후 기절)
- **상시(Always) 스킬의 상태 능력은 패시브다.** 스킬이 발동하지 않은 공격이 맞힐 때마다 그 상태를 건다 (관통으로 맞은 슬라임 포함). 스킬이 발동한 공격에는 걸지 않는다

스킬이 발동하지 않은 공격은 헌터 `attackType`을 따른다 (`Projectile`이면 투사체, 아니면 바로).

허용되지 않는 단위를 쓰거나 해석할 수 없는 값이 있는 행은 클라이언트에 반영하지 않고 보고한다.

## Slimes.csv

클라이언트는 행마다 `SlimeData_<codeName>` 에셋으로 옮겨 쓴다.

| 열 | 설명 |
|---|---|
| slimeId | 슬라임 ID (6자리) |
| codeName | 영문 코드명. 클라이언트 슬라임 프리팹 이름(`Slime_01`, `Boss_01`)과 같고, 클라이언트는 이 이름으로 프리팹을 로드한다 |
| kind | `Normal` / `Boss` |
| baseHealth | 일반: 웨이브 성장률 적용 전 기본 HP / 보스: 이 값 그대로 |
| baseSpeed | 이동 속도 |
| lifeCost | 경로 끝 도달 시 차감 라이프 |
| goldReward | 처치 골드 (인게임) |
| instantGameOver | 보스만. 1이면 경로 끝 도달 시 즉시 게임오버, 0이면 `lifeCost`만큼 차감. 일반은 비운다. **지금은 모든 보스가 0(라이프 10 차감)**이다 |
| renderGroup | 렌더링 버킷 `Normal` / `Boss` |
| radius | 몸 반지름(월드 단위, 1 = 한 칸). 서버가 사거리 판정(헌터 칸 중심과 슬라임 중심 거리 ≤ 사거리 + 반지름)과 투사체 맞음 판정에 쓴다. **슬라임 프리팹 충돌체의 월드 크기를 옮긴다** (충돌체 반지름 × 부모 배율). 2026-11-27 값 (소수 첫째 자리로 반올림): 일반 0.3 (충돌체 0.2637), 보스 1·4는 모델 1.5배라 0.4 (0.396), 보스 2·3·5는 2배라 0.5 (0.527). 프리팹 충돌체나 모델 배율을 바꾸면 이 값도 고친다 |

## CoopStages.csv, SingleStages.csv

스테이지 = 플레이어가 고르는 게임 하나. 모드마다 시트가 따로다 (2026-11-27 사용자 결정, 그전에는 `Stages.csv` 하나였다). 웨이브는 `Waves/<codeName>.csv`에 있다.

- **협동** (`CoopStages.csv`, 11~19): 메인 모드. 두 사람이 맵 하나를 같이 막는다. 난이도(보통·어려움·지옥…)를 골라 들어가고, 난이도 하나가 스테이지 하나다. 이름은 `Coop` + 난이도 (`CoopNormal`). 맵 입구가 여럿이면 무리마다 슬라임을 입구에 번갈아 내보내 입구마다 같은 수가 나온다 (협동 보통은 싱글 웨이브를 복사해 시작했다)
- **싱글** (`SingleStages.csv`, 21~): 탐험(가제). 맵마다 스테이지 하나이고, 맵 자체가 난이도다. 이름은 `Single` + 맵 (`SingleForest01`). 번호는 `order` 순서와 맞추고 mapKey(`Map_Forest01`)·iconName·backgroundName도 같은 번호를 쓴다. 탐험 이름이 확정되면 접두어를 바꾼다
- 스테이지 이름(codeName)에 번호를 넣지 않는다 (번호는 `stageId` 열에만)

두 시트의 공통 열:

| 열 | 설명 |
|---|---|
| stageId | 스테이지 ID (ID 규칙 참고. 협동 11~19, 싱글 21~) |
| codeName | 영문 코드명. 웨이브 파일 이름이 된다 (`CoopNormal` → `Waves/CoopNormal.csv`). 클라이언트 스테이지 에셋은 `Stage_<codeName>` |
| difficulty | **협동만.** `Difficulty` (`Normal` / `Hard` / `Hell`) |
| name | 화면에 보이는 이름 |
| enabled | 1/0. 0이면 고를 수 없다 |
| spawnInterval | 한 무리 안에서 슬라임이 나오는 간격(초) |
| interWaveDelay | 웨이브 사이 기본 대기(초) |
| normalHpGrowth | 웨이브당 HP 증가율(복리, 0.06 = 6%). 일반 슬라임에만 적용 |
| mapKey | 맵 이름. 클라이언트는 같은 이름의 맵 프리팹(`Assets/Prefabs/Game/Map/<mapKey>.prefab`)을 로드한다. 서버는 데이터 저장소 `Maps/<mapKey>.json`을 읽는다 |

시작 라이프·시작 골드는 스테이지 시트가 아니라 `GameConstants.csv`(`battle.startingLife`, `battle.startingGold`)에 있다. 모든 스테이지가 같은 값을 쓴다 (2026-12-10).

`SingleStages.csv`에만 있는 열 (클라이언트 전용, 서버는 읽지 않는다):

| 열 | 설명 |
|---|---|
| iconName | 로비에 표시할 맵 아이콘 이미지 이름 (예: `StageIcon_SingleForest01`) |
| backgroundName | 맵 배경 이미지 이름 (예: `StageBg_SingleForest01`) |
| order | 로비에 보이는 순서 (작을수록 먼저, 1부터) |

## StageRewards.csv

스테이지를 한 판 끝낼 때 계정에 주는 보상. 싱글은 서버가 전투 결과를 확인(검증 일치)했을 때만, 협동은 끝날 때 전투에 남아 있던 사람(나갔거나 끊긴 사람 제외)에게 준다. 규칙은 싱글·협동 같다. 한 스테이지에 여러 줄을 둘 수 있다. 줄이 없는 스테이지는 보상이 없다

| 열 | 설명 |
|---|---|
| stageId | `CoopStages.csv` 또는 `SingleStages.csv`의 stageId |
| rewardType | `Clear`: 클리어 보상 (실패하면 줄여서 준다) / `FirstClear`: 그 스테이지를 처음 클리어할 때 한 번 |
| itemId | `Items.csv` itemId. 계정 재화(`scope=Account`, `itemType=Currency`)만 |
| amount | 지급 수량 (1 이상) |

- 클리어(마지막 웨이브까지 다 막음): `Clear` 보상 전부. 처음이면 `FirstClear` 보상도
- 실패: `Clear` 보상 × (통과 구간 ÷ 전체 구간) × `GameConstants.reward.failRate`, 버림. 통과 구간 = 도달 웨이브 ÷ `reward.segmentWaves`, 전체 구간 = 최종 웨이브 ÷ `reward.segmentWaves` (둘 다 버림). 첫 구간을 못 넘기면 보상이 없다
- 예) 싱글 숲 1(50웨이브, 10웨이브 구간) 30웨이브 실패 → 3/5 × 0.5 = 0.3 → 팩 티켓 117, 코인 210
지금 값 (2026-11-24, `Doc/슬라임TD_메타재화밸런스.md` 5장): 싱글 숲 1(21, 옛 싱글 보통) 클리어 = 팩 티켓 390, 코인 700 / 최초 클리어 = 다이아 10. 문서의 경험치 보상과 유저 레벨은 뚜렷한 보상이 없어 넣지 않았다 (2026-11-24 사용자 결정)

## Waves/<codeName>.csv

한 스테이지의 웨이브. 파일 하나가 스테이지 하나이고, 파일 이름이 스테이지 시트의 `codeName`이다. **한 행이 한 웨이브에 나오는 몬스터 한 무리**다.

| 열 | 설명 |
|---|---|
| wave | 웨이브 번호. 1부터 빠짐없이 이어진다. 마지막 번호가 그 스테이지의 최종 웨이브다 (스테이지마다 다를 수 있다) |
| order | 웨이브 안에서 나오는 순서. 웨이브마다 1부터 빠짐없이 |
| slimeId | 나오는 슬라임 (`Slimes.csv`) |
| count | 마릿수 |
| delay | 이 무리가 나오기 전 추가 대기(초). 비우면 0 |

- 진행: 웨이브 시작 → 무리를 `order` 순서대로 내보낸다 (무리 앞에 `delay`, 무리 안 슬라임은 `spawnInterval` 간격) → 다 나오면 `interWaveDelay` 후 다음 웨이브. 이전 웨이브 슬라임이 남아 있어도 넘어가고, 마지막 웨이브만 슬라임이 모두 처리돼야 클리어다
- 보스(`kind=Boss`)가 있는 웨이브가 보스 웨이브다. 따로 표시하지 않는다. 보스 웨이브도 일반 슬라임이 먼저 나오고, 보스 무리의 `delay`만큼 기다린 뒤 보스가 나온다
- HP: 일반 = `baseHealth × (1 + normalHpGrowth)^(웨이브 - 1)`, 보스 = `baseHealth`
- `SingleForest01`(옛 `SingleNormal`)은 10웨이브 구간 5개다. `CoopNormal`은 이걸 복사해 시작했다. 구간마다 웨이브 1~10에 그 구간의 일반 슬라임이 나오고, 10번째 웨이브는 일반 슬라임 뒤에 보스가 추가 대기(1·2구간 0.5초, 3~5구간 1초) 후 나온다. 슬라임 종류, 마릿수, 대기는 처음에 클라이언트 `WaveEasyTable` 에셋 값을 옮겨 만들었다. 클라이언트는 이 시트를 `StageData` 에셋으로 옮겨 그대로 쓴다
- 이벤트가 생기면 열을 추가하거나 짝 파일(`Waves/<codeName>.Events.csv`)을 둔다

## Items.csv

게임 안에서 주고받는 모든 것(지금은 재화)의 목록이다. 보상, 우편, 상점, 새 계정 지급은 모두 `itemId + 수량`으로 표현한다. 아이템 테이블은 "무엇이 있는가"만 정의하고, 내용물이나 효과는 종류별 시트가 정한다. 헌터 카드 팩은 아이템이 아니다: 상점에서 팩 티켓(`PackTicket`)으로 바로 연다 (`HunterCardGachaPacks.csv`). 팩을 보상으로 주고 싶으면 팩 티켓을 준다.

| 열 | 설명 |
|---|---|
| itemId | 아이템 ID (7자리, 대역은 ID 규칙 참고) |
| codeName | 영문 코드명. 클라이언트 아이콘·표시 연결 키. 재화는 클라이언트 `CurrencyType`과 같은 이름이다. 메타 재화는 `Coin`(헌터 레벨업, 상점), `Diamond`(전설 헌터 구매, 충전 등), `PackTicket`(헌터 카드 팩), `Energy`(스테이지 입장, 시간 회복), 인게임 재화는 `Gold`(소환), `Jelly`(강화, 지급처는 추후 작업)다. 서버는 재화를 이 codeName으로 찾는다 |
| name | 화면에 보이는 이름 |
| itemType | `Currency`(재화). 예정: `HunterCard`(특정 헌터 카드) |
| targetId | 연결 대상. 지금 쓰는 아이템은 없다 (예정: `HunterCard`는 타워 ID) |
| openMode | `OnAcquire`: 인벤토리에 들어오는 순간(우편 받기 등) 판정해서 결과로 바꿔 지급한다. 비우면 그대로 보관 |
| scope | 보관 위치. `Account`: 계정에 저장 / `Battle`: 스테이지 안에서만 쓰고 사라짐. `OnAcquire` 아이템은 보관되지 않으므로 비운다 |

- **특정 헌터 카드**(`HunterCard`, 예: 궁수 카드)는 예정이다. 추가할 때 ID는 2000000+타워ID, `targetId`는 타워 ID로 한다

## NewAccount.csv

새 계정을 만들 때 지급하는 아이템. 한 행이 한 아이템이다.

| 열 | 설명 |
|---|---|
| itemId | `Items.csv`의 아이템 ID. `scope`가 `Account`인 아이템만 쓸 수 있다 |
| amount | 지급 수량 |

코인·다이아 10000은 개발용 임시 값이다. 에너지는 최대치(30)로 시작하고, 팩 티켓은 0으로 시작한다. **헌터 카드(레벨업 재료)는 0장으로 시작한다.** 헌터 보유 여부는 이 시트가 아니라 `Towers.csv`의 `startUnlocked`가 정한다. 클라이언트 `GameConfig`의 헌터별 시작 카드 100장은 레벨업 테스트용 임시 값이라 이 시트에 넣지 않는다.

## GameConstants.csv

게임 전역 상수. 행이 하나뿐인 값은 모두 여기에 둔다 (인게임 전투 규칙과 계정 성장 규칙). `key,value` 두 열이다. 값이 늘면 키에 묶음 접두어(`summon.` 등)를 붙인다. 처음 값은 클라이언트 `GameConfig` 에셋에서 옮겼다 (에셋에 저장되지 않은 값은 코드 기본값을 옮겼다). 시작 라이프·시작 골드도 모든 스테이지가 같은 값이라 여기에 둔다 (2026-12-10, 그전에는 스테이지 시트 열이었다). 스테이지마다 달라지는 값만 스테이지 시트(`CoopStages.csv`, `SingleStages.csv`)에 둔다. 디버그용 값(`ignoreGoldCost`, `autoStartWave`, `testTower`, `debugTowerLevel`)은 클라이언트 개발 설정이라 넣지 않는다.

| key | 설명 |
|---|---|
| summonBaseCost | 소환 비용 기본값. 비용 = 기본 + 증가 × 소환 횟수 |
| summonCostIncrease | 소환 1회당 비용 증가 |
| summonGradeId | 소환 등급 |
| slowMinSpeedRatio | 감속 하한. 기본 속도의 이 비율 밑으로 내려가지 않는다 |
| bossSlowScale | 보스에게 걸리는 감속 비율 |
| battle.startingLife | 시작 라이프 (1 이상, 모든 스테이지 공통. 협동은 둘이 같이 쓴다) |
| battle.startingGold | 시작 골드 (인게임, 0 이상, 모든 스테이지 공통. 협동은 자리마다 따로 받는다) |
| hunter.attackHitDelay | 헌터 공격 타격 시점 기본값(초, 공격속도 1 기준). `Towers.csv`에서 비운 헌터가 쓴다 |
| hunter.attackDuration | 헌터 공격 모션 길이 기본값(초, 공격속도 1 기준, 연출용) |
| hunter.spawnAttackDelay | 소환·합성으로 헌터가 생긴 뒤 첫 공격을 시작할 수 있을 때까지 기다리는 시간(초). **모든 헌터 같은 값** (2026-11-23 결정, 2026-11-27 1초로 정함). 공격속도와 무관하다. 클라이언트는 이 시간 동안 등장 모션을 보여주고 공격하지 않는다 (그전에는 등장 모션 구조 때문에 궁수·석궁·칼 계열은 약 1.05초, 모노리스·착한 슬라임은 0초였다) |
| energy.max | 에너지 시간 회복 최대치. 보상·이벤트로는 넘겨 가질 수 있다 |
| energy.costPerBattle | 스테이지 1판 에너지 (싱글 시작 요청 때 쓴다. 모자라면 시작할 수 없다) |
| energy.recoverMinutes | 에너지 1 회복에 걸리는 분 (최대치까지) |
| reward.segmentWaves | 결과 보상 구간 크기(웨이브). 통과 구간 = 도달 웨이브 ÷ 이 값 (버림) |
| reward.failRate | 실패 보상 비율. 실패 보상 = 클리어 보상 × (통과 구간 ÷ 전체 구간) × 이 값 (버림) |
| nickname.changeDiamond | 닉네임 변경 비용(다이아). 첫 변경은 무료이고 두 번째부터 이 값 (2026-12-01 기획). 기본 닉네임은 "익명의헌터"(중복 허용, 바꿀 닉네임으로는 못 씀) |

에너지·보상 값은 클라이언트 저장소 `Doc/슬라임TD_메타재화밸런스.md`(2026-11-24 확정)를 옮긴 것이다. 문서의 유저 레벨·경험치는 넣지 않았다.
