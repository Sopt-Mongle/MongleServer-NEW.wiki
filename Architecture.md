Spring 3-tier architecture로 먼저 나누고 각 패키지 안에서 태스크별 파일 생성.

### 1. Data
  - /model : DAO가 되는 model 클래스 포함
  - /repository : JpaRepository를 상속받아 사용할 인터페이스 포함


### 2. Domain
  - /entity : Data에서의 model을 기반으로 생성하는 entity(data class) 포함
  - /dto : DTO, Request-Response에 공통 사용되는 클래스 포함
  - /enums : Domain entity 객체들이 공통으로 사용할 객체 포함
  - /params : parameter로 들어오는 객체 클래스
  - /utils : 직접적인 비즈니스 로직 외의 util 파일 포함


### 3. Service
  - 직접 참조를 방지하고 추상화하기 위한 service interface 파일 포함
  - 실제 비즈니스 로직이 구현된 serviceImpl 파일 포함


### 4. Controller
  - 라우팅이 표현되고 요청의 헤더 설정과 응답의 에러 핸들링 등 작업 수행하는 controller 파일 포함