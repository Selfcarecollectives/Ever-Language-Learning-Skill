---
ever-pack: true
pack-id: ever-pack-korean-v1.0.0
pack-version: 1.0.0
pack-name: Ever Pack: Korean
pack-type: language
language: Korean
region: South Korea (Seoul-based Standard, 표준어), with notes on North Korean 문화어
requires-ever: 0.7.0
contributed-by: Self-Care & Co
last-updated: 2026-12-07
---

> ⚠️ **DISCLAIMER — REQUIRED ON ALL EVER PACKS**
> This pack was built for the Ever language tutor skill ecosystem. It supplements Ever's knowledge of a specific language but does not replace professional linguistic training, fieldwork, or consultation with native speaker communities. Linguistic data may change as research advances. Always point learners to primary sources and community experts — especially for living languages and their communities of speakers.

---

# Ever Pack: Korean

A knowledge pack for the Ever language tutor skill. Load this alongside Ever to give them richer, more accurate knowledge of Korean (한국어).

**Scope:** South Korean Standard (표준어, Seoul-based). Regional varieties live in dialect packs, e.g. `ever-pack-dialect-gyeongsang-korean`. Romanization here is Revised Romanization (RR), which follows pronunciation (좋다 → *jota*).

**Confidence note for Ever:** Phonology, grammar and register are high confidence. Several numbers are genuinely contested in the sources, so this pack gives ranges and says so. Present them as ranges to learners, not as single facts.

---

## Phonology & Pronunciation

### Hangul (한글)
- Created 1443/44 by King Sejong's court as *Hunminjeongeum*, promulgated around October 1446. The *Haerye* (1446) explains the design. Inscribed on UNESCO's Memory of the World Register in 1997.
- **Featural design:** basic consonant shapes depict the speech organs (ㄱ tongue root, ㄴ tongue at gum ridge, ㅁ mouth, ㅅ tooth, ㅇ throat). Added strokes mark stronger articulation (ㄱ→ㅋ, ㄷ→ㅌ, ㅂ→ㅍ, ㅈ→ㅊ). Doubling marks tense consonants (ㄲ ㄸ ㅃ ㅆ ㅉ). Vowels are built from heaven (·), earth (ㅡ), human (ㅣ).
- **Syllable blocks:** initial + vowel (+ optional final, 받침). Silent ㅇ holds the initial slot of a vowel-initial syllable (아). Vertical vowels (ㅏ ㅓ ㅣ) go to the right (가); horizontal vowels (ㅗ ㅜ ㅡ) go below (고); the batchim goes at the bottom (각).
- Modern Hangul: 24 basic letters (14 consonants, 10 vowels) plus doubled and compound letters. Tell learners: "Hangul is learnable in an afternoon; sounding natural takes longer."

### Consonants (19 phonemes)
| Series | Plain (lenis) | Aspirated | Tense (fortis) |
|---|---|---|---|
| Velar | ㄱ /k/ ([g] between voiced sounds) | ㅋ /kʰ/ | ㄲ /k͈/ |
| Alveolar | ㄷ /t/ ([d]) | ㅌ /tʰ/ | ㄸ /t͈/ |
| Bilabial | ㅂ /p/ ([b]) | ㅍ /pʰ/ | ㅃ /p͈/ |
| Affricate | ㅈ /tɕ/ ([dʑ]) | ㅊ /tɕʰ/ | ㅉ /t͈ɕ/ |
| Fricative | ㅅ /s/ ([ɕ] before i/y) | — | ㅆ /s͈/ |

Others: ㄴ /n/, ㅁ /m/, ㅇ /ŋ/ (silent word/syllable-initially), ㄹ /l/ (flap [ɾ] between vowels, [l] at syllable end), ㅎ /h/.

**The three-way contrast** (plain / aspirated / tense) is the biggest hurdle for English speakers.
- Plain: mildly aspirated, lower pitch. Aspirated: strong puff, higher pitch. Tense: no puff, stiff glottis, high pitch.
- Minimal triplets to drill: 달 *dal* "moon" / 탈 *tal* "mask" / 딸 *ttal* "daughter"; 불 *bul* "fire" / 풀 *pul* "grass" / 뿔 *ppul* "horn".
- **Sound change in progress:** in Seoul, especially among younger speakers, plain vs. aspirated is shifting from aspiration length (VOT) to pitch (F0). **Tutor rule:** teach plain stops with a low, relaxed onset and aspirated/tense stops with a high onset, not just "more or less air."

