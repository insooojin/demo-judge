# demo-judge

발표 전에 기획서와 데모 코드를 개발자 심사위원 입장에서 점검하는 Claude Code 에이전트입니다.

## 설치

이 플러그인은 `ai-solution-study` 저장소의 `demo-judge-plugin` 브랜치 루트에 있습니다.

```
git clone -b demo-judge-plugin https://github.com/insooojin/ai-solution-study.git demo-judge
/plugin marketplace add ./demo-judge
/plugin install demo-judge@demo-judge
```

## 사용

```
@agent-demo-judge 기획서.md 와 demo.py 발표 전에 봐줘
```

## 하는 일

- 기획서와 코드가 서로 맞는지 확인
- 모델 선택, 데이터 출처, 오류 처리, 검증, 비용, 보안 질문
- 인터넷 끊김, API 오류, 느린 로딩 같은 데모 실패 대비책 질문
- 예상 질문 목록 정리 (파일 저장은 제안만 함)

## 주의

`Bash` 도구로 데모를 실행할 수 있습니다. 지정한 파일만 실행하고 설치, 삭제, 수정은 하지 않도록 지침에 적어 두었지만, 도구 수준에서 막은 것은 아닙니다.
