# 이슈

data.spl, schema.spl을 사용해 데이터베이스에 기본 데이터를 insert 하는 과정 중 naver api를 활용해 hub의 `address`컬럼을 통해 위도, 경도를 자동으로 저장하는 과정에서 nullable = true, not null 로 설정된 값에 null 이 들어가는 오류가 발생함. 

# 해결과정

### 첫 번째 시도

- 위도, 경도 컬럼에 `null` 허용으로 바꾼 뒤, `default` 값을 설정해줌.
- `default` 값 또는 `null` 값이 들어가게 되면서 오류는 해결하지 못했음.

### 두 번째 시도

- 위도, 경도 컬럼에 데이터가 들어가지 않는다면 naver api에서 address 데이터를 받아서 처리하지 못한다는 것을 깨닫고 다른 문제 해결 방식을 고민함.
- `data.sql`은 정적 리소스이기 때문에 naver api와 상호작용 하지 못해서 `jdbcTemplate`를 사용해서 java 코드로 데이터를 넣어주는 코드를 작성하기로 함. 

# 해결 방법

`datainitializer` 클래스를 만들어서 `address`의 값을 naver api에 적용시키면서 위도, 경도 컬럼에 정확한 데이터를 저장할 수 있게 되었다.