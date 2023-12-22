## Commit Prefix

prefix | description
-- | --
feat | 기능 추가, 기능 변경
refactor | 로직이 바뀌지 않는 전제하에, 코드 리팩터링
fix | 의도치 않은 버그를 수정
docs | 문서 수정
test | 테스트 관련 작업
chore | 이외 잡다한 작업들

## Merge Rule

- `squash merge` 방식을 사용
- Approve가 1개 이상 or 코드리뷰 기간(2일)이 지나야 Merge 가능


## PR Title Rule

- `[scope] prefix: message` 방식의 양식 사용
  - ex) [BE] feat: 게시판 엔티티 구현