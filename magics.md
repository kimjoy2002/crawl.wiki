## 수정된 마법들
|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/earth/lehudibs_crystal_spear.png?raw=true) **레후딥의 수정창(Lehudib's crystal spear)**|
|:--|
|**관통** 효과 추가|

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/air/airstrike.png?raw=true)![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/effect/airstrike.png?raw=true) **선풍의 일격(Airstrike)**|
|:--|
|**시각 효과** 추가|

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/fire/ring_of_flames.png?raw=true) **불꽃의 고리(Ring of Flames)**|
|:--|
|범위 안에 들어온 몹에게 **내면의 불꽃** 부여|

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/translocation/apportation.png?raw=true) **수집(Apportation)**|
|:--|
|**시체**를 끌어올 수 있음|

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/translocation/gravitas.png?raw=true) **겔의 위압(Gell's Gravitas)**|
|:--|
|끌어당겨진 몹들을 1턴간 **고정**(pinned)시킴|

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/ice/ozocubus_refrigeration.png?raw=true) **오조쿠브의 냉각(Ozocubus Refrigeration)**|
|:--|
|고기가 **상하지 않게 보존**해주는 효과 추가|

<br>

## 복원, 추가된 마법들
|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/earth/shrapnel.png?raw=true) **파편 장막(Shrapnel Curtain)**|
|:--|
|1레벨 대지/부여|
|War Chants|
|근접공격으로 피해를 입으면, 공격자에게 **물리 피해**를 가함<br>**피해량:** 2 + div_rand_round(스펠파워, 12)<br>**지속시간**: 8 + roll_dice(2, 스펠파워), 최대 100턴|

<br>

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/earth/stoneskin.png?raw=true) **돌의 피부(Stoneskin)**|
|:--|
|Geomancy, War Chants, Transfigurations|
|2레벨 대지/변이|
|**{(200 + 스펠파워)/100} x5 만큼 AC 증가**<br>**지속시간**: 10 + random2(스펠파워) + random2(스펠파워), 최대 50턴|
|오조쿠브의 갑옷, 시고투비의 포옹, 대부분의 변신 주문들과 중첩 불가<br>(**짐승적 부속지, 칼날 손, 석상의 형상은 중첩 가능**)|

<br>

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/air/repel_missiles.png?raw=true) **투사체 저지(Repel Missle)**|
|:--|
|2레벨 대기/부여|
|Air, Minor Magic|
|**일정 횟수만큼 투사체 회피 확률 추가**|
|**ER 5 이상**인 갑옷 착용시 시전 불가|

<br>

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/air/insulation.png?raw=true) **절연화(Insulation)**|
|:--|
|4레벨 대기/부여|
|Sky, War Chants|
|**+rElec 획득**<br>**지속시간**: 10 + random2(스펠파워), 최대 100턴|

<br>

