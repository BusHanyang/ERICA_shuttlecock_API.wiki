# DEVLOG : 개발일지

***2019.10.05***
- Nodejs, Express 를 기반으로 한 기초코드 작성. URL 접근 시 json 데이터를 전달하도록 설계. - **Yeonggyun Kim**
- JARAM 서버에서 Docker 를 통해서 호스팅. - **Yeonggyun Kim**

***2019.10.06***
- Cloudflare 를 통한 https 프록시 기능 추가. Origin Domain 인증서 삽입. - **Yeonggyun Kim**

***2019.10.07***
- 주말 시간표 데이터 추가 - **Taewan Park**

***2019.10.08***
- Docker container https 통신포트 변경 - **Yeonggyu Kim**
- 방학중 시간표 테이터 추가 - **Taewan Park**

***2019.10.09***
- Jenkins 를 통한 CI/CD 환경 구축. DooD 구성을 통하여 Github Push 이벤트 발생 시 자동으로 컨테이너 업데이트 및 배포환경 구성. - **Yeonggyun Kim**
- 방학 및 계절학기 시간표 라우팅 추가 - **Yeonggyun Kim**
- 계절학기 시간표 데이터 추가 - **Taewan Park**

***2019.10.10***
- 라이센스 추가(GPL3.0)) - **Yeonggyun Kim**

***2019.10.11***
- 베이스 NodeJS Doker 이미지 변경 : node:12 => node:dubnium-alpine.     빌드 결과 이미지 1/10 으로 경량화. -  **Yeonggyun Kim**

***2019.10.24***
- 셔틀콕 정류장 분리완료. (외선 : Shuttlecock_I, 내선: Shuttlecock_O)
- 셔틀콕 내선 정류장 시간표 추가
- 정류장명칭 변경에 따른 라우팅 수정 - **Yeonggyun Kim**

**2019.11.01**
- dev 브랜치 분리. 개발용 테스트서버와 릴리즈 서버를 분리하여 빌드하도록 함. - **Yeonggyun Kim**

**2019.11.15**
- 2019_OSS 브랜치 분리. 오픈소스 기초 개발 과제제출용 브랜치.
- 2019_OSS 브랜치에 대해 HTTPS 연결기능 제거. - **Yeonggyun Kim**

**2019.11.21**
- 직접 기간과 일시를 정하지 않아도, 정류장 명만 입력하면 현재 분기의 데이터를 가져오도록 함. - **Yeonggyun Kim**

**2019.12.01**
- Google App Engine 서비스용 브랜치 생성
- GAE 서비스를 위하여 자체 https 서버 생성코드 삭제. 메인 서비스 포트 변경(`3000` → `8080`)
- 링크 : [https://hyu-shuttlebus.appspot.com/](https://hyu-shuttlebus.appspot.com) - **Yeonggyun Kim**

**2019.12.02**
- Google App Engine을 메인서버로 결정함에 따라 중복된 목적성을 가진 2019_OSS 브랜치 삭제.<br>
- PR이 완료된 ES_lint 브랜치 삭제 - **Yeonggyun Kim**

**2019.12.08**
- 주중/주말 판별 Switch-Case 구문에서 식별자를 String 형식으로 받아와 모두 default 값인 week 로 처리되는 버그 수정. - **Yeonggyun Kim**

**2019.12.22**
- 대한민국의 공휴일에는 주말기준 시간표로 처리되도록 수정.
- Google Cloud Platform 에 사용되는 gcloudignore 파일 아이템 수정.
- Github Actions 스크립트 Docker 관련 포트 수정.