# 소셜 날씨 앱 만들기

5일 교육 실습용 발표용 프로토타입 과제 소개입니다. 실제 앱이 아니라 화면 흐름과 데이터 표시 방식을 보여 주는 정적 HTML이에요.

## 과제 이름

- 과제: 소셜 날씨 앱 만들기
- 담당자: 황동명(PM)

## 누가 쓰는지

- 전연령이지만 14세 이상을 대상으로 합니다.

## 폴더 구성

`index.html`에 적힌 산출물 기준입니다.

```text
my-agent/
├─ app-outputs/
│  ├─ topic.html                        요구사항
│  ├─ index.html                        현황판
│  └─ weather-app-prototype.html        발표용 프로토타입
├─ work/
│  ├─ requirements-check-prototype.md   프로토타입 채점표
│  └─ schedule.md                       작업 일정/스케줄
├─ eval/
│  └─ score-prototype.html              점수 화면
├─ draft.md                             요구사항 초안
├─ agents-plan.md                       POC/MVP 계획과 역할
├─ agents-memo.txt                      PM 메모
├─ presentation.md                      5분 데모/발표 메모 (선택)
└─ .gitignore                           업로드용 보조 파일
```

## 실행 방법

1. [공개 주소에서 열기](https://mangbang0411.github.io/my-agent/app-outputs/weather-app-prototype.html) — `app-outputs/weather-app-prototype.html`을 브라우저로 엽니다. 외부 라이브러리 없는 단일 HTML이라 별도 설치나 빌드 없이 열 수 있습니다.
2. 한 화면에서 위치/갈 곳 날씨, 지역 사진 필터·정렬·더보기, 좋아요/댓글, 사진 등록, 알람을 확인합니다.
3. 현황판은 [현황판 공개 주소](https://mangbang0411.github.io/my-agent/app-outputs/index.html), 요구사항은 [요구사항 공개 주소](https://mangbang0411.github.io/my-agent/app-outputs/topic.html)에서 봅니다.
4. 알람은 화면을 열어 둔 동안에만 울리고, 등록한 사진/좋아요/댓글은 새로 고치면 사라집니다.

지원 브라우저와 기기, 실제 서비스 실행 환경은 아직입니다.