|![](https://github.com/kimjoy2002/crawl/blob/62ac270db7d7700ee34b9d9823e512994bce7cdf/crawl-ref/source/rltiles/gui/spells/necromancy/fulsome_distillation.png?raw=true) **독물의 추출(Fulsome Distillation)**|
|:--|
|1레벨 변이/강령|
|Stalking|
|시체 위에서 시전 가능, 시체의 종류에 따라 물약 생성|
|일반: **물** / 독성: **약화, 중독** / 변이성: **불안정한 변이**<br>(구버전처럼 변이 삭제 없이 생성만 하는 효과)|

<br>

|![](https://github.com/kimjoy2002/crawl/blob/62ac270db7d7700ee34b9d9823e512994bce7cdf/crawl-ref/source/rltiles/gui/spells/fire/evaporate.png?raw=true) **증산(Evaporate)**|
|:--|
|2레벨 변이/화염|
|Stalking|
|물약 하나를 소모하여 3*3 구름 생성|

|물약|물|중독|약화|변이|치료,<b><br>상처 치유|광폭화|경험, 마력|그외|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|**구름**|증기|독|악취|변이|치유![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/effect/cloud_heal2.png?raw=true)|화염/랜덤|화염/냉기/<br>독/부패|화염/악취/냉기/<br>독/연기/증기|

<br>

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/necromancy/control_undead.png?raw=true) **언데드 제어(Control Undead)**|
|:--|
|4레벨 강령|
|Necromancy|
|시야 전체의 **언데드** 몹을 **일시적으로 예속**함, MR로 저항 가능|


<br>

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/poison/eringyas_rootspike.png?raw=true) **에링야의 뿌리송곳**|
|:--|
|Power, **Memoirs of the virtuoso**|
|5레벨 독/파괴|
|사거리 안의 몹 하나에게 **독+물리** 복합 피해를 주고 독1단계(저항시 50%확률)를 걸고 **조이기** 효과를 부과함<br>조이기 데미지는 독40% 물리60% 복합이며 66%(저항시 33%)확률로 독을 1단계 검<br>**피해량**: 9 + random2(3 + div_rand_round(스펠파워, 4)), 독 40% + 물리 60%<br>**스마이트**, 스펠파워에 비례하여 사거리 증가(**3-6**)<br>1.3버전에서 다른 마법과 수치표시를 통일시키기위해 피해량을 2d(10+sp/8)로 수정(데미지자체는 흡사함)|

<br>

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/poison/olgrebs_last_mercy.png?raw=true) **올그렙의 마지막 자비(Olgreb's Last Mercy)**|
|:--|
|**Memoirs of the virtuoso**|
|7레벨 독|
|**스마이트**, **5칸**, 중독된 몹에게만 사용 가능<br>대상의 중독을 없애고, **중독 수치만큼** 저항 불가 피해<br>**피해량**: dam_dice(**중독 수치**x3, 12 + div_rand_round(스펠파워x6, 100)|
|**사살 성공시 3*3 저항 불가 피해를 주는 폭발 발생**<br>**피해량**: calc_dice(4, **폭발한 몹의 최대 HP**x2 + 6 + div_rand_round(스펠파워, 40))|

<br>

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/earth/will_of_earth.png?raw=true) **대지의 의지(Will of Earth)**|
|:--|
|Stalking|
|4레벨 대지/변이|
|근처의 굴착 가능한 벽을 허물고 Earth() 중첩 획득<br>능력 탭에서 **Earth 중첩을 소모하여 벽 생성** 가능<br>용암, 물에 사용하여 **바닥**을 메울 수도 있음|
|이렇게 생성된 벽/바닥은 **짧은 시간 동안만 유지됨**<br>벽의 경우, 굴착 가능한 벽처럼 LRD로 파괴 가능함|

<br>

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/transmutation/wall_camoflage.png?raw=true) **벽 위장(Wall Camoflage)**|
|:--|
|Stalking|
|5레벨 대지/변이|
|근처의 굴착 가능한 **벽에 녹아들어 시야에서 벗어남**<br>벽 안에 있는 동안 **공격 가능**<br>**지속시간**: 20 + random2(1 + 스펠파워 / 5), 최대 100턴|
|벽 통과와 달리 오직 **1칸 깊이**까지만 녹아들 수 있음<br>(= 1칸짜리 벽은 녹아들기 -> 반대편으로 나올 수 있음)|

<br>

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/ice/condensation_shield.png?raw=true) **응결의 방패(Condensation Shield)**|
|:--|
|Alchemy, War Chants|
|4레벨 얼음|
|8 + (스펠파워x0.15) 만큼 **SH 증가**<br>**지속시간**: 15 + random2(스펠파워), 최대 40턴|
|방패를 착용했거나 불꽃의 고리 상태에서는 시전 불가|

