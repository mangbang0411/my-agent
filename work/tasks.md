# 작업 표

sample/input-1.txt~input-4.txt에서 app/index.html까지의 작업 구분이에요. 표만 작성했고 실행은 하지 않았어요.

| 번호 | 작업 | 입력 | 출력 | 통과 기준 | 담당 | 스킬 |
|---|---|---|---|---|---|---|
| 1 | 입력 확인과 화면 흐름/데이터 정의 | sample/input-1.txt, topic.html | work/plan.md | 현재/목적지 날씨, 내 위치 이름/새로 고침, 9개 날씨 항목, 사진 9장, 5장+더보기/필터·정렬/기록 형식이 정리돼요. | 기획·문서 | 없음 |
| 2 | 알람 화면/흐름·검증·표시·기록 정의 | sample/input-2.txt, topic.html | work/plan-alarm.md | 알람 보이스/시간/날짜 입력, 필수값/지난 시각 검증, 적용 후 선택값/다음 알람 표시, 한 화면/비범위/기록 형식이 정리돼요. | 기획·문서 | 없음 |
| 3 | 사진 등록(미구현/예정)/좋아요·댓글 기능 구현 | sample/input-3.txt, sample/input-4.txt, work/plan-like-comment.md | app-outputs/like-comment.html (사진 등록은 미구현/예정) | 좋아요/댓글은 카드에 수/댓글 아래 목록, 빈 댓글 안내, 사진 목록 장수/정렬/더보기 영향 없음, 실제 서버 저장/공유 없음이에요. 사진 등록은 미구현/예정이에요. | 목업·퍼블리싱 | 없음 |
| 4 | 앱/index.html 통합/확인 | app-outputs/alarm.html, app-outputs/like-comment.html, topic.html, work/alarm-progress.md, work/like-comment-progress.md | app/index.html (외부 라이브러리 없는 단일 파일) | 좋아요/댓글이 app/index.html에 통합되고 외부 라이브러리가 없어요. 알람은 별도 목업, 사진 등록은 미구현/예정이에요. 기존 5장→더보기/필터·정렬 흐름이 유지되며, 정적 확인과 실행 확인을 구분해 표시해요. | 목업·퍼블리싱 | 없음 |
