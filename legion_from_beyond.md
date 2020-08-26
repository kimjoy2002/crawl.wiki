[기반 소스](https://github.com/FlowingWriter/addedcrawl/commit/cad2d11b0c9f3892b5025adf41b7e8bce4b53a32) - [설명](https://namu.wiki/w/%EB%84%88%EB%A8%B8%EC%9D%98%20%EA%B5%B0%EB%8B%A8)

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