<br>

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/enchantment/elemental_weapon.png?raw=true) **원소 무기(Elemental Weapon)**|
|:--|
|War Chants|
|3레벨 부여|
|**Elem** 상태가 되며, 원소 주문 시전시 해당 속성으로 전환<br>들고 있는 무기에 전환된 **속성 부여 및 추가 강화**<br>**강화 수치**: 해당 학파 레벨/3, 27레벨에 +9<br>**지속시간**: 8 + roll_dice(2, 스펠파워), 최대 100턴|
|아티팩트가 아니고, 아무런 속성도 부여되지 않은 무기에만 적용됨|

<br>

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/enchantment/flame_strike.png?raw=true) **불꽃 강타(Flame Strike)**|
|:--|
|War Chants, **Tome of Valor**|
|4레벨 화염/부여|
|근접공격할 때마다 MP를 소모하여 **부채꼴 범위의 화염 폭발** 발생<br>소모되는 MP량은 **공격 속도와 최대 MP**에 따라 결정됨<br>폭발 피해량은 **근접공격 피해량**에 따라 결정됨<br>**지속시간**: 8 + roll_dice(2, 스펠파워), 최대 100턴|
|효과가 끝나거나, MP가 소진되면 **과열**(Overheat)되어 **MP 재생 불가**<br>과열 지속시간: 30-50턴<br>라바 오크가 시전하면 즉시 온도를 최대치로 높임|

<br>

|![](https://github.com/kimjoy2002/crawl/blob/8836dc8cda66b216c67806285e3dbb79bd122bb4/crawl-ref/source/rltiles/gui/spells/enchantment/barrier.png?raw=true) **밀폐 방어막(Hermetic Barrier)**|
|:--|
|Battle, **Tome of Valor**|
|5레벨 부여|
|시전 당시의 **최대 체력의 절반**에 해당하는 수치만큼 **방어막**을 생성함<br>방어막은 이미 중독된 독 피해와 Flay, Torment를 제외한 **모든 피해를 흡수함**<br>방어막이 유지되는 동안 **마법 면역과 구름 면역**을 얻음<br>방어막으로 흡수한 속성 피해는 상호작용을 발생시키지 않음<br>**지속시간**: 15 + random2avg(스펠파워/2, 2) + (random2(스펠파워) / 10), 최소 15턴|
|**지속시간이 끝나기 전에 방어막이 깨질 경우, 3-5턴동안 기절함(Stunned)**<br>공간이동 효과를 받았더라도, 기절하는 순간 **공간이동까지 봉인됨**|

<br>

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/enchantment/haste.png?raw=true) **가속(Haste)**|
|:--|
|Enchantments, **Tome of Valor**|
|7레벨 부여|
|잠시동안 행동속도가 **33% 빨라짐**<br>**지속시간**: 40 + stepdown(스펠파워 * BASELINE_DELAY, 70)<br>효과가 끝나기 전에 시전해도 최대 **40턴까지만 연장 가능**|

<br>

