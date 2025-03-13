# Github

### Commit

> 커밋 : 기능 단위
PR : 도메인 단위
> 

커밋메시지의 타입

> 타입은 " 태그(tag): 제목(subject) " 으로 구성되며, 태그는 영어로 쓰되, 첫 문자는 대문자 로 합니다.
> 

"태그: 제목" 의 형태이며, ":" 뒤에 space 가 있음에 유의합니다.

---

ex) Feat: buy album api (Feat 가 태그이고, buy album api 가 제목입니다.)

### **자주 사용하는 태그 종류**

- **Feat** : 새로운 기능을 추가하는 경우
- **Fix** : 버그를 고친경우
- **Docs** : 문서를 수정한 경우
- **Refactor** : 코드 리펙토링
- **Test** : 테스트 코드. 리펙토링 테스트 코드를 추가했을 때
- **Chore** : 빌드 업무 수정, 패키지 매니저 수정

### Branch

Main - Dev - [Tag]/#IssueNo_기능

## GitHub Issue Template

```jsx
---
name: Feat
about: 프로젝트에 관한 모든 아이디어, 기능을 적어주세요!
title: "[Feat]"
labels: ''
assignees: ''

---

## 💡 개요
이슈의 개요를 적어주세요.
(요약)

## 🤩 기능 설명
개발할 기능에 대해서 말씀해주세요.

## 📖 참고 사항
공유할 내용, 레퍼런스, 추가로 발생할 것으로 예상되는 이슈, 스크린샷 등을 넣어 주세요.
- 추가적으로 필요한 내용은 comment로 남겨주세요.
```

## GitHub Pull Request Template