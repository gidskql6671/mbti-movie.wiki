## 브렌치 전략
`main` 브렌치를 베이스로 `frontend`, `backend` 브렌치를 분기한다.

이후 각 기능별 혹은 개발자 별로 해당되는 브렌치에 새로 브렌치를 파서 개발한다.

자주 합치자...

```mermaid
graph LR
A(main)-->BA(backend)
BA-->CB(동환)
BA-->DA(상혁)
A-->EA(frontend)
EA-->FA(세원)
EA-->GA(현욱)
```

## 커밋 컨벤션
- 가능한 자주 작게작게...
- 커밋 메세지 잘 쓰기