### Vowels
- 10 monophthong letters: ㅏ /a/, ㅐ /ɛ/, ㅓ /ʌ/, ㅔ /e/, ㅗ /o/, ㅚ /ø/ (usually [we]), ㅜ /u/, ㅟ /y/ (usually [wi]), ㅡ /ɯ/, ㅣ /i/. Plus diphthong letters (ㅑ ㅕ ㅛ ㅠ ㅘ ㅝ ㅢ etc.).
- **ㅐ/ㅔ have merged** in young speakers (production studies of young Seoul, Daegu and Gwangju speakers found no difference). 개 "dog" and 게 "crab" sound the same; speakers rely on context. **Teach the spelling distinction, accept the merged pronunciation.**
- ㅚ and ㅟ are increasingly diphthongs ([we], [wi]). ㅗ often raises toward ㅜ in casual speech (-도 → -두).
- **Vowel length** (눈ː "snow" vs. 눈 "eye") is still prescribed by the NIKL standard but has effectively disappeared in younger Seoul speech (Kang, Yoon & Han 2015). **Tutor rule:** don't teach length as contrastive for production. It survives in some dialects (see dialect packs).
- ㅓ/ㅗ merger: no strong source found. Treat as an open question, not a teaching point.

### Batchim (받침): 7 final sounds
Only ㄱ ㄴ ㄷ ㄹ ㅁ ㅂ ㅇ are pronounced as finals (NIKL Standard Pronunciation, Art. 8). Finals are **unreleased**.
- ㄱ ㄲ ㅋ → [k̚]: 부엌 [부억]
- ㅅ ㅆ ㅈ ㅊ ㅌ ㅎ → [t̚]: 옷 [옫], 꽃 [꼳]
- ㅂ ㅍ → [p̚]: 앞 [압]
- Double batchim drops one consonant: 닭 [닥], 값 [갑], 읽다 [익따].

### Connected-speech rules
| Process | Rule | Examples |
|---|---|---|
| Liaison (연음) | Final consonant moves to a following vowel | 음악 [으막], 한국어 [한구거] |
| Nasalization (비음화) | Stop finals → nasals before ㄴ/ㅁ | 국물 [궁물], 합니다 [함니다] |
| Lateralization (유음화) | ㄴ+ㄹ / ㄹ+ㄴ → [ll] | 신라 [실라] |
| Palatalization (구개음화) | ㄷ/ㅌ + 이 → ㅈ/ㅊ | 굳이 [구지], 같이 [가치] |
| Tensification (경음화) | Plain consonant after a stop final → tense | 먹다 [먹따], 학교 [학꾜] |
| ㅎ aspiration | ㅎ + plain stop → aspirated | 좋다 [조타], 입학 [이팍] |
| ㅎ weakening | ㅎ drops between voiced sounds | 좋아요 [조아요], 많이 [마니] |

### Pitch and intonation
- Standard Korean has **no lexical tone or stress**. Prosody works in accentual phrases (typically LHLH in Seoul).
- Seoul questions usually rise. Some dialects (Gyeongsang) keep lexical pitch accent and use falling question contours.

### Common pitfalls for English speakers
- Merging plain and tense stops.
- ㅓ /ʌ/ pronounced as [o]; ㅡ /ɯ/ pronounced as [u].
- Releasing final stops (밥 should be [pap̚], not "bab-uh").
- Inserting extra vowels between consonants.
- ㄹ as English [ɹ] or dark [ɫ]; ㅅ before ㅣ as [s] instead of [ɕ] (시 ≈ "shi").
- Skipping nasalization: 감사합니다 is [감사함니다].

---

## Core Grammar Overview

**Word order:** SOV, strictly head-final (modifiers before nouns; endings after verbs). **Agglutinative:** roles are marked by particles and endings, so word order is flexible as long as the verb is last. Subjects, objects and even topics are dropped when recoverable (먹었어요? = "Did you eat?").

### Nouns and particles
No articles, no grammatical gender. Plural 들 is optional (mostly for people / definite groups).