|![](https://user-images.githubusercontent.com/70068816/93292144-cb7f1780-f81f-11ea-94d2-858f0a15ec30.png) **활기찬 덩어리 소환(Summon Lively Mass)**|
|:--|
|How To Aid your minions|
|6레벨 소환/부여|
|2칸 범위의 **치유의 아우라**(Aura of Healing)을 시전하는 **활기찬 덩어리**를 소환함<br>치유의 아우라는 턴당 범위 안의 모든 아군 **몹**의 체력을 10씩 회복시켜줌<br>활기찬 덩어리는 치유의 아우라를 유지하는 동안 **빠르게 체력을 소모함**<br>활기찬 덩어리에겐 아무런 공격능력이 없음|
|**진에게 혼돈스러운 것으로 여겨짐**|
|최대 소환 제한: 1|

<br>

|![](https://user-images.githubusercontent.com/70068816/91654247-302d3900-eae2-11ea-81a0-1492294c9dc5.png) **두건 악귀 소환(Summon Hooded Malice)**|
|:--|
|How To Aid your minions|
|6레벨 소환/강령|
|사거리 7칸의 **악의의 공물**(Malign Offering)을 시전하는 **두건 악귀**를 소환함<br>악의의 공물는 음에너지 피해, 준 피해의 일부만큼 **살아있는 아군**의 체력을 회복시켜줌<br>플레이어가 살아있다면 같이 체력 회복을 받지만 최대 **10**으로 회복량이 제한됨|
|최대 소환 제한: 1|

<br>

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/summoning/summon_elemental.png?raw=true) **원소 소환(Summon Elemental)**|
|:--|
|(책)|
|6레벨 소환/변이|
|지정한 위치의 환경에 따라 화염/냉기/대기/대지 정령 소환<br>**적대적으로 소환될 수 있음**<br>**지속시간**: min(2 + (random2(스펠파워) / 5), 6)|
|대기 정령은 Vortex 주문 탓에 밸런스 상 우호적으로 소환될 확률이 약간 낮음|

<br>

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/necromancy/cigotuvis_plague.png?raw=true) **시고투비의 역병(Cigotuvi's Plague)**|
|:--|
|Unlife|
|5레벨 강령/저주|
|몹 하나에게 **역병** 유발과 함께 **혼란시킴**<br>**피**가 튀거나 **근접**공격받은 대상에게 **전염시킴**<br>역병에 걸린 몹이 죽으면 **흉물체**(abomination)로 다시 일어남<br>**지속시간**: (10 + random2avg(ench_power / 2, 2)) * BASELINE_DELAY|
|**플레이어가 전염될 경우 돌연변이 발생 가능**|
|**좀비화 가능한 몹**에게만 효과가 적용됨<br>진에게 혼돈스러운 주문(chaotic)으로 분류됨<br>고자그 신도는 혼란만 적용되며, **흉물체가 생성되지 않음**|

<br>

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/transmutation/eldritch_form.png?raw=true) **섬뜩한 형상(Eldritch Form)**|
|:--|
|**Grand Grimoire**|
|9레벨 변이|
|![](https://user-images.githubusercontent.com/15514433/85691024-169cf900-b70f-11ea-9147-2286d075cb66.png)<br>**촉수괴물**로 변신함|
|선신 신도가 시전 시 파문당함|

|**촉수괴물(Monster)**|
|:--|
|거대함<br>수영 가능<br>맨손 피해량 5<br>힘 +10<br>HP +60%<br>AC 25, GDR 39<br>rF+, rC+, rN+++, rPois+++, rRot, rPetr, rFlay, **rTorment**<br>**마법 면역**<br>플레이어로부터 **촉수**가 뻗어나옴(조이기 공격)<br>적과 처음 마주칠 때마다 **HD 비례 광란**(driven in mad)<br>변신할 때마다 **돌연변이 발생**<br>변신한 상태가 지속될수록 **돌연변이 발생**<br>변신한 상태에서 대부분의 **돌연변이가 억제됨**<br>변신한 상태에서 **물약, 두루마리 사용 불가**|

<br>

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/translocation/singularity.png?raw=true) **특이점(Singularity)**|
|:--|
|**Akashic Record**|
|9레벨 전이|
|시야 안의 원하는 지점에 **특이점** 생성<br>시전 시 플레이어는 지속시간만큼 **감속됨**<br>시전 시 굉장히 강한 소음 발생(**20**)<br>**지속시간**: 스펠파워/20, 최대 10턴|

|**특이점(singularity)**|
|:--|
|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/mon/nonliving/singularity1.png?raw=true)|
|**HD**: (스펠파워/10) + 1<br>지속시간이 끝나면 체력이 남아있어도 소멸함|
|매 턴마다 **2칸** 안의 모든 몹을 끌어당기며 피해를 줌<br>피해량은 몹과 특이점 사이의 **거리**, **특이점의 HD**에 비례함<br>겔의 위압과 마찬가지로 끌어당겨진 몹은 **1턴동안 고정됨**(pinned)|
