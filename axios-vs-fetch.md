### axios 사용 이유
- 기본적으로 axios 자동으로 json 데이터로 변환해주므로 사용하기 편리했음<br>
  fetch 사용시 json()이용하는 로직을 추가해야함
- 브라우저 호환성이 axios가 더 좋음
- timeout setting 설정 가능
- 400번대 에러 시 fetch는 error 상태 반환하지 않음 <br>
  fetch는 에러 로직 따로 추가해야함<br>
 

### fetch error
HTTP Statue Code가 400대 500 에러를 반환하더라고 error 상태를 reject 하지 않음 => 대신 ok 상태가 false인 resolve 반환
네트워크 장애가 요청이 완료되지 못한 상태에는 reject 반환



