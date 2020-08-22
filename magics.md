## 수정된 마법들
|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/earth/lehudibs_crystal_spear.png?raw=true) **레후딥의 수정창(Lehudib's crystal spear)**|
|:--|
|**관통** 효과 추가|

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/air/airstrike.png?raw=true)![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/effect/airstrike.png?raw=true) **선풍의 일격(Airstrike)**|
|:--|
|0.25 버전, 시각 효과 추가|

<br>

## 새로운 마법들
|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/earth/shrapnel.png?raw=true) **파편 장막(Shrapnel Curtain)**|
|:--|
|1레벨 대지/부여|
|War Chants|
|근접공격으로 피해를 입으면, 공격자에게 **물리 피해**를 가함<br>**피해량:** 2 + div_rand_round(스펠파워, 12), **AC** 적용<br>8 + roll_dice(2, 스펠파워)동안 지속, 최대 100턴|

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
|**+rElec 획득**<br>10 + random2(스펠파워) 동안 지속, 최대 100턴|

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

|![](https://github.com/kimjoy2002/crawl/blob/master/crawl-ref/source/rltiles/gui/spells/earth/stoneskin.png?raw=true) **돌의 피부(Stoneskin)**|
|:--|
|Geomancy, War Chants, Transfigurations|
|2레벨 대지/변이|
|**(스펠파워x5)/100 만큼 AC 증가**<br>10 + random2(스펠파워) + random2(스펠파워) 동안 지속됨, 최대 50턴|
|오조쿠브의 갑옷, 시고투비의 포옹, 대부분의 변신 주문들과 중첩 불가<br>(**짐승적 부속지, 칼날 손, 석상의 형상은 중첩 가능**)|