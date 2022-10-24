# Commit Convention

---

🐈‍⬛ **Gitmoji**를 사용하여 가독성을 높입니다. 


```text
Example. 

🐛 Fix : some bugs
```

### 종류

---

⚗️ Test : 실험

🐛 Fix : 버그 픽스

✨ Feat : 피쳐 추가, 내용 추가

➕ Add : 의존성 추가

➖ Delete : 의존성 제거

📝 Docs : 문서 작업

♻️ Refactor : 리팩토링

🔥 Remove : 코드 삭제

🚑 Hotfix : 핫픽스

💄 Design : css 등 UI 스타일 변경

✅ Test : 테스트 추가 및 수정

🎉 Init : 프로젝트 시작~!~!!

🚀 Deploy : 배포 / 개발 작업 과 관련된 모든 것

### 사용법

---

- 제목의 첫 글자는 대문자로 시작
- 제목은 50자 이내
- 제목 마지막에 특수문자 사용 불가
- 본문은 한줄 띄고 한 줄씩 대시(-) 하나 붙이고 작성
- 본문은 한 줄 당 72자 내로 작성
- 본문 내용은 양에 구애받지 않고 최대한 상세히 작성
- 본문 내용은 어떻게 변경했는지 보다 무엇을 변경했는지 또는 왜 변경했는지를 설명

# Branch Strategy

---

### 종류

---

- main: 배포용
- dev: 개발 총괄용
- feat/{issue_num(숫자만)}
- hotfix/{issue_num숫자만)}

### 사용 방법

---

- PR은 dev로
- PR은 서로 review해주고 1명 이상의 approve가 있는 경우 merge
- 테스트는 최대한으로
- API 단위나 기능 단위