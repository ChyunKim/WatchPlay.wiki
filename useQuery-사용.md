### react-query
react-query 데이터를 패칭하는 기능 뿐 아니라 캐싱, 서버상태 동기화 및 업데이트 등 많은 기능을 지원함으로 사용하려고 함<br>
하지만 react-query는 SSR이 아닌 CSR 방식으로 데이터를 가지고 옴<br>
react-query를 SSR 방식으로 가져오려면 아래와 같은 2가지 방법이 있음<br>


### react-query SSR 2가지 방식
1. initialData : 사용이 쉽고 직관적인 방식
2. Hydration : 한번의 설정 뒤로는 간편하게 SSR 사용 가능

### useQuery를 사용하다 궁금점- isLoading / isFetching 차이
isFetching은 캐싱된 데이터 유무에 상관없이 데이터 Fetching 때마다 true 리턴 <br>
반면, isLoading은 캐싱된 데이터가 없을 때만 true 리턴 => initialData 옵션을 설정하면 항상 false 리턴 