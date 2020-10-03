## 호문쿨루스 Houmnculus
![](https://raw.githubusercontent.com/kimjoy2002/crawl/master/crawl-ref/source/rltiles/player/base/homunculus.png)
> The Homunculus are 'created beings'. From any origin, they all have bodies that
span between life and artificial construct.<br>
> 호문쿨루스는 생명을 모방하여 마법으로 '만들어진 존재'들이다. 그들의 몸은 진정한 생명과 인공적인 피조물 사이에 있다.

기본 능력치 | Str 9, Int 9, Dex 7
-- | --
레벨보너스 | 보통 HP, 10% 많은 MP, 경험치 -1<br /> 4레벨마다 지능 능력치 1 상승<br /> 레벨 당 마법 저항력 4 상승

전투기술 | 단검 | 장검 | 둔기 | 도끼 | 창 | 스태프 | 맨손 | 투척 | 슬링 | 활 | 쇠뇌
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
1 | -1 | -1 | -1 | -1 | -1 | -1 | -1 | -3 | -3 | -3 | -3


갑옷 | 회피 | 은신 | 방패 | 기도 | 발동
-- | -- | -- | -- | -- | --
-1 | -1 | -2 | -2 | 0 | 2


주문시전 | 파괴 | 주술 | 부여 | 소환 | 강령 | 전이 | 변이 | 화염 | 빙결 | 대기 | 대지 | 독
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0


- 기본 변이 & 특성
  - 마법을 사용할때마다 마력이 강해져 주문의 위력이 높아지는 대신, 점점 불안정해져 주문 시전 성공률이 낮아진다.
  - 근접 공격을 통해 **불안정함(unstable)** 수치를 1 만큼 방출할 수 있으며, 이때 미미한 원소 피해를 준다. 적응 또는 개화 선택 여부에 따라 방출 효과가 강화된다.
  - 돌연변이를 받는 대신 능력치가 감소된다.
  - 마법을 통해 인공적으로 만들어진 탓에, 자연스러운 생명체가 아니므로 진, 이레데렘눌, 페다스 마다쉬, 베오그, 트로그 신앙 불가.
  - 14레벨이 되면 적응 또는 개화를 선택할 수 있다.
  - ![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/abilities/blossom.png?raw=true)![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/player/base/homunculus_blossom.png?raw=true) **개화 Blossom** - **_마침내 진정한 생명으로 거듭난다._**
    - 단검~비무장+0, 기도술+1
    - 전투술과 주문시전술이 교차수련됨
    - 돌연변이를 정상적으로 적용받게 됨
    - 베오그, 트로그를 제외한 모든 신앙 제한이 없어짐
    - 근접 공격으로 불안정함을 줄일 때 주는 피해가 2배로 증가
    - 체력 재생 1
  - ![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/abilities/adaption.png?raw=true)![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/player/base/homunculus_blossom.png?raw=true) **적응 Adaption** - **_생명이기를 관두고 던전에 적응한다._**
    - 주문시전+3, 변이술-2, 기도술-2
    - 근접 공격으로 불안정함을 줄일 때 MP 1 회복
    - 마나 재생 2, 명석함 1
    - 피의 승화, 죽음의 문턱, 재생, 변신이 불가능해짐

- 기타
  - 마법을 사용하면 10턴간 unstable상태가 되며 스택이 1 올라감(최대5). 스택마다 스펠파워가 올라가고 성공율이 내려감
    - 스택당 와일드매직1변이의 66%정도임, 5스택이 되면 와일드 매직 3변이와 거의 흡사함
  - 근접 공격을 하면 unstable 스택을 1 줄이면서 적에게 추가데미지를 줌
    - 데미지는 2+2*((1d불안정스택)-1). 속성은 전기/얼음/물리(ac체크)/화염 피해중 하나 
    - 이 데미지는 개화를 선택하면 2배가 됨
    - 적응을 선택하면 데미지를 줄때 MP를 1회복함