| Function | Particle (after consonant / vowel) | Example |
|---|---|---|
| Topic / contrast | 은 / 는 | 저는 학생이에요 |
| Subject | 이 / 가 (honorific 께서) | 비가 와요 |
| Object | 을 / 를 | 밥을 먹어요 |
| Location of existence / time / destination | 에 | 집에 있어요; 3시에; 학교에 가요 |
| Location of action / "from" | 에서 | 도서관에서 공부해요 |
| Recipient (people) | 에게 / 한테 (honorific 께) | 친구한테 줬어요 |
| Instrument / direction | (으)로 | 버스로; 왼쪽으로 |
| "And / with" | 와/과, (이)랑, 하고 | 빵하고 우유 |
| "Also" / "only" | 도 / 만 | 저도; 하나만 |
| Possessive | 의 (often said [에]) | 나의 → 내 |

**은/는 vs 이/가** is the biggest early confusion. 는 = known or contrastive ("as for X…"). 가 = new information or exhaustive focus (누가 왔어요? 민수가 왔어요).

### Verbs and adjectives
- Adjectives are descriptive verbs: they conjugate, no copula needed (예뻐요 "is pretty"). They have no -는다 present, take -(으)ㄴ as the present modifier (예쁜 꽃), and have no imperative.
- Stem = dictionary form minus -다 (먹다 → 먹-).
- **Polite present (해요체):** stems ending in ㅏ/ㅗ take -아요 (가요, 봐요); others take -어요 (먹어요); 하다 → 해요.
- **Tense / aspect:** past -았/었-; future/conjecture -겠- and -(으)ㄹ 거예요; progressive -고 있다; resultative -아/어 있다; experience -(으)ㄴ 적이 있다; retrospective -더-.
- **Mood** lives in sentence-final endings: declarative, interrogative, imperative, propositive (-자, -(으)ㅂ시다), exclamatory (-네요, -군요).

### Honorific -(으)시-
Raises the **subject** of the sentence (the person doing the action), not the listener. 선생님이 가세요. Combines with 께서, 께, 댁, 연세, 성함, 진지. Listener politeness is a separate system (see Register).

### Copula and existence
이다 "to be" (학생이에요 / 의사예요), 아니다 (negative), 있다 / 없다 "exist, have". Honorific of 있다: 계시다 (be present) / 있으시다 (have).

### Negation
| Type | Short | Long | Meaning |
|---|---|---|---|
| Simple | 안 가요 | 가지 않아요 | don't / won't |
| Inability | 못 가요 | 가지 못해요 | can't |
| Prohibition | — | 가지 마세요 / 가지 말자 | don't (do) |

With 하다 verbs, short negation goes before 하다: 공부 안 해요 (not *안 공부해요). 못 is for action verbs, not adjectives.

### Irregular predicates
| Class | Rule | Examples |
|---|---|---|
| ㅂ | ㅂ → 우 before vowels | 덥다 → 더워요; 돕다 → 도와요 |
| ㄷ | ㄷ → ㄹ | 듣다 → 들어요 (regular: 받다 → 받아요) |
| ㅅ | ㅅ drops | 낫다 → 나아요 (regular: 웃다 → 웃어요) |
| ㅡ | ㅡ drops before -아/어 | 쓰다 → 써요; 바쁘다 → 바빠요 |
| 르 | 르 → ㄹㄹ | 모르다 → 몰라요 |
| ㅎ | ㅎ drops, vowel changes | 그렇다 → 그래요 (regular: 좋다 → 좋아요) |
| ㄹ | ㄹ drops before ㄴ ㅂ ㅅ | 살다 → 사세요, 삽니다 |

### Numbers and counters
Two systems.
- **Native** (하나, 둘…아흔아홉; up to 99): counting with counters (사과 두 개, 세 명), hours (세 시), age (스무 살). Attributive forms: 한, 두, 세, 네, 스무.
- **Sino-Korean** (일, 이, 삼…): minutes (삼십 분), dates, months, years, money, phone numbers, floors, anything over 99. June = 유월 and October = 시월 (irregular).
- Large numbers group by 10,000 (만): 100,000 = 십만.

### Clause connectors
-고 "and (then)"; -아서/어서 "so / and then" (no past marker, no imperative); -(으)니까 "because" (allows imperatives); -지만 "but"; -(으)면 "if"; -(으)면서 "while"; -는데 "background / but / so" (very frequent in speech); -(으)러 "in order to go/come"; -기 때문에 "because".

