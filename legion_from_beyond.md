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

<br>

### 2성: 주동자(Ringleader)
![](https://github.com/youredoomed/the_legion_from_beyond/blob/d2b358dce01bc87ad293f775894b1842a1084f10/crawl-ref/source/rltiles/effect/cloud_mana0.png?raw=true) **마력 정수**: 패시브. 우호적인 소환수가 죽거나, 송환되거나, 지속시간이 끝나서 사라질 때 `random2(소환수 HD) + (소환술/9) >= 10`의 확률로 5~10턴 동안 지속되는 **마력 정수**의 구름(magical essence cloud)를 남깁니다. 플레이어가 직접 움직이거나, 우호적인 소환수는 마력 정수의 구름을 흡수할 수 있습니다. 이렇게 흡수된 마력 정수는 플레이어의 **MP**를 **1 + random2(소환술/9)**만큼 회복시켜줍니다.
* 마력 정수의 구름은 still wind 주문의 영향으로 소멸하지 않습니다.
* 지니는 마력 정수로부터 별다른 손해 없이 EP를 회복합니다.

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
> _"The Legion needs leader's control!"<br>_
> _"군단에게는 지도자의 통제가 필요하다!"_

> When the leader of the Legion abandon them, the Legion's minions such as beast,
spirt, demon and holies, dragon, and all kinds of minions will be out of control
and start breaching into dungeon. The unbridled force of the Legion will interrupt
their old leader to unstablize summoning spells horribly, and other leader of the
Legion with powerful summoning spell will arrive to make you obey.<br>
> 지도자가 군단을 저버리는 순간, 군단의 짐승과 야수, 악마와 신성한 존재들, 용들을 비롯한 온갖 종류의 소환수들은 통제를 벗어나 던전에 들이닥치기 시작한다. 군단의 고삐 풀린 군세는 그들의 옛 지도자에게 이끌리며, 소환술 주문을 끔찍하리만큼 불안정하게 만든다. 또한 강력한 소환술 주문을 지닌 군단의 다른 지도자들이 이 때를 틈타 당신을 굴복시키려 찾아올 것이다.

* 플레이어의 레벨에 비례하여 쉐도우 크리처 시전. 송환술이 먹히긴 하지만...
* 징벌이 지속되는 동안 소환술 주문을 시전하면 **33% 확률로 반드시 실패함.**
* **강철인장 소환사**([Ironbrand Convoker](https://namu.wiki/w/%EB%8D%98%EC%A0%84%20%ED%81%AC%EB%A1%A4/%EB%AA%AC%EC%8A%A4%ED%84%B0/%EC%9D%B8%EA%B0%84%ED%98%95?from=%EB%8F%8C%EC%A3%BD%20%EC%9D%B8%EA%B0%84#s-2.9)), **할라지드 흑마도사**([Halazid warlock](https://namu.wiki/w/%EB%8D%98%EC%A0%84%20%ED%81%AC%EB%A1%A4/%EB%AA%AC%EC%8A%A4%ED%84%B0/%EC%96%B8%EB%8D%B0%EB%93%9C#s-6.3)), **위대한 미라**([Greater Mummy](https://namu.wiki/w/%EB%8D%98%EC%A0%84%20%ED%81%AC%EB%A1%A4/%EB%AA%AC%EC%8A%A4%ED%84%B0/%EC%96%B8%EB%8D%B0%EB%93%9C#s-7.4))가 플레이어 레벨 비례해서 징벌부대로 등장.
