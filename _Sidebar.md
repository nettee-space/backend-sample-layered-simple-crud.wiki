[Home](https://github.com/nettee-space/backend-sample-layered-simple-crud/wiki)

# Code Styles

- Controller
  - [DTO & Validation](https://github.com/nettee-space/backend-sample-layered-simple-crud/wiki/Code-Style:-Controller-Relatives)
  - [DTO Mapper](https://github.com/nettee-space/backend-sample-layered-simple-crud/wiki/DTO-Mapper)
  - Command API
    - Create
    - Update & Delete
  - Query API
- Service
  - Interface: Use Cases
  - Command Service
  - Query Service
- Repository (Spring Data JPA Only)
  - CQRS
  - Command Repository
  - Query Repository
- Domain
  - Enum Status
  - Base Entity
  - UUID Base Entity
  - JPA Entity
- Error Code & Exceptional Response
  - Interface Error Code
  - Enum Error Code (impl. Error Code)
  - Custom Exception
  - Extended Custom Exception
- 상수 관리
  - Static Final 기호상수
  - Enum을 통한 상수 관리

# 프로젝트 보조 도구 활용

작업 환경 및 운영 환경

- Docker Compose (작업 환경)
- Flyway (작업 환경, 운영 환경의 일치 필요)
