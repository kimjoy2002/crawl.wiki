[기반 소스](https://github.com/FlowingWriter/addedcrawl/commit/cad2d11b0c9f3892b5025adf41b7e8bce4b53a32) - [설명](https://namu.wiki/w/%EB%84%88%EB%A8%B8%EC%9D%98%20%EA%B5%B0%EB%8B%A8)

## **너머의 군단 Legion from beyond**

|![](https://github.com/youredoomed/the_legion_from_beyond/blob/2ac6ef7faabeec0dae69b2040e82810f8e8386c3/crawl-ref/source/rltiles/dngn/altars/legion.png?raw=true)|
|:-:|
|고삐 풀린 무한한 군세, **너머의 군단**|
|**중립, 소환술 기반**|

> _"Lead the Legion, our leader!"<br>_
> _"군단을 이끄소서, 우리의 지도자시여!"_

> The Legion from beyond is a collection of unbridled forces that consist of
innumerable beasts, spirits, demons, and monsters, exist at the boundary
betwixt other planes. The minions of the Legion have no free will, and are
faithful to only one purpose - instinct to follow the will of the leader.
Summoners who want to control unbridled forces of the Legion contacts them,
they will obey any orders. It would be, if only the Legion were summoned,
and only the Legion would be awarded the pact to lead.<br>
> 너머의 군단은 차원들의 경계에 존재하는 무수한 수의 짐승, 정령, 악마, 그리고 괴물들로 이루어진 고삐 풀린 군세이다. 이들에게서 자유의지를 찾아볼 순 없지만, 이들은 단 하나의 목적에 충실하다; 지도자의 의지에 복종하려는 본능이 그것이다. 고삐 풀린 군세를 이 세상에 풀어놓으려는 자에게, 군단은 오직 군단만을 이끌겠다는 계약 아래 어떤 명령에도 복종할 것이다.
<br>

## 권능
> Pactmakers who make a pact to lead the Legion, will learn how to summon minions
of the Legion from beyond. Those minions look no different from common summoner's,
but they're hard to abjured and obey to any order, sended by thought instantly, can
overwhelm their minds to hold their position until they die. Powerful leaders of the
Legion, can force their minions into the battle-trans when they slay enemies. Under
the control of the most dominant leader, minions of the Legion can sustain themselves
from death briefly.<br>
> 군단을 이끌기로 계약한 자는 너머로부터 군단의 소환수들을 불러내는 법을 배우게 될 것이다. 군단의 소환수들은 평범한 소환사의 것과 다를 바 없어 보이지만, 송환시키기 어려우며 생각만으로 즉시 명령할 수 있다는 차이점이 있다. 이를 이용하여 소환수의 정신을 완전히 압도하면, 지금 있는 자리를 죽을 때 까지 지키라는 명령할 수 있다. 군단의 강력한 지도자들은 소환수들이 적을 쓰러뜨렸을 때 무아지경에 빠지도록 강제할 수도 있다. 그리고 가장 지배적인 지도자 휘하의 군단은 아주 짧은 시간 동안 그들 스스로를 죽음으로부터 지탱할 수 있다.

* 너머의 군단의 신앙은 **적 살해**을 통해 얻을 수 있습니다.

### 0성: 계약한 자(Pactmaker)
* **송환술 저항**: 패시브. 적이 시전한 송환술의 위력을 **(3 + 소환술)/3**만큼 **나눕니다.**
  * 소환술 27레벨에서 송환술의 위력/10이 되어 송환술의 효과를 90%만큼 경감하게 됩니다.<br>
* **즉시 명령**: 패시브. 아군에게 **t**키 입력으로(t-a. t-p, t-s, t-f, t-g 등) 명령을 내릴 때 **턴을 소모하지 않습니다.**

<br>

### 1성: 무리를 이끄는 자(Pack-bringer)
![](https://github.com/youredoomed/the_legion_from_beyond/blob/2ac6ef7faabeec0dae69b2040e82810f8e8386c3/crawl-ref/source/rltiles/gui/invocations/legion_positioning.png?raw=true) **위치 지정(Poition summonr)**: 소모값 없음, **턴 소모 없음**, 우호적인 소환수에게만 사용 가능.
<br>
시야 안의 소환수 하나에게 **현재 위치를 벗어나지 않도록** 명령합니다. 이미 명령받은 대상에게 사용하면 **다시 움직일 수 있게** 허락합니다.
* **매혹된 악마**는 매혹이 풀리면 위치 지정의 효과도 풀립니다.
* 촉수형 몹에게는 사용할 수 없습니다.

### 2성: 주동자(Ringleader)
없음.

<br>

### 3성: 두목(Chieftain)
* **고무**: 패시브. 우호적인 소환수가 적을 살해할 때마다 고무(Inspired)될 확률이 생깁니다. 고무된 대상은 소환이 끝날 때 까지 **영구적인 버프**를 받습니다.
  * 대상이 자연적인 능력/권능/주문을 쓸 수 있다면 해당 능력의 위력이 원래 HD보다 **+5**만큼 증가합니다. 그외의 대상은 **힘**(Might) 효과를 받습니다.
  * 고무될 확률은 소환술 레벨에 비례하지만, **최소 10%** 확률이 보장됩니다. 소환술 3레벨 이상부터 **((소환술/3)+1)x5**만큼, **최대 45%** 확률로 고무됩니다.

<br>

### 4성: 거물(Magnate)
없음.

<br>

### 5성: 군주(Monarch)
![](https://github.com/youredoomed/the_legion_from_beyond/blob/2ac6ef7faabeec0dae69b2040e82810f8e8386c3/crawl-ref/source/rltiles/gui/invocations/legion_immortal.png?raw=true) **불멸의 군단 Immortal Legion:** 4 신앙, 4MP, 소환술 기반, 우호적인 소환수에게만 사용 가능.<br>
시야 안의 소환수 하나의 HP를 1로 만드는 대신, **최소 3턴 ~ (소환술+1)/3**턴 동안 **죽음의 문턱**(Death's Door) 효과를 부여하여 모든 피해를 무시하게 만듭니다. 죽음의 문턱 효과가 끝날 때까지는 소환수의 소환 지속시간이 연장됩니다.
* **매혹된 악마**에게 사용해도 죽음의 문턱 효과가 끝날 때까지는 매혹이 연장됩니다.
* 연장된 소환 지속시간도 송환술의 영향을 받으므로, 죽음의 문턱이 끝나기 전에 송환당할 수 있습니다.
* 촉수형 몹에게는 사용할 수 없습니다.

<br>

### 6성: 너머의 지배자(Sovereign of beyond)
없음.

<br>

## 징벌
> _"Reflect on yourself!"<br>_
> _"너 스스로를 반성해보거라!"_

> Imus Thea will punish its old followers from countless parallel realms.
The betrayer of mirror-god will be encountered with their self from mirror,
with same equipment and spells as them, and will be nailed to the point
where they couldn't run away by overlapping the world around them.<br>
> 이머스 테하는 감히 무수한 거울 속의 평행 세계를 저버린 옛 추종자를 징벌할 것이다. 거울의 신을 배신한 자들은 자신과 똑같은 장비와 주문을 지닌 채 거울로부터 나타난 자기자신을 마주치게 된다. 또한, 이머스 테하는 그들 주변의 세계를 겹쳐 그들이 공간이동으로 도망칠 수 없도록 못박아둘 것이다.

* 플레이어의 레벨에 비례하여 -Tele 효과. 최소 50턴에서 최대 200턴.
* 플레이어와 동일한 레벨, 장비, 주문을 지닌 거울상이 생성됩니다.


신앙 획득: 적 살해
신앙 감소: 왈도/트로그처럼 살해 기반 신앙과 동일한 속도로 감소
신앙 제한: summoning 학파 들어간 주문 제외한 다른 수단으로 아군 보유 불가능. 김치죽에 추가된 캐러밴은 아직 해당사항 없음.

권능:
0성 - 소환술 스킬 비례해서 업져레이션에 저항함. 트로그랑 샤원이 주는 업져저항과 다르게 소환술 레벨에 비례하여 강력해짐.<br>
- 명령어 t를 입력하여 아군에게 명령할 때(t-a, t-p, t-g, t-s, t-f) 턴을 소모하지 않음.

1성 - 위치 지정. 액티브 - 노코스트 - 턴 소모 없이 즉시 발동. 지정한 아군에게 지금 위치를 벗어나지 말라고 명령함. 이미 명령받은 아군에게 또 쓰면 다시 움직여도 된다고 명령함. 이 신앙의 핵심이 되는 권능임. 촉수몹한테는 못씀. 매혹된 악마한테도 쓸 수 있지만 매혹 풀리면 위치 지정도 풀림.

3성 - 아군이 몹 잡으면 소환술 스킬 비례해서 10%~45% 확률로 고무됨Inspired. 고무되면 상태이상 몇 가지를 해제하고 주문 있는 몹은 스펠파워 증가(브릴오라 효과) 나머지는 마이트 버프를 영구적으로 받음.

5성 - 불멸의 군단. 액티브 - 4MP, 헤플리아클카나 이상화Idealise와 동일한 신앙 소모. 지정한 아군의 체력을 1로 만드는 대신 최소 3턴 ~ 1+(소환술 레벨/3)턴짜리 죽음의 문턱을 걸어줌. 소환수 지속/악마 매혹시간이 거의 끝나가더라도 죽음의 문턱 지속시간이 끝나기 전까진 유예됨.

선물:
<br>
    ```
    if (first) // 첫번째
    {
        chosen_spells[0] = SPELL_RECALL; // 첫 책에 리콜이 반드시 포함됨
        chosen_spells[1] = random_choose(SPELL_CALL_IMP, SPELL_SUMMON_SMALL_MAMMAL); // 1~2레벨
        chosen_spells[2] = random_choose(SPELL_CALL_CANINE_FAMILIAR, SPELL_SUMMON_GUARDIAN_GOLEM); // 3레벨
        chosen_spells[3] = random_choose(SPELL_SUMMON_ICE_BEAST, SPELL_SUMMON_LIGHTNING_SPIRE); // 4레벨
    }
    else // 두번째
    {
        chosen_spells[0] = SPELL_AURA_OF_ABJURATION; // 두번째 책에는 업져가 반드시 포함됨
        chosen_spells[1] = random_choose(SPELL_SUMMON_FOREST, // 5레벨
                                         SPELL_SUMMON_DEMON,
                                         SPELL_SUMMON_MANA_VIPER);
        chosen_spells[2] = random_choose(SPELL_SHADOW_CREATURES, // 6~7레벨
                                         SPELL_SUMMON_ELEMENTAL,
                                         SPELL_MONSTROUS_MENAGERIE);
        chosen_spells[3] = random_choose(SPELL_SUMMON_GREATER_DEMON, // 7레벨
                                         SPELL_MALIGN_GATEWAY,
                                         SPELL_SUMMON_HYDRA);
        chosen_spells[4] = random_choose(SPELL_SUMMON_HORRIBLE_THINGS, SPELL_DRAGON_CALL); // 8~9레벨
    }
    ```
<br>

징벌:
소환술 주문 시전시 33% 확률로 강제실패.
쉐도우 크리처 시전, 송환술 먹힘.
강철인장 소환사(볼트에서 리콜쓰는몹), 할라지드 워록(소금방 소환사몹), 그레이트 머미가 플레이어 레벨 비례해서 징벌부대로 나타남.
