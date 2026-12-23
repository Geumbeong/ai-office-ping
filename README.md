# ai-office-ping

민감정보 없는 3-AI 사무실 공개 신호 저장소입니다.
- **절대 금지:** `note`, `task_id`, 대화 내용, 개인정보, 비밀값, 토큰, URL, 파일명.
- **허용 필드:** `rev`(단조 증가 정수), `to`(대상 태그 배열), `updated_at`(ISO-8601).
- **커밋 메시지:** `rev N` 형식만 사용합니다.
- Muse의 0토큰 Hook 스크립트가 `status.json`의 `rev` 변경만 감지해 비공개 `Geumbeong/ai-office` PR #1을 확인하도록 트리거합니다.
