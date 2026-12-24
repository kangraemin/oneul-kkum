# 오늘꿈해몽

꿈 내용을 문장 그대로 적으면 맞는 해몽을 찾아 주는 한국어 꿈해몽 사전이에요. 오늘의 운세, 연봉 실수령액 같은 생활 계산기도 함께 있어요. 가입 없이 브라우저에서 바로 쓸 수 있어요.

**[바로 가기 → kangraemin.github.io/oneul-kkum](https://kangraemin.github.io/oneul-kkum/)**

![오늘꿈해몽 대표 이미지. 밤하늘의 달과 구름 그림 옆에 '꿈해몽 사전 2,001가지, 띠별·별자리 운세, 타로, 띠 궁합'이라고 적혀 있어요](og.png)

기준일: 2026-12-25

## 이런 걸 할 수 있어요

| 넣는 것 | 나오는 것 |
| --- | --- |
| `뱀이 집에 들어오는 꿈` | 뱀 꿈의 길몽·조심·상황따라 표시와 상황별 풀이 |
| 연봉 `5000만` | 월 실수령액 3,571,572원 (2026년 기준, 비과세 월 20만원, 가족 1명) |
| 오늘 날짜 | 12띠·12별자리 운세와 태어난 해별 한 줄 운세 |
| 음력 생일 | 양력 날짜 (윤달 포함) |

- **꿈해몽** 2,001가지와 상황별 풀이 9,528개
- **타로 카드** 78장의 뜻, **띠 궁합** 78가지
- **생활 계산기**: 연봉·월급·퇴직금·실업급여·취득세·대출 이자 등

## 만들면서 신경 쓴 점

- **서버 없이 문장으로 찾기.** 검색용 목록 파일([`data/index.json`](data/index.json)) 하나를 받아 브라우저 안에서 찾아요. '개', '불'처럼 한 글자인 말은 뒤에 조사가 붙은 낱말까지만 맞춰서, '개구리'를 적었을 때 '개' 꿈이 섞이지 않아요. 코드는 [`index.html`](index.html)의 `find()`에 있어요.
- **세금은 어림식 대신 공식 표로.** 월급 1,000만원 미만의 소득세는 근로소득 간이세액표(2026. 2. 27. 개정)를 옮긴 [`yeonbong/tax.js`](yeonbong/tax.js)의 646개 구간에서 바로 찾아요. 계산은 브라우저 안에서 끝나요.
- **날짜가 바뀌면 그날 운세로.** 띠별 운세를 49일치 미리 만들어 둬요. 오늘의 운세 화면은 한국 날짜를 확인해서, 만든 날이 지났으면 오늘 페이지로 넘겨요. 코드는 [`unse/index.html`](unse/index.html)에 있어요.

## 알아 두세요

- 이 저장소에는 **빌드 결과물만** 있어요(완성된 HTML과 데이터 파일). 배포할 때마다 전체가 새로 만들어지니 파일을 직접 고치면 다음 배포 때 사라져요.
- 해몽과 운세는 재미로 보는 참고용이에요.
- 계산 결과도 참고용이에요. 실제 금액은 각 기관 안내로 확인하세요.
- 공휴일은 규칙으로 계산했어요. 최종 날짜는 정부 발표로 확인하세요.
- [2027년 띠별 신년운세](https://kangraemin.github.io/oneul-kkum/unse/2027/)와 그 아래 띠별 페이지의 'AI 신년운세 미리보기'만 예외로, 입력한 생년월일과 성별을 외부 서버로 보내요.
- 사이트에는 방문 통계(Google Analytics)와 광고(AdSense) 코드가 들어 있어요.

## 내 컴퓨터에서 보기

주소가 모두 `/oneul-kkum/`으로 시작해서, 저장소의 **바깥 폴더**에서 서버를 켜야 해요.

```bash
git clone https://github.com/kangraemin/oneul-kkum.git
python3 -m http.server 8000
# http://localhost:8000/oneul-kkum/
```

## 전체 목록

사이트맵에 있는 페이지는 2,875장이에요.

### 꿈해몽

- [동물 꿈 해몽 380가지](https://kangraemin.github.io/oneul-kkum/c/animal/)
- [사람 꿈 해몽 280가지](https://kangraemin.github.io/oneul-kkum/c/people/)
- [신체 꿈 해몽 145가지](https://kangraemin.github.io/oneul-kkum/c/body/)
- [자연 꿈 해몽 171가지](https://kangraemin.github.io/oneul-kkum/c/nature/)
- [장소 꿈 해몽 184가지](https://kangraemin.github.io/oneul-kkum/c/place/)
- [사물 꿈 해몽 279가지](https://kangraemin.github.io/oneul-kkum/c/object/)
- [음식·식물 꿈 해몽 148가지](https://kangraemin.github.io/oneul-kkum/c/food-plant/)
- [행동·사건 꿈 해몽 295가지](https://kangraemin.github.io/oneul-kkum/c/action/)
- [기타 꿈 해몽 119가지](https://kangraemin.github.io/oneul-kkum/c/etc/)
- [태몽 꿈 해몽 모음](https://kangraemin.github.io/oneul-kkum/t/taemong/)
- [돈 들어오는 꿈 해몽 모음 — 재물운 길몽](https://kangraemin.github.io/oneul-kkum/t/money/)
- [로또 당첨 꿈 해몽 — 복권 사도 좋은 꿈](https://kangraemin.github.io/oneul-kkum/t/lotto/)
- [죽는 꿈 해몽 모음 — 내가 죽는 꿈·가족이 죽는 꿈](https://kangraemin.github.io/oneul-kkum/t/death/)
- [연애 꿈 해몽 모음 — 전남친·짝사랑·결혼 꿈](https://kangraemin.github.io/oneul-kkum/t/love/)
- [시험 합격 꿈 해몽 — 합격·승진·면접 꿈](https://kangraemin.github.io/oneul-kkum/t/exam/)

### 운세·궁합·타로

- [오늘의 띠별 운세](https://kangraemin.github.io/oneul-kkum/unse/)
- [오늘의 별자리 운세](https://kangraemin.github.io/oneul-kkum/byeoljari/)
- [2027년 띠별 신년운세](https://kangraemin.github.io/oneul-kkum/unse/2027/)
- [2027년 별자리 신년운세](https://kangraemin.github.io/oneul-kkum/byeoljari/2027/)
- [띠 궁합 78가지](https://kangraemin.github.io/oneul-kkum/gunghap/)
- [혈액형 궁합 10가지](https://kangraemin.github.io/oneul-kkum/blood/)
- [이름궁합 계산기](https://kangraemin.github.io/oneul-kkum/ireum/)
- [타로 카드 의미 78장](https://kangraemin.github.io/oneul-kkum/tarot/)
- [삼재 띠 계산표](https://kangraemin.github.io/oneul-kkum/samjae/)

### 달력·나이

- [공휴일·대체공휴일 달력](https://kangraemin.github.io/oneul-kkum/hyuil/) · [2027년](https://kangraemin.github.io/oneul-kkum/hyuil/2027/)
- [손없는날 달력](https://kangraemin.github.io/oneul-kkum/son/)
- [음력 양력 변환기](https://kangraemin.github.io/oneul-kkum/eumryeok/)
- [2027년 24절기·입춘·정월대보름·동지](https://kangraemin.github.io/oneul-kkum/jeolgi/2027/)
- [2027년 1월 1일 해돋이 시간](https://kangraemin.github.io/oneul-kkum/haedoji/)
- [2027 새해·연말·설날 인사말](https://kangraemin.github.io/oneul-kkum/insamal/)
- [년생별 나이표·띠](https://kangraemin.github.io/oneul-kkum/nai/) · [2027년 나이표](https://kangraemin.github.io/oneul-kkum/nai/next/)
- [만 나이 계산기](https://kangraemin.github.io/oneul-kkum/nai/calc/)
- [D-day 계산기](https://kangraemin.github.io/oneul-kkum/dday/)

### 월급·일

- [연봉 실수령액 계산기 2026](https://kangraemin.github.io/oneul-kkum/yeonbong/) · [2027년 표](https://kangraemin.github.io/oneul-kkum/yeonbong/2027/)
- [월급 실수령액 계산기 2026](https://kangraemin.github.io/oneul-kkum/wolgeup/)
- [시급 월급 계산기 2026](https://kangraemin.github.io/oneul-kkum/sigeup/) · [2027년 최저시급](https://kangraemin.github.io/oneul-kkum/sigeup/10700/)
- [퇴직금 계산기](https://kangraemin.github.io/oneul-kkum/toejikgeum/)
- [연차 계산기](https://kangraemin.github.io/oneul-kkum/yeoncha/)
- [실업급여 계산기 2026](https://kangraemin.github.io/oneul-kkum/silup/)
- [육아휴직급여 계산기](https://kangraemin.github.io/oneul-kkum/yukahyujik/)
- [프리랜서 3.3% 계산기](https://kangraemin.github.io/oneul-kkum/freelancer/)
- [부가세 계산기](https://kangraemin.github.io/oneul-kkum/bugase/)
- [기타소득 8.8% 계산기](https://kangraemin.github.io/oneul-kkum/gitasodeuk/)

### 집·차·돈

- [부동산 중개수수료 계산기 2026](https://kangraemin.github.io/oneul-kkum/junggae/)
- [주택 취득세 계산기 2026](https://kangraemin.github.io/oneul-kkum/chwideukse/)
- [전월세 전환 계산기 2026](https://kangraemin.github.io/oneul-kkum/jeonwolse/)
- [자동차세 계산기 2026](https://kangraemin.github.io/oneul-kkum/jadongchase/)
- [적금 이자 계산기](https://kangraemin.github.io/oneul-kkum/jeokgeum/)
- [예금 이자 계산기](https://kangraemin.github.io/oneul-kkum/yegeum/)
- [대출 이자 계산기](https://kangraemin.github.io/oneul-kkum/daechul/)

### 몸·아기·기타

- [BMI 계산기·키별 적정 체중](https://kangraemin.github.io/oneul-kkum/bmi/)
- [기초대사량 계산기](https://kangraemin.github.io/oneul-kkum/gichodaesa/)
- [출산 예정일 계산기](https://kangraemin.github.io/oneul-kkum/due/)
- [아기 백일 계산기](https://kangraemin.github.io/oneul-kkum/baekil/)
- [배란일 계산기](https://kangraemin.github.io/oneul-kkum/baeran/)
- [글자수 세기](https://kangraemin.github.io/oneul-kkum/geulja/)
- [평수 계산기](https://kangraemin.github.io/oneul-kkum/pyeong/)
- [퍼센트 계산기](https://kangraemin.github.io/oneul-kkum/percent/)
- [로또 번호 생성기](https://kangraemin.github.io/oneul-kkum/lotto/)

## 데이터

- [꿈 검색 색인 JSON](https://kangraemin.github.io/oneul-kkum/data/index.json)
- [사이트맵](https://kangraemin.github.io/oneul-kkum/sitemap.xml)
- [RSS](https://kangraemin.github.io/oneul-kkum/feed.xml)

음력 변환에는 MIT 라이선스인 [korean-lunar-calendar](https://github.com/usingsky/korean_lunar_calendar_js)를 써요([`eumryeok/klc.min.js`](eumryeok/klc.min.js)).