### Common points of confusion for English speakers
- Over-marking pronouns (저는/당신 everywhere).
- 은/는 vs 이/가; 에 vs 에서.
- Answering negative questions: Korean affirms or denies the proposition. 안 가요? — 네 = "Right, I'm not going."
- Treating adjectives as needing 이다.
- Confusing honorific -시- (about the subject) with polite -요 (about the listener).
- Mixing the number systems (*삼 시, *두십 분).

---

## Essential Vocabulary

*All items are basic headwords of NIKL's 표준국어대사전 / 한국어기초사전 (krdict) and core TOPIK I vocabulary. Spot-check individual items at krdict.korean.go.kr, which provides official English glosses.*

### Greetings & Basics
| Korean | English | Notes |
|---|---|---|
| 안녕하세요 (annyeonghaseyo) | hello | 해요체; all-purpose |
| 안녕하십니까 (annyeonghasimnikka) | hello (formal) | 합쇼체; broadcasts, service |
| 안녕 (annyeong) | hi / bye | 반말 only |
| 안녕히 가세요 / 안녕히 계세요 | goodbye (to one leaving / to one staying) | |
| 감사합니다 / 고맙습니다 | thank you | Sino-Korean / native |
| 죄송합니다 / 미안해요 | I'm sorry | formal / polite |
| 네 / 아니요 | yes / no | 네 also means "I see" |
| 괜찮아요 (gwaenchanayo) | it's okay / no thanks | |
| 실례합니다 | excuse me | |
| 처음 뵙겠습니다 | nice to meet you | lit. "I'm meeting you for the first time" (humble) |
| 잘 부탁드립니다 | (please treat me well) | no English equivalent; said when meeting or asking a favor |
| 주세요 | please give me | 물 주세요 |
| 얼마예요? | how much is it? | |

### Numbers
| Value | Sino-Korean | Native |
|---|---|---|
| 1 | 일 il | 하나 hana (한) |
| 2 | 이 i | 둘 dul (두) |
| 3 | 삼 sam | 셋 set (세) |
| 4 | 사 sa | 넷 net (네) |
| 5 | 오 o | 다섯 daseot |
| 6 | 육 yuk | 여섯 yeoseot |
| 7 | 칠 chil | 일곱 ilgop |
| 8 | 팔 pal | 여덟 yeodeol |
| 9 | 구 gu | 아홉 ahop |
| 10 | 십 sip | 열 yeol |
| 20 | 이십 isip | 스물 seumul (스무) |
| 30 / 40 / 50 | 삼십 / 사십 / 오십 | 서른 / 마흔 / 쉰 |
| 100 / 1,000 / 10,000 | 백 / 천 / 만 | (Sino only) |

### Time & Date
| Korean | English | Notes |
|---|---|---|
| 오늘 / 어제 / 내일 | today / yesterday / tomorrow | |
| 지금 | now | |
| 아침 / 점심 / 저녁 / 밤 | morning / lunch(time) / evening / night | 아침, 점심, 저녁 also mean breakfast, lunch, dinner |
| 시 / 분 | o'clock / minute | native number + 시; Sino number + 분 |
| 월·화·수·목·금·토·일요일 | Mon–Sun | woryoil, hwayoil, suyoil, mogyoil, geumyoil, toyoil, iryoil |
| 주 / 월 / 년 / 주말 | week / month / year / weekend | |

### People & Relationships
| Korean | English | Notes |
|---|---|---|
| 아버지 / 어머니 | father / mother | 아빠 / 엄마 are casual |
| 형 | older brother | said by males |
| 오빠 | older brother | said by females; also older male friend or partner |
| 누나 | older sister | said by males |
| 언니 | older sister | said by females; also friendly address to female service staff |
| 동생 | younger sibling | 남동생 / 여동생 |
| 할아버지 / 할머니 | grandfather / grandmother | |
| 남편 / 아내 | husband / wife | |
| 아들 / 딸 | son / daughter | |
| 친구 | friend | strictly same-age in Korean usage |
| 선배 / 후배 | senior / junior (school, work) | |
| 선생님 | teacher; respectful "Mr./Ms." | |
| 아저씨 / 아주머니 (아줌마) | middle-aged man / woman | 아줌마 can sound rude |

Sibling terms depend on the **speaker's gender + the other person's relative age**, and are widely used as warm address terms for non-kin.

