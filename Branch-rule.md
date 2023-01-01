- `main`: 배포 될 수 있는 최종 작업물
- `develop`: 개발중
- `[keyword]-#issueNumber`: issue 단위별로 브랜치를 생성해 작업

```
refactor-4 // issue 번호 4 번인 리펙토링 작업
feat-10 // issue 번호 10 번인 기능개발 작업
```

### work flow

1. issue 생성
2. issue 번호로 브랜치 생성(base 는 develop)
3. 로컬에서 작업
4. 저장소에 push 하고 PR 생성
5. develop 에 merge
6. 스프린트를 완료했으면 main 에 merge 
7. 배포 
