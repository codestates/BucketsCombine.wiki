# 팀장
Name | Position | GitHub ID | E-mail | Blog
-- | -- | -- | -- | --
윤태영 | Front-end | SHREWDIE-38 | tyoon225@gmail.com | https://velog.io/@tyoon225

# 팀원
Name | Position | GitHub ID | E-mail | Blog
-- | -- | -- | -- | --
이현석 | Front-end | leehunds | leehyunseok92@gamil.com | https://velog.io/@leehunds
이윤창 | Front-end | hujy4023 | hujy4023@gamil.com | https://velog.io/@hujy4023
김도훈 | Back-end | mianhe89 | mianhe89@gmail.com | https://blog.naver.com/mianhe89
이태훈 | Back-end | beggin0 | beggin823@gmail.com | https://velog.io/@ostar
---

## 사용 stack

### Frontend
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=JavaScript&logoColor=white"/></a>
<img src="https://img.shields.io/badge/react-61DAFB?style=for-the-badge&logo=react&logoColor=white"/></a>
<img src="https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=HTML5&logoColor=white"/></a>
<img src="https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=CSS3&logoColor=white"/></a>
<img src="https://img.shields.io/badge/redux-764ABC?style=for-the-badge&logo=redux&logoColor=white"/></a>
<img src="https://img.shields.io/badge/axios-2A1659?style=for-the-badge&logo=axios&logoColor=white"/></a>
<img src="https://img.shields.io/badge/Styled_components-DB7093?style=for-the-badge&logo=styled-components&logoColor=white"/></a>

### Backend
<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=Node.js&logoColor=white"/></a>
<img src="https://img.shields.io/badge/express-000000?style=for-the-badge&logo=express&logoColor=white"/></a>
<img src="https://img.shields.io/badge/Sequelize-52B0E7?style=for-the-badge&logo=Sequelize&logoColor=white"/></a>
<img src="https://img.shields.io/badge/OAuth-334455?style=for-the-badge&logo=OAuth&logoColor=white"/></a>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=MySQL&logoColor=white"/></a>

### Deployment
<img src="https://img.shields.io/badge/Amazon AWS-232F3E?style=for-the-badge&logo=Amazon%20AWS&logoColor=white"/>

<img src="https://img.shields.io/badge/RDS-1572B6?style=for-the-badge"/></a>
<img src="https://img.shields.io/badge/EC2-FF9900?style=for-the-badge&logo=EC2&logoColor=white"/></a>
<img src="https://img.shields.io/badge/Elastic_load_balancer-F96702?style=for-the-badge"/></a>
<img src="https://img.shields.io/badge/CloudFront-C70D2C?style=for-the-badge&logo=CloudFront&logoColor=white"/></a>
<img src="https://img.shields.io/badge/Route53-EB5205?style=for-the-badge&logo=Route53&logoColor=white"/></a>
<img src="https://img.shields.io/badge/S3-569A31?style=for-the-badge&logo=S3&logoColor=white"/></a>

# Team Rule
### 커밋 메시지 규칙
1. 제목과 본문을 한 줄 띄워 분리하기
2. 제목은 영문 기준 50자 이내로 적기
3. 제목 첫글자를 대문자로 적기!!!!
4. 제목 끝에 . 는 금지
5. 제목은 명령어로 작성
6. 본문은 50자마다 줄을 바꿔주기
7. 본문은 어떻게 변경했는지 보다 무엇을 변경했는지, 왜 변경했는지 에 맞추어 작성!!!!
8. 하루에 한 번씩 5분이상 일상 이야기하면서 웃고 떠들기

### Lint 규칙
1. space는 두 칸, 탭 사용 x
2. 오직 single quote만 사용, 템플릿 리터럴은 표현식 사용할때만 사용하기
3. var 는 사용하지 않기!!!!
4. 사용하지 않는 변수는 지우기!!!!
5. 쉼표 뒤에 공백 만들기
6. 중괄호와 같은 줄에 else 문을 유지하기
7. if 문의 경우 중괄호를 사용하기

### 브랜치 이름 형식

종류 | 사용패턴 | 특징
-- | -- | --
main | main | 프로덕션 스냅샷가장 최신의 배포된 버전
dev | dev | 릴리즈 계획에 따라서 Github에서 기본 브랜치로 지정
feature | feature/이슈번호-이름feature/1-branch-name | dev에 병합

### PR 형식

- PR 제목
```
[Client] / #88 / edit: readme
```

- PR 본문

```
### PR 타입(하나 이상의 PR 타입을 선택해주세요)
- [] 기능 추가
- [] 기능 삭제
- [] 버그 수정
- [] 의존성, 환경 변수, 빌드 관련 코드 업데이트

### 반영 브랜치
ex) feat/login -&gt; dev

### 변경 사항
- 리뷰 가이드라인을 잘 작성하기 ( 변경사항 ) 
- 줄 변경 같은 단순한 변경사항이라도 표기하기 (ex : Just line change )
- 사용된 라이브러리 업데이트가 포함되어있다면 라이브럴리 릴리즈 노트 링크나 스크린샷 첨부하기
- 작성 중 [WiP] (Work in Progress)를 타이틀 앞에 추가하고, 만약 작업이 끝났으면 이를 제거하고 review-needed 태그를 설정하기 
- 리뷰를 반영하는 중에도 이 과정을 반복하여 명시해 주기
ex) 로그인 시, 구글 소셜 로그인 기능을 추가했습니다.

### 테스트 결과
ex) 베이스 브랜치에 포함되기 위한 코드는 모두 정상적으로 동작해야 합니다. 결과물에 대한 스크린샷, GIF, 혹은 라이브 데모가 가능하도록 샘플API를 첨부할 수도 있습니다.
```

### Issue 형식
- Issue 제목
```
[title] / body
```
```
### Issue 타입(하나 이상의 Issue 타입을 선택해주세요)
-[] 기능 추가
-[] 기능 삭제
-[] 버그 수정
-[] 의존성, 환경 변수, 빌드 관련 코드 업데이트

### 상세 내용
ex) Github 소셜 로그인 기능이 필요합니다.

### 예상 소요 시간
-[] `0.5h`
-[] `1h`
-[] `1.5h`
-[] `2h`
-[] `2.5h`
-[] `3h`

### 라벨
- 예상 소요 시간: `E: 1h`
- 그룹: `client`, `server`
- 긴급도: `High`, `Middle`, `Low`
```

### 변수 이름 - Camel-case
- clientLogin
### 파일 & 생성자 이름 - Pascal-case
- ClientSide
### node & npm 버전 통일
Node v16.15.0
NPM v8.5.5

### 의사소통 규칙
- 서로 간의 의견 존중과 존대 필수
- 상대방 의견에 이의시에는 근거를 제시

### 휴식 규칙
- 점심시간 (12:00 - 13:00)
- 저녁시간 (18:00 - 19:30)
- 하루 3번 최대 30분 팀원들에게 알리고 휴식

---
### Git 규칙
* feature 브랜치(branch)에서 작업
* dev에서 브치 생성
* main에 직접 푸쉬 X / Pull request O
* Pull request 생성 전 리베이스하는 동안 잠재적인 충동 제거
* 병합 후, 로컬과 원격에 있는 feature 브랜치 삭제
* feature 브랜치의 빌드 검사 / 코드 스타일 체크 등 모든 테스트 통과 검증 후 Pull request
* .gitignore 사용