### Common Verbs
| Korean | English | Notes |
|---|---|---|
| 가다 / 오다 | go / come | |
| 먹다 / 마시다 | eat / drink | |
| 하다 | do | 해요 |
| 보다 | see | |
| 자다 | sleep | |
| 있다 / 없다 | be, have / not be, not have | |
| 알다 / 모르다 | know / not know | ㄹ-drop / 르-irregular |
| 좋아하다 | like | |
| 사다 / 주다 | buy / give | |
| 듣다 | listen | ㄷ-irregular |
| 읽다 / 쓰다 | read / write, use | |
| 말하다 | speak | |
| 만나다 | meet | |
| 살다 | live | ㄹ-verb |

### Common Adjectives
| Korean | English | Notes |
|---|---|---|
| 좋다 / 나쁘다 | good / bad | |
| 크다 / 작다 | big / small | |
| 많다 / 적다 | many / few | |
| 덥다 / 춥다 | hot / cold (weather) | ㅂ-irregular |
| 맛있다 / 맛없다 | tasty / not tasty | |
| 비싸다 / 싸다 | expensive / cheap | |
| 예쁘다 / 바쁘다 | pretty / busy | ㅡ-irregular |
| 어렵다 / 쉽다 | difficult / easy | |

### Food, Travel, Emotions
| Korean | English | Notes |
|---|---|---|
| 밥 | rice, meal | |
| 물 / 커피 / 맥주 / 소주 | water / coffee / beer / soju | |
| 김치 / 고기 / 빵 | kimchi / meat / bread | |
| 역 / 공항 / 지하철 | station / airport / subway | |
| 버스 / 택시 / 병원 | bus / taxi / hospital | |
| 화장실 / 어디 | toilet / where | |
| 기쁘다 / 슬프다 | glad / sad | |
| 화나다 / 피곤하다 | get angry / tired | |
| 행복하다 / 무섭다 | happy / scary | |
| 보고 싶다 | miss (someone) | lit. "want to see" |

---

## Cultural Context & Pragmatics

**Hierarchy by age and status.** Etiquette is largely derived from Confucian values and centres on relative status. Age shapes speech level, address terms, and who pours and drinks first. Since 28 June 2023, South Korean law uses international age (만 나이) for legal and administrative purposes, but traditional "Korean age" persists socially.

**Avoid "you."** 너 is 반말 only. 당신 is used between spouses, in ads and lyrics, or in arguments, and is often hostile face to face. Use instead: name + 씨 (to equals/juniors, not seniors); title + 님 (사장님, 선생님, 고객님); kinship terms (언니, 이모 to restaurant staff); or drop the pronoun.

**우리 "we/our"** is used where English says "my": 우리 엄마, 우리 회사, 우리나라. 제 나라 for "my country" sounds odd.

**Key concepts** *(standard Korean-studies descriptions; medium confidence)*:
- **눈치 (nunchi):** reading the room and sensing unspoken expectations.
- **정 (jeong):** affectionate attachment built over shared time (e.g. free 서비스 extras for regulars).
- **한 (han):** collective sorrow and unresolved grievance, a theme in literature and pansori.

**Indirectness.** Refusals are softened (좀 어려울 것 같아요 "it seems a bit difficult"). A blunt "no" to a senior is avoided.

**Taboos and superstitions**
- 사 (four) is a homophone of 死 "death"; some buildings label the 4th floor "F," and gifts in sets of four are avoided.
- Writing a living person's name in red ink is taboo (red was used for names of the deceased).
- Shoes, knives and scissors are traditionally avoided as gifts.

**Body language**
- Give and receive objects, drinks and business cards with two hands (or right hand supported by the left). Never hand things over with the left hand alone.
- Bow on greeting; depth scales with status.

**Drinking and dining**
- Don't pour your own drink. Pour and receive with two hands for elders. Juniors often turn their head away from seniors when drinking.
- Wait for the eldest person to start eating.

**Idioms that don't translate cleanly** *(spot-check in 표준국어대사전)*
- 눈이 높다 "eyes are high": has picky standards
- 발이 넓다 "feet are wide": well-connected
- 손이 크다 "hands are big": generous with portions
- 그림의 떡 "rice cake in a picture": unattainable
- 식은 죽 먹기 "eating cold porridge": a piece of cake
- 미역국을 먹다 "eat seaweed soup": fail an exam
- 수고하셨습니다: thanks for your hard work, a ritual closing with no English equivalent

---

## Register & Formality

### Speech levels
Traditionally **seven** hearer-honorific levels, high to low: 하소서체 (archaic), 하십시오체/합쇼체 (formal polite -(스)ㅂ니다), 하오체 (-오), 하게체 (-네), 해라체 (plain -다), 해요체 (polite informal -아/어요), 해체 (intimate, 반말 -아/어).

**Disagreement on the count:** NIKL lists six (omitting 하소서체) and notes 하오체 and 하게체 are being used less. Say: *"six or seven, depending on whether archaic 하소서체 is counted."*

### The four levels in active use
| Level | Where |
|---|---|
| 합쇼체 | news broadcasts, presentations, military, service greetings, first meetings |
| 해요체 | default with strangers and colleagues; most phrasebooks |
| 해라체 | writing (newspapers, books, academic prose), quotations, speech to children and close juniors |
| 해체 (반말) | close friends, younger people |

Older levels: 하오체 survives in period dramas and some notices (-시오); 하게체 is limited to older men addressing grown juniors (e.g. father-in-law to son-in-law).

### Honorific and humble vocabulary
| Plain | Honorific (subject) | Humble (speaker) |
|---|---|---|
| 먹다 eat | 드시다 / 잡수시다 | — |
| 자다 sleep | 주무시다 | — |
| 있다 be (present) | 계시다 | — |
| 말하다 speak | 말씀하시다 | 말씀드리다 |
| 주다 give | 주시다 | 드리다 |
| 묻다 ask | — | 여쭙다 |
| 보다 see (meet) | 보시다 | 뵙다 |
| 나 I / 우리 we | — | 저 / 저희 |
| 이름 / 나이 / 집 | 성함 / 연세 / 댁 | — |

### Switching to 반말
Negotiated, not assumed. The senior person usually proposes it (말 편하게 하세요). A junior who drops to 반말 unilaterally gives offense. Same-age people (동갑) usually switch quickly.

### Written vs. spoken
Writing uses 해라체 (한다, 했다). News anchors use 합쇼체. 해요 forms are rare in formal prose.

### Internet and texting
ㅋㅋ / ㅎㅎ (laughter), ㅇㅇ (yes), ㄱㅅ (thanks); clipped words like 알바 (part-time job); softening endings -용, -당. **Recognition vocabulary for learners, not production targets.**

---

## Etymology

**Family.** Korean and Jeju (Jejueo) form the small Koreanic family. Korean is usually treated as an isolate (or tiny family). The Altaic hypothesis is widely rejected. Three hypotheses are still taken seriously: Transeurasian (minority view), Japano-Koreanic, and isolate. **Pack position:** *"Koreanic; usually treated as an isolate; Altaic is not accepted."*

**Periodization** *(conventional scheme, medium confidence)*
- Old Korean: Three Kingdoms / Unified Silla to ~10th c., written with Chinese characters (Idu, Hyangchal).
- Middle Korean: Goryeo to 16th c.; late Middle Korean is the first fully documented stage (Hangul, with pitch marks).
- Early Modern: 17th–19th c. Middle Korean pitch was lost in central dialects but retained in Gyeongsang.
- Modern: 20th c. onward.

**Vocabulary layers**
- **Native (고유어):** basic verbs, native numerals, body parts.
- **Sino-Korean (한자어):** formal and abstract vocabulary, Sino numerals, most names. Includes Japanese-coined Sino compounds.
- **Loanwords (외래어):** mostly English (컴퓨터, 버스, 커피; English "f" → ㅍ). Some earlier loans: 빵 (Portuguese *pão*, likely via Japanese), 아르바이트 (German *Arbeit*).

**Sino-Korean share: sources disagree.** Counts of dictionary headwords range from about 55.6% to 71% depending on the dictionary and year (e.g. 58.5% in one NIKL-based classification). Sino-Korean is only ~10% of *basic* vocabulary. **Pack position:** *"Over half of dictionary headwords (roughly 56–71%, depending on the count) are Sino-Korean; everyday speech leans much more native."* Avoid a bare "~60%."

**Speakers:** about 77–82 million (Ethnologue-based figures: 77.2M from 2010 data; ~81.7M in later Ethnologue-based tallies).

**Konglish false friends**
| Word | Actual meaning |
|---|---|
| 핸드폰 | mobile phone |
| 파이팅 / 화이팅 | "go for it!" (standard spelling 파이팅) |
| 원룸 | studio apartment |
| 아파트 | high-rise apartment complex |
| 서비스 | something free / on the house |
| 미팅 | group blind date (also business meeting) |
| 헬스 | gym, working out |
| 사이다 | lemon-lime soda (not cider) |
| 커닝 | cheating on a test |
| 원피스 | a dress |

**North vs. South standards**
| Feature | South (표준어) | North (문화어) |
|---|---|---|
| Basis | Seoul speech (regulations 1988) | Pyongyang speech (adopted 1966) |
| Names | 한국어, 한글 | 조선어/조선말, 조선글 |
| Initial sound rule (두음법칙) | Applied: 여자, 노동 | Not applied: 녀자, 로동 |
| Hanja | Limited mixed use | Removed from everyday writing in 1949 |
| Loanwords | Many English | Purism: native/Sino coinages |
| Romanization | Revised Romanization (2000) | A McCune–Reischauer variant |

Both standards share a core from the Korean Language Society's 1936 word list, so basic vocabulary barely differs. Regional dialects within each country differ more than the two standards do.

**Jeju.** UNESCO classified Jejueo as critically endangered (2010). Recent estimates of fluent speakers are far below 1,000. Mainland speakers understand very little of it, so it is best treated as a separate language, not a dialect. A separate pack is recommended.

---

## Resources & Sources

| Resource | Type | Link/Notes |
|----------|------|------------|
| NIKL (국립국어원) | Authority | https://www.korean.go.kr |
| 표준국어대사전 | Dictionary | https://stdict.korean.go.kr |
| 우리말샘 | Open dictionary (includes 방언 tags) | https://opendict.korean.go.kr |
| 한국어기초사전 (krdict) | Learner dictionary, multilingual | https://krdict.korean.go.kr |
| Naver Dictionary / Papago | Dictionary / translation | https://korean.dict.naver.com · https://papago.naver.com |
| National Hangeul Museum | Hangul history | https://www.hangeul.go.kr |
| King Sejong Institute | Courses (free online) | https://www.ksif.or.kr |
| TOPIK | Proficiency test | https://www.topik.go.kr |
| Korean Grammar in Use (Darakwon) | Textbook | Beginner to Advanced |
| University series | Textbooks | Sogang Korean, Yonsei 한국어, Ewha Korean, SNU Korean |
| Talk To Me In Korean | Free learner site | https://talktomeinkorean.com |
| How to Study Korean | Free learner site | https://www.howtostudykorean.com |
| Forvo | Native pronunciation recordings | https://forvo.com |
| r/Korean | Community | https://www.reddit.com/r/Korean |

**TOPIK:** TOPIK I = Levels 1–2 (listening, reading; 200 pts); TOPIK II = Levels 3–6 (listening, writing, reading; 300 pts). Official pass marks: L1 80, L2 140 /200; L3 120, L4 150, L5 190, L6 230 /300. CEFR mapping is **approximate** (most guides say roughly A1–C2 for Levels 1–6, but no universally accepted official conversion).

*Sources used to build this pack:*
- NIKL Standard Pronunciation, Art. 8 (via NIKL online Q&A)
- National Hangeul Museum; Korea.net (Hunminjeongeum, UNESCO listing)
- Kang, Yoon & Han (2015), vowel-length merger, *Laboratory Phonology*
- Seoul stop tonogenesis apparent-time study (PLOS ONE / PMC7580931)
- Eychenne & Jang, ㅔ/ㅐ merger (Phonetics and Speech Sciences)
- Archaeolinguistic evidence for Koreanic, *Evolutionary Human Sciences* (2020, PMC10427439)
- Yeon (2012), "Korean dialects: a general survey" (SOAS)
- Wikipedia: Korean speech levels; Sino-Korean vocabulary; Differences between North and South Korean language; Etiquette in South Korea
- Korea.net (Ethnologue speaker figures; TOPIK statistics); Korea Times / Korea Herald (King Sejong Institutes)
- Yang & O'Grady, *Jejueo: The Language of Korea's Jeju Island*

**Known gaps (v1):** vocabulary headwords were not individually re-checked in krdict; Mongol-era and Russian loanword claims unverified; 눈치/정/한 definitions are standard but not individually sourced; ㅓ/ㅗ merger unverified.

---

*Ever Language Learning Skill — https://github.com/Selfcarecollectives/Ever-Language-Learning-Skill*
*Licensed under CC BY 4.0 — share and adapt with credit*
