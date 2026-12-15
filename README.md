# practiceSecurity5 스프링부트 인증·인가 (76~112강)

- 수업: https://www.slog.gg/p/14181
- 참고 코드: [jhs512/p-14181-2](https://github.com/jhs512/p-14181-2)
- 시작점: [practiceSecurity4](https://github.com/smj0617/practiceSecurity4)의 `014` 커밋 상태 (53~75강 결과)

## 실행 방법

```powershell
./gradlew bootRun
```

- Swagger UI: http://localhost:8080/swagger-ui/index.html
- H2 콘솔: http://localhost:8080/h2-console (JDBC URL `jdbc:h2:./db_dev`, 사용자 `sa`, 비밀번호 없음)

## 진행 방식

강의 하나를 "커밋 하나 = 개념 하나"로 나눠 구현합니다. 커밋 메시지는 `002: …`처럼 번호를 이어서 매기고, 제목 끝에 강의 번호를 적습니다.
코드가 없는 강의는 커밋하지 않고 짧은 메모만 남깁니다.
커밋마다 무엇을 했는지와 결과 화면을 남깁니다. API가 바뀌면 Swagger UI 응답 화면, 동작이 그대로이면 커밋 변경점을 캡처합니다(`docs/images/`).

## 커밋 002: 액세스 토큰이 유효하면 DB 조회 없이 토큰 정보로 `Member`를 만든다 (77~84강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | 액세스 토큰이 유효하면 `memberService.findById(id)`(DB 조회) 대신 토큰의 `id`, `username`으로 `new Member(id, username)` |
| `src/main/java/com/back/domain/member/member/entity/Member.java` | `Member(int id, String username)` 생성자 추가 |
| `src/main/java/com/back/global/jpa/entity/BaseEntity.java` | `id`에 `@Setter(PROTECTED)` 추가(자식 클래스만 `setId` 가능)와 import 2줄 |
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | 81강 테스트 `t14`(헤더), `t15`(쿠키): `apiKey`가 틀려도 액세스 토큰이 유효하면 글 작성 성공. `Cookie` import |

76~80강과 82~83강은 코드가 없는 개념 강의라 아래에 메모로 남겼습니다. 81강은 테스트만 추가하는 강의(커밋 001 코드로도 이미 통과)라서, 진행 규칙대로 관련 코드 커밋인 84강과 합쳤습니다. 참고 코드는 84강을 두 커밋(`id`를 `protected`로 열고 `this.id = id` → 다시 `private`으로 두고 `@Setter(PROTECTED)`·`setId(id)`)으로 나눴는데, 최종 모양만 넣었습니다. 참고 코드의 84강 첫 커밋에는 `Member.java`의 `import lombok.Setter;` 삭제도 있지만, 이 저장소의 `Member.java`에는 그 import가 원래 없어서 해당 줄은 없습니다.

### 76강 메모: JWT 관련 지금까지 정리 (코드 커밋 없음)

76강은 60~75강에서 만든 JWT 액세스 토큰을 말로 다시 정리하는 강의라 코드가 바뀌지 않습니다.

| 강의의 말 | 우리 코드에서는 |
|---|---|
| 액세스 토큰 == JWT, 회원의 `id`(또는 `username`)가 들어 있다 | `AuthTokenService.genAccessToken(member)`가 `{"id": …, "username": …}`를 담아 발급 |
| 위조방지코드 == 서명(정보 + 시크릿 키) | `Ut.jwt.toString`의 `.signWith(secretKey)` (시크릿 키는 `custom.jwt.secretKey` 설정값) |
| JWT == base64Encode(서명이 붙은 정보) | `.compact()`가 `헤더.페이로드.서명`을 Base64URL로 이어 붙인 문자열을 만듦 |
| JWT 인증 == 인증(JWT, 시크릿 키) | `Ut.jwt.payload`의 `Jwts.parser().verifyWith(secretKey)…parseSignedClaims(jwtStr)` |

**JWT 인증 결과 세 가지**

| 결과 | 의미 | 우리 코드의 반응 |
|---|---|---|
| 1. 성공 | claims(payload: `id`, `username`)를 얻는다. 우리 시크릿 키로 만든 토큰이므로 안의 값은 **믿어도 된다** | `Ut.jwt.payload`가 `Map`을 돌려주고, `Rq.getActor()`가 그 `id`·`username`으로 회원 객체를 만듦(이 커밋부터) |
| 2. 실패(위조) | 우리 시크릿 키로 만든 토큰이 아니다. 해커가 내용을 바꾸면 서명이 맞지 않아 바로 들킨다 | `parseSignedClaims`가 `SignatureException`을 던지고 `catch`에서 `null` 반환 → `apiKey`로 인증 |
| 3. 실패(만료) | 만료 시간(`exp`)이 지났다 | `ExpiredJwtException` → 마찬가지로 `null` 반환 → `apiKey`로 인증 |

핵심은 **시크릿 키를 해커가 모르는 한 JWT는 위조할 수 없다**는 점입니다. 그래서 서버는 DB를 보지 않고 서명만 확인해도 "누가 보냈는지"를 믿을 수 있습니다. 이 커밋에서 `Rq.getActor()`가 바로 이 성질을 이용해 DB 조회를 없앱니다.

**76강 확인 질문**

- Q. 해커가 JWT 가운데 부분(payload)의 `id`를 1에서 2로 바꿔 보내면 어떻게 되나요?
  - A. payload가 바뀌면 서명을 다시 계산한 값이 원래 서명과 달라집니다. 시크릿 키가 없으니 맞는 서명을 새로 만들 수도 없습니다. 그래서 `Ut.jwt.payload`가 `null`을 돌려주고(결과 2), `getActor()`는 `apiKey`로만 인증합니다.
- Q. JWT 안의 `username`은 암호화되어 있나요?
  - A. 아닙니다. Base64URL은 인코딩일 뿐이라 누구나 풀어 볼 수 있습니다. 서명은 "조작을 막는 것"이지 "내용을 숨기는 것"이 아니므로, 비밀번호 같은 값은 넣으면 안 됩니다.

### 77강 메모: 액세스 토큰은 일찍 폐기할 수 없다 (코드 커밋 없음)

- 액세스 토큰을 만료 전에 못 쓰게 하려면 "블랙리스트"를 만들어 요청마다 DB에서 "이 토큰이 블랙리스트에 있나?"를 확인해야 합니다.
- 그러면 액세스 토큰의 가장 큰 장점인 **DB 없이 빠른 인증**이 사라집니다.
- 그래서 폐기하지 않고 **만료 시간을 짧게** 잡아 자연스럽게 못 쓰게 합니다. 탈취당해도 피해가 짧은 시간으로 제한됩니다. 우리 설정은 `custom.accessToken.expirationSeconds`(practiceSecurity4 커밋 012, 20분)입니다.

### 78강 메모: 리프레시 토큰이 필요한 이유 (코드 커밋 없음)

- 액세스 토큰은 금방 만료되는데, 그때마다 다시 로그인하면 불편합니다.
- 그래서 만료 시간이 긴 **리프레시 토큰**을 따로 주고, 액세스 토큰이 만료되면 리프레시 토큰으로 새 액세스 토큰을 받습니다. 우리 코드에서는 `apiKey`가 리프레시 토큰 역할입니다.
- 강의의 계산 문제(액세스 5분, 리프레시 20분, 1초에 한 번 요청, 0분에 로그인): 리프레시 토큰은 5·10·15·20분에 **4번** 쓰이고, 20분에 받은 액세스 토큰이 25분까지 살아 있으므로 **최대 25분** 로그인이 유지됩니다. 그동안 액세스 토큰은 25분 × 60초 = **1,500번** 쓰입니다.

### 79강 메모: 리프레시 토큰 다루는 방법 (코드 커밋 없음)

| 구분 | 정석 방법 | 강사 방법 (우리 코드) |
|---|---|---|
| 만료 기간 | 있음 | 없음 (`apiKey`는 무한) |
| 갱신 방식 | 액세스 토큰 갱신 때 리프레시 토큰도 새로 발급 | 액세스 토큰만 갱신 |
| 동시 요청 | 여러 요청이 동시에 갱신하면 꼬일 수 있음 | 꼬이지 않음 |
| 보안 / 난이도 | 더 좋음 / 어려움 | 적당(실무에서 충분) / 쉬움 |

### 80강 메모: 최대한 액세스 토큰을 쓰자 (코드 커밋 없음)

| 구분 | 액세스 토큰 | 리프레시 토큰(`apiKey`) |
|---|---|---|
| 만료 | 있음, 만료되면 갱신 | 없음 |
| 저장 위치 | 클라이언트 | 서버(DB)와 클라이언트 |
| 확인 속도 | 매우 빠름 (서명 계산만, DB 없음) | 느림 (DB 조회) |

그래서 요청이 오면 **액세스 토큰을 먼저** 보고, 안 될 때만 `apiKey`로 DB를 봅니다(practiceSecurity4 커밋 014의 `getActor` 순서).

### 81강: `apiKey`가 틀려도 액세스 토큰만 맞으면 성공한다 (테스트)

`getActor()`는 액세스 토큰이 유효하면 `apiKey`를 아예 확인하지 않습니다. `apiKey`는 "비어 있지 않은지"만 봅니다(`401-1`). 이것을 헤더와 쿠키 두 방식으로 테스트에 고정했습니다(`t14`, `t15`).

### 82~83강 메모: 토큰 인증인데 아직 DB를 본다, 그리고 트랜잭션 (코드 커밋 없음)

- 82강: 커밋 001 시점의 `getActor()`는 토큰이 유효해도 `memberService.findById(id)`로 `select … where id=?`를 실행했습니다(주석에 "임시코드"라고 적어 둔 부분). DB를 안 보려고 JWT를 쓰는 것인데 여전히 DB를 봅니다. 이것을 84강에서 고칩니다.
- 83강: 트랜잭션이 중첩되면(`@Transactional` 메서드가 또 다른 `@Transactional` 메서드를 부르면) **가장 바깥 트랜잭션 하나만** 실제로 동작합니다. 영속성 컨텍스트(엔티티를 잠깐 기억하는 공간)는 트랜잭션과 함께 생기고 함께 사라집니다. 그래서 컨트롤러의 `@Transactional` 안에서 `findById`를 하면 같은 영속성 컨텍스트가 회원 엔티티를 관리합니다. 84강에서는 이 과정을 거치지 않고 `new`로 회원 객체를 직접 만듭니다.

### 84강: 토큰 정보로 `Member`를 직접 만든다

- 토큰의 payload에는 이미 `id`와 `username`이 있습니다. 서명이 맞으면 이 두 값은 믿을 수 있으므로(76강) DB에 다시 물어볼 필요가 없습니다.
- 그래서 `new Member(id, username)`로 회원 객체를 만듭니다. JPA가 관리하는 엔티티가 아니고 **필드 두 개만 채워진 객체**입니다. `nickname`, `password`, `apiKey`, `createDate`는 `null`입니다.
- 그래도 지금 기능은 다 됩니다.
  - 글 작성: `Post`의 `author`는 `@ManyToOne`이라 저장할 때 `author`의 `id`만 FK로 씁니다.
  - 글 수정·삭제 권한 검사: `Post.checkActorCanModify`/`checkActorCanDelete`는 `author.equals(actor)`인데, `BaseEntity.equals`가 `id`만 비교합니다.
- 대신 **`id`, `username` 말고 다른 값을 쓰는 곳은 `null`이 나옵니다.** 아래 결과 화면의 `authorName: null`과, `GET /api/v1/members/me`의 `name: null`이 그렇습니다. 이 문제는 85강(작성자 이름)과 87강(내 정보 조회)에서 다룹니다.
- `MemberService.findById`는 이제 `Rq`에서 쓰지 않지만, 참고 코드처럼 그대로 두었습니다.

### 코드 상세 설명

> 줄 번호는 002 커밋 시점의 파일 기준입니다.

**`Rq.java`**

전 (001):

```java
50              if (payload != null) {
51                  int id = (int) payload.get("id");
52                  member = memberService.findById(id) // 임시코드, 추후 DB 조회 없이 회원객체 생성할 예정
53                          .orElse(null);
54              }
```

후 (002):

```java
50              if (payload != null) {
51                  int id = (int) payload.get("id");
52                  String username = (String) payload.get("username");
53
54                  member = new Member(id, username);
55              }
```

- **[51]** 바뀌지 않았습니다. 토큰 payload에서 `id`를 꺼냅니다.
- **[52]** 새 줄입니다. payload에서 `username`도 꺼냅니다. `payload`는 `Map<String, Object>`라 `(String)`으로 형변환합니다. 토큰을 만들 때(`AuthTokenService.genAccessToken`) `"username"` 키로 넣었으므로 항상 들어 있습니다.
- **[53]** 빈 줄입니다.
- **[54]** 전의 [52~53] 두 줄(`findById(id)` + `.orElse(null)`)을 대신합니다. DB에 묻지 않고 토큰의 두 값으로 `Member`를 바로 만듭니다. 그래서 `select … where id=?`가 사라집니다. 전에는 회원이 DB에서 지워졌으면 `null`이 되어 `apiKey`로 넘어갔지만, 이제는 토큰이 유효한 동안(만료 시간까지) 그 회원으로 인증됩니다. 액세스 토큰을 일찍 폐기할 수 없다는 77강 내용과 같은 성질입니다.
- 아래의 `member == null`(토큰 없음·무효)이면 `findByApiKey`로 찾는 부분은 그대로입니다. 줄이 하나 늘어 전 [57~61]이 [58~62]가 되었습니다.

**`Member.java`**

```java
22      public Member(int id, String username) {
23          setId(id);
24          this.username = username;
25      }
26
```

- **[22]** 새 생성자입니다. 토큰에서 꺼낸 두 값만 받습니다. 기존 `Member(String username, String password, String nickname)`(회원가입용)은 그 아래([27~32])에 그대로 있습니다.
- **[23]** `id`는 부모 `BaseEntity`의 `private` 필드라 `this.id = id`로는 접근할 수 없습니다. 그래서 `BaseEntity`에 만든 `protected` 세터 `setId`로 넣습니다.
- **[24]** `username`은 `Member` 자신의 필드라 바로 넣습니다.
- **[25]** 생성자 끝, **[26]** 다음 생성자와 사이의 빈 줄입니다.

**`BaseEntity.java`**

```java
 7  import lombok.Getter;
 8  import lombok.Setter;
...
16  import static jakarta.persistence.GenerationType.IDENTITY;
17  import static lombok.AccessLevel.PROTECTED;
...
23      @Id
24      @GeneratedValue(strategy = IDENTITY)
25      @Setter(PROTECTED)
26      private int id;
```

- **[8]** 롬복 `@Setter` import입니다.
- **[17]** `AccessLevel.PROTECTED`를 `PROTECTED`로 짧게 쓰려는 static import입니다.
- **[25]** 롬복이 `protected void setId(int id)`를 만들어 줍니다. `protected`라서 **자식 클래스(`Member`, `Post` 등)와 같은 패키지만** 부를 수 있고, 컨트롤러 같은 바깥 코드는 `id`를 바꿀 수 없습니다. 필드는 `private`으로 그대로 둡니다. 참고 코드의 첫 커밋처럼 필드 자체를 `protected`로 열면 자식이 `id`를 마음대로 읽고 쓸 수 있으므로, 세터 하나만 여는 쪽이 범위가 좁습니다.

**`ApiV1PostControllerTest.java`**

```java
 7  import jakarta.servlet.http.Cookie;
...
76      @Test
77      @DisplayName("글 작성, with wrong apiKey, with valid accessToken")
78      void t14() throws Exception {
79          Member actor = memberService.findByUsername("user1").get();
80          String actorAccessToken = memberService.genAccessToken(actor);
81
82          ResultActions resultActions = mvc
83                  .perform(
84                          post("/api/v1/posts")
85                                  .header("Authorization", "Bearer wrong-api-key " + actorAccessToken)
86                                  .contentType(MediaType.APPLICATION_JSON)
87                                  .content("""
88                                          {
89                                              "title": "제목",
90                                              "content": "내용"
91                                          }
92                                          """)
93                  )
94                  .andDo(print());
95
96          resultActions
97                  .andExpect(handler().handlerType(ApiV1PostController.class))
98                  .andExpect(handler().methodName("write"))
99                  .andExpect(status().isCreated());
100     }
101
102     @Test
103     @DisplayName("글 작성, with wrong apiKey cookie, with valid accessToken cookie")
104     void t15() throws Exception {
105         Member actor = memberService.findByUsername("user1").get();
106         String actorAccessToken = memberService.genAccessToken(actor);
107
108         ResultActions resultActions = mvc
109                 .perform(
110                         post("/api/v1/posts")
111                                 .cookie(
112                                         new Cookie("apiKey", "wrong-api-key"),
113                                         new Cookie("accessToken", actorAccessToken)
114                                 )
115                                 .contentType(MediaType.APPLICATION_JSON)
116                                 .content("""
117                                         {
118                                             "title": "제목",
119                                             "content": "내용"
120                                         }
121                                         """)
122                 )
123                 .andDo(print());
124
125         resultActions
126                 .andExpect(handler().handlerType(ApiV1PostController.class))
127                 .andExpect(handler().methodName("write"))
128                 .andExpect(status().isCreated());
129     }
130
```

- **[7]** 테스트 요청에 쿠키를 싣기 위한 서블릿 `Cookie` import입니다(`t15`).
- **[76~78]** 헤더 방식 테스트입니다. 이름은 참고 코드를 따라 `t14`입니다(기존 마지막 번호가 `t13`).
- **[79]** 샘플 회원 `user1`을 DB에서 가져옵니다. 토큰을 만들 재료일 뿐이고, 요청 인증과는 관계없습니다.
- **[80]** `user1`의 진짜 액세스 토큰을 만듭니다(`MemberService` → `AuthTokenService`).
- **[81]** 빈 줄입니다.
- **[82~84]** `POST /api/v1/posts`(글 작성) 요청을 만듭니다.
- **[85]** 핵심 줄입니다. `Bearer {apiKey} {accessToken}` 형식인데 `apiKey` 자리에 DB에 없는 `wrong-api-key`를 넣습니다. 토큰은 진짜입니다.
- **[86~92]** 제목·내용 JSON 본문입니다. 기존 `t1`과 같습니다.
- **[93~94]** 요청 끝, 요청과 응답을 콘솔에 출력합니다.
- **[95]** 빈 줄입니다.
- **[96~99]** `ApiV1PostController.write`가 처리하고 **201**이면 통과입니다. `apiKey`가 틀렸는데도 성공한다는 것이 이 테스트의 요점입니다. `apiKey`로 인증했다면 `401-3`이 나왔을 것입니다.
- **[100~101]** 메서드 끝과 빈 줄입니다.
- **[102~106]** 쿠키 방식 테스트 `t15`입니다. [105~106]은 [79~80]과 같습니다.
- **[107~110]** 빈 줄과 같은 글 작성 요청입니다.
- **[111~114]** 헤더 대신 쿠키 두 개를 보냅니다. 브라우저에서 로그인한 뒤의 상황(로그인 때 두 쿠키가 생김)과 같은데, `apiKey` 쿠키만 틀린 값입니다. `Authorization` 헤더가 없으므로 `getActor()`는 쿠키에서 두 값을 읽습니다.
- **[115~123]** 본문과 출력은 `t14`와 같습니다.
- **[124~129]** 빈 줄과 검증입니다. 마찬가지로 201이면 통과입니다.
- **[130]** 다음 테스트(`t7`)와 사이의 빈 줄입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (31개 = 커밋 001의 29개 + `t14`, `t15`). 두 새 테스트는 커밋 001 코드에서도 통과합니다(그때는 `findById`로 찾았을 뿐입니다). 이 커밋에서는 같은 결과를 DB 조회 없이 얻습니다.

**직접 확인** (`bootRun` 후 Swagger `Authorize`에 `wrong-api-key {user1 로그인으로 받은 accessToken}`을 넣고 `POST /api/v1/posts` 실행, 로그의 SQL 확인)

| | 전 (001) | 후 (002) |
|---|---|---|
| 응답 | 201, `authorName: "유저1"` | 201, `authorName: null` |
| SQL | `select … from member m1_0 where m1_0.id=?` 다음 `insert into post` | 회원 조회 없이 바로 `insert into post` |
| `GET /api/v1/members/me` (`Bearer user1 {토큰}`) | `name: "유저1"` | `id: 3`, `name: null`, `createDate: null` |
| `GET /api/v1/members/me` (`Bearer user1`, 토큰 없음) | `name: "유저1"` | `name: "유저1"` (전처럼 `apiKey`로 DB 조회) |

**결과 화면**

전 (001): `findById`로 DB에서 찾은 회원이라 `authorName`이 `"유저1"`

![002 전](docs/images/002-write-before.png)

후 (002): 토큰의 `id`, `username`만으로 만든 회원이라 `authorId`는 3으로 같지만 `authorName`(닉네임)은 `null`

![002 후](docs/images/002-write.png)

### 확인 질문과 답

- Q. 왜 `Member`에 `setId`를 `public`으로 만들지 않나요?
  - A. `id`는 DB가 정하는 값이라 아무 데서나 바꾸면 안 됩니다. `protected`면 `Member` 같은 자식 클래스 안에서만 부를 수 있어서, "토큰으로 회원 객체를 만드는" 이 생성자 같은 특별한 경우에만 씁니다.
- Q. 토큰으로 만든 `Member`로 글을 쓰면 DB의 `post.author_id`는 제대로 들어가나요?
  - A. 들어갑니다. `@ManyToOne`은 저장할 때 상대 객체의 `id`만 FK로 씁니다. 결과 화면의 `authorId: 3`이 그 값입니다.
- Q. 회원을 DB에서 지웠는데 그 회원의 액세스 토큰이 아직 만료 전이면요?
  - A. 이제는 DB를 보지 않으므로 만료될 때까지 그 회원으로 인증됩니다. 77강에서 말한 "액세스 토큰은 일찍 폐기할 수 없다"는 성질이고, 그래서 만료 시간을 짧게 잡습니다.
- Q. `authorName: null`은 버그인가요?
  - A. 이 커밋의 한계입니다. 토큰에 닉네임이 없어서 생깁니다. 85강에서 작성자 이름 문제를, 87강에서 내 정보 조회 문제를 다룹니다.

## 커밋 003: 액세스 토큰에 `name` 추가, 내 정보 조회는 DB에서 (85~87강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/service/AuthTokenService.java` | 토큰을 만들 때 `name`(닉네임)도 넣고, 꺼낼 때도 `name`을 돌려줌 |
| `src/main/java/com/back/domain/member/member/entity/Member.java` | 토큰용 생성자가 `name`도 받음(`Member(int id, String username, String name)`), `setName` 추가 |
| `src/main/java/com/back/global/rq/Rq.java` | payload의 `name`까지 넣어 `new Member(id, username, name)` |
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | `me()`는 `rq.getActor()`의 `id`로 DB에서 회원을 다시 찾음 |
| `src/test/java/com/back/domain/member/member/service/AuthTokenServiceTest.java` | `t4`가 payload에 `name`도 있는지 확인 |

참고 코드는 85강(글 작성에서 `findById`), 86강 세 커밋(테스트 → `AuthTokenService` → `Member`·`Rq`·글 작성 원복), 87강(`me()`에서 `findById`)으로 나눴습니다.
- 85강 코드는 86강 마지막 커밋에서 그대로 되돌아가므로 넣지 않고 메모로만 남겼습니다.
- 86강 세 커밋은 "토큰에 `name` 추가"라는 개념 하나라 합쳤습니다.
- 87강은 한 줄만 바뀌는 커밋이라, 진행 규칙대로 같은 문제(토큰으로 만든 회원에 빈 값이 있음)를 다루는 이 커밋에 합쳤습니다.

### 85강 메모: 글 작성 응답의 작성자 이름 (코드는 86강에서 되돌아감)

- 커밋 002 뒤로 글 작성 응답의 `authorName`이 `null`이 되었습니다. 토큰으로 만든 `Member`에는 닉네임이 없기 때문입니다.
- 강사는 먼저 글 작성 컨트롤러에서 `memberService.findById(rq.getActor().getId()).get()`으로 DB에서 회원을 다시 찾아 해결했습니다. 그런데 이렇게 하면 커밋 002에서 없앤 DB 조회가 다시 생깁니다.
- **쿠키에 액세스 토큰을 담는다면 claims를 많이 넣으면 왜 안 좋을까?** 쿠키는 **모든 요청에 자동으로** 실립니다. claims가 많을수록 토큰이 길어지고, 요청마다 주고받는 데이터가 늘어납니다. 그래서 꼭 필요한 정보만 넣습니다.

### 86강: `name`까지는 토큰에 넣는 것이 가성비가 좋다

- 이름(닉네임)은 글·댓글 응답의 작성자 표시처럼 **거의 모든 곳에서** 쓰입니다. 그래서 토큰이 조금 길어지는 대신 `name`을 넣어 DB 조회를 아끼는 편이 낫다는 판단입니다.
- 그래서 85강의 `findById`를 되돌리고, 글 작성은 다시 `rq.getActor()`만 씁니다. 이 저장소는 85강 코드를 넣지 않았으므로 `ApiV1PostController.java`는 바뀌지 않습니다.
- **주의(강의 내용)**: 쿼리를 줄이려는 강박을 갖지 않습니다. "정보 표현"(클라이언트와의 약속)과 "쿼리 횟수 줄이기"가 부딪히면 **무조건 정보 표현**을 따릅니다. 쿼리가 몇 번 더 실행되는 것은 큰 문제가 아니고, 각 쿼리를 최적화하면 됩니다.

### 87강: 내 정보 조회처럼 최신성이 중요하면 DB를 본다

- 토큰의 값은 **발급할 때의 값**입니다. 사용자가 닉네임을 바꿔도 토큰이 만료될 때까지는 예전 닉네임이 들어 있습니다. 또 토큰에는 `createDate`, `modifyDate`가 없습니다(커밋 002 결과에서 `null`).
- 내 정보 조회는 화면에 "지금 내 정보"를 보여 주는 API라, 이런 차이가 있으면 안 됩니다. 그래서 `me()`는 토큰으로 **누구인지(`id`)만** 알아내고, 정보 자체는 DB에서 가져옵니다.

### 코드 상세 설명

> 줄 번호는 003 커밋 시점의 파일 기준입니다.

**`AuthTokenService.java`**

전 (002):

```java
18      String genAccessToken(Member member) {
19          long id = member.getId();
20          String username = member.getUsername();
21
22          return Ut.jwt.toString(
23                  secret,
24                  expireSeconds,
25                  Map.of("id", id, "username", username)
26          );
27      }
...
34          int id = (int) parsedPayload.get("id");
35          String username = (String) parsedPayload.get("username");
36
37          return Map.of("id", id, "username", username);
```

후 (003):

```java
18      String genAccessToken(Member member) {
19          long id = member.getId();
20          String username = member.getUsername();
21          String name = member.getName();
22
23          return Ut.jwt.toString(
24                  secret,
25                  expireSeconds,
26                  Map.of("id", id, "username", username, "name", name)
27          );
28      }
...
35          int id = (int) parsedPayload.get("id");
36          String username = (String) parsedPayload.get("username");
37          String name = (String) parsedPayload.get("name");
38
39          return Map.of("id", id, "username", username, "name", name);
```

- **[21]** 새 줄입니다. 회원의 이름을 꺼냅니다. `getName()`은 `nickname`을 돌려줍니다.
- **[26]** 전의 [25]입니다. 토큰 claims에 `"name"`을 하나 더 넣습니다. 토큰을 디코딩하면 payload에 `"name":"유저1"`이 보입니다.
- **[37]** 새 줄입니다. 검증을 통과한 payload에서 `name`을 꺼냅니다.
- **[39]** 전의 [37]입니다. 돌려주는 `Map`에 `name`을 더합니다. 이 `Map`을 `Rq`가 받습니다.
- 위에 줄이 하나 생겨 `payload` 메서드 전체가 한 줄씩 밀렸습니다(전 [29~38] → 후 [30~40]).

**`Member.java`**

전 (002):

```java
22      public Member(int id, String username) {
23          setId(id);
24          this.username = username;
25      }
```

후 (003):

```java
22      public Member(int id, String username, String name) {
23          setId(id);
24          this.username = username;
25          setName(name);
26      }
...
35      public String getName() {
36          return nickname;
37      }
38
39      public void setName(String name) {
40          this.nickname = name;
41      }
42
```

- **[22]** 토큰용 생성자가 세 번째 인자 `name`을 받습니다.
- **[25]** 새 줄입니다. 받은 이름을 `setName`으로 넣습니다.
- **[39~41]** 새 메서드입니다. 이 클래스는 바깥에서 "이름"(`getName`)이라고 부르지만 필드 이름은 `nickname`입니다. 그래서 `getName`과 짝이 맞게 `setName`을 만들어 `nickname`에 넣습니다. 생성자에서 `this.nickname = name`이라고 직접 쓰지 않고 `setName`을 쓰는 것은, "이름"이라는 개념을 `getName`/`setName` 한 쌍으로 다루려는 강사의 방식입니다.
- **[42]** 다음 메서드(`modifyApiKey`)와 사이의 빈 줄입니다.

**`Rq.java`**

전 (002):

```java
52                  String username = (String) payload.get("username");
53
54                  member = new Member(id, username);
```

후 (003):

```java
52                  String username = (String) payload.get("username");
53                  String name = (String) payload.get("name");
54
55                  member = new Member(id, username, name);
```

- **[53]** 새 줄입니다. payload에서 `name`을 꺼냅니다(`AuthTokenService.payload`의 [39]에서 넣은 값).
- **[55]** 전의 [54]입니다. 이름까지 넣어 회원 객체를 만듭니다. 이제 글 작성 응답의 `authorName`이 다시 채워지고, 여전히 회원 조회 SQL은 없습니다.

**`ApiV1MemberController.java`**

전 (002):

```java
121         Member actor = rq.getActor();
```

후 (003):

```java
121         Member actor = memberService.findById(rq.getActor().getId()).get();
```

- **[121]** `rq.getActor()`로 **누구인지**만 확인하고(`getId()`), 그 `id`로 DB에서 회원을 다시 찾습니다. 그래서 응답의 `name`, `createDate`, `modifyDate`가 항상 DB의 최신 값입니다. `getActor()`가 이미 인증을 통과시킨 회원이라 DB에 있다고 보고 `.get()`을 씁니다.
- `memberService`는 이 컨트롤러에 이미 주입되어 있어서(로그인·회원가입에서 사용) 필드나 import는 추가하지 않았습니다.

**`AuthTokenServiceTest.java`**

전 (002):

```java
124                         Map.of(
125                                 "id", memberUser1.getId(),
126                                 "username", memberUser1.getUsername()
127                         )
```

후 (003):

```java
124                         Map.of(
125                                 "id", memberUser1.getId(),
126                                 "username", memberUser1.getUsername(),
127                                 "name", memberUser1.getName()
128                         )
```

- **[126]** 뒤에 항목이 하나 더 생겨 끝에 쉼표가 붙었습니다.
- **[127]** 새 줄입니다. 토큰에서 꺼낸 payload에 `"name": "유저1"`도 들어 있는지 확인합니다(`containsAllEntriesOf`).

**테스트 결과**: `./gradlew test` 전체 통과 (31개, 개수는 그대로이고 `AuthTokenServiceTest.t4`의 확인 항목이 늘었습니다).

**직접 확인** (`bootRun` 후 Swagger `Authorize`에 값을 넣고 실행, 로그의 SQL 확인)

| 요청 | 전 (002) | 후 (003) | 후: 회원 조회 SQL |
|---|---|---|---|
| `POST /api/v1/posts` (`wrong-api-key {토큰}`) | 201, `authorName: null` | 201, `authorName: "유저1"` | 없음 (바로 `insert into post`) |
| `GET /api/v1/members/me` (`user1 {토큰}`) | `name`, `createDate`, `modifyDate` 모두 `null`, 메시지 `null님의 정보입니다.` | 모두 채워짐, `유저1님의 정보입니다.` | `where m1_0.id=?` 한 번 |

**결과 화면**

글 작성, 전 (002): `authorName`이 `null` (커밋 002의 결과 화면과 같음)

![003 글 작성 전](docs/images/002-write.png)

글 작성, 후 (003): 토큰의 `name`으로 `authorName`이 `"유저1"`

![003 글 작성 후](docs/images/003-write.png)

내 정보, 전 (002): 토큰으로 만든 회원이라 `name`, `createDate`, `modifyDate`가 `null`

![003 내 정보 전](docs/images/003-me-before.png)

내 정보, 후 (003): DB에서 다시 찾아서 모든 값이 채워짐

![003 내 정보 후](docs/images/003-me.png)

### 확인 질문과 답

- Q. 그러면 `createDate`도 토큰에 넣으면 내 정보 조회에서 DB를 안 봐도 되지 않나요?
  - A. 넣을 수는 있지만, 토큰 값은 발급 시점에 고정됩니다. 닉네임을 바꾼 직후 내 정보 화면에 예전 이름이 나오면 안 되므로, 최신성이 중요한 API는 DB를 봅니다(87강). 그리고 claims가 늘면 쿠키로 오가는 데이터도 늘어납니다(85강).
- Q. 글 작성 응답의 `authorName`도 토큰 값이면 닉네임을 바꾼 직후 예전 이름이 나오지 않나요?
  - A. 그렇습니다. 그래도 작성자 이름은 잠깐 예전 값이어도 괜찮다고 보고, 거의 모든 요청에서 DB 조회를 아끼는 쪽을 택한 것입니다(86강의 "가성비"). 토큰이 만료되어 새로 발급되면 새 이름이 들어갑니다.
- Q. 이 커밋 전에 발급받은(`name`이 없는) 토큰을 쿠키에 가진 채로 요청하면요?
  - A. `AuthTokenService.payload`의 [37]에서 `name`이 `null`이 되고, [39]의 `Map.of`는 `null` 값을 허용하지 않아 `NullPointerException`이 납니다. 이 예외는 `Ut.jwt.payload`의 `try` 밖이라 잡히지 않습니다. 개발 중에만 생기는 상황이고, 다시 로그인하면 새 토큰을 받으므로 참고 코드대로 두었습니다. 같은 이유로 닉네임이 `null`인 회원은 토큰 발급([26])에서 실패하지만, 지금은 회원가입 때 닉네임이 항상 들어갑니다.

## 커밋 004: 액세스 토큰이 만료·무효면 `apiKey`로 인증하고 새 액세스 토큰을 재발급 (88~89강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | 액세스 토큰을 보냈는데 무효(만료·위조)라서 `apiKey`로 인증했으면, 새 액세스 토큰을 만들어 `accessToken` 쿠키와 `Authorization` 응답 헤더에 실음. 응답 헤더를 쓰는 `setHeader` 추가 |
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | `t6`: 틀린 액세스 토큰 + 올바른 `apiKey`로 `/me`를 부르면 새 토큰이 쿠키와 헤더에 같은 값으로 옴. hamcrest import 2줄 |

참고 코드는 88강을 두 커밋(테스트 → 구현)으로 나눴는데, 테스트만 있는 커밋이라 진행 규칙대로 구현과 합쳤습니다. 참고 코드의 테스트 이름은 `t7`이지만, 이 저장소에는 `t6`이 없어서 `t6`으로 붙였습니다. 89강은 만료 시간을 10초로 줄였다가(`#{10}`) 다시 20분(`#{60*20}`)으로 되돌리는 두 커밋이라 최종 코드 변화가 없습니다. 그래서 설정 파일은 고치지 않고, 실행 인자(`--custom.accessToken.expirationSeconds=10`)로 10초를 줘서 직접 확인만 했습니다.

### 88강: 액세스 토큰 갱신을 누가 하나

| 방식 | 어떻게 | 장단점 |
|---|---|---|
| 프론트가 갱신 | 요청 → 401이면 `apiKey`로 새 토큰 발급 API 호출 → 원래 요청 재시도 | 요청마다 만료 대비와 재시도 코드를 짜야 해서 **매우 불편** |
| 백엔드가 갱신 v1 (`Authorization` 헤더) | 요청마다 `Bearer {apiKey} {accessToken}`을 보냄. 토큰이 무효면 백엔드가 `apiKey`로 인증하고 **응답 헤더 `Authorization`에 새 토큰**을 실어 줌 | 요청이 토큰 만료로 실패하지 않음. 프론트는 응답 헤더를 보고 저장된 토큰만 바꾸면 됨 |
| 백엔드가 갱신 v2 (쿠키) | 쿠키가 알아서 따라감. 토큰이 무효면 백엔드가 **`Set-Cookie`로 새 `accessToken` 쿠키**를 내려 줌 | 프론트가 할 일이 거의 없음. 토큰을 `localStorage`에 두지 않아도 되고, HttpOnly 쿠키라 자바스크립트로 훔칠 수 없어 **안전하고 편함** |

이 커밋은 v1과 v2를 **둘 다** 합니다(새 토큰을 쿠키와 응답 헤더에 같이 실음). 강의의 Postman 스크립트(응답 헤더의 새 토큰으로 변수 교체)는 이 저장소에서 다루지 않습니다.

### 89강: 정말 만료되면 재발급되나

만료 시간을 10초로 줄이고, 로그인 → 11초 대기 → `GET /api/v1/members/me`를 호출합니다. 만료된 토큰이라 `apiKey`로 인증되고, 응답 헤더에 새 토큰이 옵니다(아래 결과 화면). 확인한 뒤 만료 시간은 20분으로 되돌립니다(이 저장소는 설정 파일을 바꾸지 않았으므로 되돌릴 것도 없습니다).

### 코드 상세 설명

> 줄 번호는 004 커밋 시점의 파일 기준입니다.

**`Rq.java`**

전 (003):

```java
45          Member member = null;
46
47          if (!accessToken.isBlank()) {
48              Map<String, Object> payload = memberService.payload(accessToken);
49
50              if (payload != null) {
51                  int id = (int) payload.get("id");
52                  String username = (String) payload.get("username");
53                  String name = (String) payload.get("name");
54
55                  member = new Member(id, username, name);
56              }
57          }
58
59          if (member == null) {
60              member = memberService
61                      .findByApiKey(apiKey)
62                      .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
63          }
64
65          return member;
66      }
```

후 (004):

```java
45          Member member = null;
46          boolean isAccessTokenExists = !accessToken.isBlank();
47          boolean isAccessTokenValid = false;
48
49          if (isAccessTokenExists) {
50              Map<String, Object> payload = memberService.payload(accessToken);
51
52              if (payload != null) {
53                  int id = (int) payload.get("id");
54                  String username = (String) payload.get("username");
55                  String name = (String) payload.get("name");
56
57                  member = new Member(id, username, name);
58
59                  isAccessTokenValid = true;
60              }
61          }
62
63          if (member == null) {
64              member = memberService
65                      .findByApiKey(apiKey)
66                      .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
67          }
68
69          if (isAccessTokenExists && !isAccessTokenValid) {
70              String actorAccessToken = memberService.genAccessToken(member);
71
72              setCookie("accessToken", actorAccessToken);
73              setHeader("Authorization", actorAccessToken);
74          }
75
76          return member;
77      }
```

- **[46]** 새 줄입니다. "액세스 토큰을 보냈는가"를 변수에 담습니다. 전에는 [47]의 `if` 조건에 바로 썼는데, [69]에서 한 번 더 써야 해서 이름을 붙였습니다.
- **[47]** 새 줄입니다. "액세스 토큰이 유효했는가"입니다. 처음에는 `false`로 두고, 검증을 통과하면 [59]에서 `true`로 바꿉니다.
- **[49]** 전의 [47] `if (!accessToken.isBlank())`와 같은 뜻을 [46]의 변수로 씁니다.
- **[50~57]** 바뀌지 않았습니다(줄 번호만 2씩 밀림). 토큰을 검증하고 유효하면 회원 객체를 만듭니다.
- **[58]** 빈 줄입니다.
- **[59]** 새 줄입니다. 여기까지 왔으면 토큰이 유효했다는 뜻이라 `true`로 바꿉니다.
- **[63~67]** 바뀌지 않았습니다. 토큰이 없거나 무효면 `apiKey`로 DB에서 찾고, 없으면 `401-3`입니다.
- **[68]** 빈 줄입니다.
- **[69]** 새 블록의 조건입니다. **토큰을 보냈는데(`isAccessTokenExists`) 무효였을 때(`!isAccessTokenValid`)만** 재발급합니다. 여기까지 왔다면 [63~67]에서 `apiKey`로 인증에 성공했다는 뜻입니다(실패했으면 `401-3` 예외로 이미 나감).
  - 토큰이 유효하면: 재발급할 필요가 없습니다.
  - 토큰을 아예 안 보냈으면(`Bearer user1`처럼 `apiKey`만): 이 클라이언트는 토큰을 쓰지 않는 것으로 보고 재발급하지 않습니다.
- **[70]** `apiKey`로 찾은 회원(DB에서 가져온 진짜 엔티티)으로 새 액세스 토큰을 만듭니다. `id`, `username`, `name`이 다 들어갑니다(커밋 003).
- **[71]** 빈 줄입니다.
- **[72]** 새 토큰을 `accessToken` 쿠키로 내려 줍니다(v2 방식). 기존 `setCookie`라서 `Path=/`, `HttpOnly`가 붙고, 브라우저는 다음 요청부터 새 쿠키를 보냅니다.
- **[73]** 같은 토큰을 응답 헤더 `Authorization`에도 싣습니다(v1 방식). 헤더로 토큰을 보내는 클라이언트(앱 등)는 이 값으로 저장된 토큰을 바꿉니다. 값은 `Bearer ` 없이 토큰 문자열만입니다.
- **[74~75]** 블록 끝과 빈 줄입니다. **[76]** 회원을 돌려주는 것은 전과 같습니다.

후 (004), 새 메서드:

```java
86      private void setHeader(String name, String value) {
87          if (value == null) value = "";
88
89          if (value.isBlank()) {
90              resp.setHeader(name, "");
91          } else {
92              resp.setHeader(name, value);
93          }
94      }
95
```

- **[86]** 응답 헤더를 쓰는 메서드입니다. `Rq` 안에서만 쓰므로 `private`입니다. 바로 위 `getHeader`([79~84])와 짝입니다.
- **[87]** `null`이 오면 빈 문자열로 바꿔, 아래에서 `null` 검사를 따로 하지 않게 합니다(`setCookie`와 같은 방식).
- **[88]** 빈 줄입니다.
- **[89~90]** 값이 비었으면 헤더를 빈 값으로 둡니다.
- **[91~93]** 아니면 받은 값을 그대로 씁니다. `setHeader`는 같은 이름의 헤더가 있으면 덮어씁니다. 지금은 [89~93]의 두 갈래가 결국 같은 일을 하지만, `setCookie`처럼 "빈 값이면 특별 처리" 자리를 미리 나눠 둔 참고 코드 모양 그대로입니다.
- **[94~95]** 메서드 끝과 빈 줄입니다.

**`ApiV1MemberControllerTest.java`**

```java
19  import static org.hamcrest.Matchers.blankOrNullString;
20  import static org.hamcrest.Matchers.not;
...
199
200     @Test
201     @DisplayName("엑세스 토큰이 만료되었거나 유효하지 않다면 apiKey를 통해서 재발급")
202     void t6() throws Exception {
203         Member actor = memberService.findByUsername("user1").get();
204         String actorApiKey = actor.getApiKey();
205
206         ResultActions resultActions = mvc
207                 .perform(
208                         get("/api/v1/members/me")
209                                 .header("Authorization", "Bearer " + actorApiKey + " wrong-access-token")
210                 )
211                 .andDo(print());
212
213         resultActions
214                 .andExpect(handler().handlerType(ApiV1MemberController.class))
215                 .andExpect(handler().methodName("me"))
216                 .andExpect(status().isOk())
217                 .andExpect(header().string("Authorization", not(blankOrNullString())))
218                 .andExpect(
219                         result -> {
220                             Cookie accessTokenCookie = result.getResponse().getCookie("accessToken");
221                             assertThat(accessTokenCookie.getValue()).isNotBlank();
222                             assertThat(accessTokenCookie.getPath()).isEqualTo("/");
223                             assertThat(accessTokenCookie.isHttpOnly()).isTrue();
224
225                             String headerAuthorization = result.getResponse().getHeader("Authorization");
226                             assertThat(headerAuthorization).isNotBlank();
227
228                             assertThat(headerAuthorization).isEqualTo(accessTokenCookie.getValue());
229                         }
230                 );
231     }
```

- **[19~20]** hamcrest 매처 import입니다. [217]에서 `not(blankOrNullString())`("비어 있지 않고 `null`도 아님")으로 씁니다.
- **[199]** 앞 테스트(`t5`)와 사이의 빈 줄입니다.
- **[200~202]** 새 테스트 `t6`입니다.
- **[203~204]** `user1`과 그의 진짜 `apiKey`를 가져옵니다.
- **[205]** 빈 줄입니다.
- **[206~208]** `GET /api/v1/members/me` 요청을 만듭니다.
- **[209]** 핵심 줄입니다. `apiKey`는 진짜, 액세스 토큰 자리에는 `wrong-access-token`이라는 무효 값을 넣습니다. 만료된 토큰과 같은 상황입니다(둘 다 `Ut.jwt.payload`가 `null`).
- **[210~212]** 요청 끝, 출력, 빈 줄입니다.
- **[213~216]** `me`가 처리하고 200이면 됩니다. 토큰이 무효여도 `apiKey`로 인증되어 **요청이 실패하지 않습니다.**
- **[217]** 응답 헤더 `Authorization`에 값이 있어야 합니다([73]).
- **[218~219]** 응답을 직접 꺼내 보는 검증입니다.
- **[220~223]** 응답의 `accessToken` 쿠키가 값이 있고, `Path=/`, `HttpOnly`인지 확인합니다([72]).
- **[224]** 빈 줄입니다.
- **[225~226]** 응답 헤더 `Authorization` 값을 꺼내고 비어 있지 않은지 확인합니다.
- **[227]** 빈 줄입니다.
- **[228]** 쿠키와 헤더에 **같은 토큰**이 실렸는지 확인합니다([70]에서 만든 하나를 두 곳에 실었으므로).
- **[229~231]** 람다, `andExpect`, 메서드 끝입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (32개 = 31개 + `t6`).

**직접 확인** (`bootRun`에 `--custom.accessToken.expirationSeconds=10`을 주고 실행 → `user1` 로그인으로 토큰 받기 → 11초 대기 → Swagger `Authorize`에 `user1 {만료된 토큰}` → `GET /api/v1/members/me`)

| | 전 (003) | 후 (004) |
|---|---|---|
| 응답 코드 | 200 (`apiKey`로 인증) | 200 (`apiKey`로 인증) |
| 응답 헤더 `authorization` | 없음 | 새 액세스 토큰 |
| 응답 `Set-Cookie` | 없음 | `accessToken=새 토큰; Path=/; HttpOnly` (Swagger 화면에는 브라우저가 숨겨서 안 보임, 테스트 [220~223]으로 확인) |

**결과 화면**

전 (003): 만료된 토큰이라 `apiKey`로 인증은 되지만 새 토큰은 없음. 클라이언트는 계속 만료된 토큰을 보내고, 매번 `apiKey`로 DB를 조회하게 됨

![004 전](docs/images/004-me-before.png)

후 (004): 응답 헤더에 `authorization: eyJ…`(새 액세스 토큰)가 옴

![004 후](docs/images/004-me.png)

### 확인 질문과 답

- Q. 재발급이 없으면(커밋 003) 무엇이 문제였나요?
  - A. 요청은 `apiKey` 덕분에 성공하지만, 클라이언트는 만료된 토큰을 계속 보내고 서버는 매번 `findByApiKey`로 DB를 봅니다. 액세스 토큰을 쓰는 이유(DB 없는 빠른 인증)가 사라집니다. 재발급하면 다음 요청부터 다시 토큰으로 인증됩니다.
- Q. 토큰을 아예 안 보내고 `apiKey`만 보내면 재발급되나요?
  - A. 안 됩니다. [69]의 조건이 `isAccessTokenExists && !isAccessTokenValid`라서 "토큰을 보냈는데 무효"일 때만 재발급합니다.
- Q. 왜 쿠키와 응답 헤더 두 곳에 다 싣나요?
  - A. 클라이언트마다 토큰을 보내는 방식이 다르기 때문입니다. 브라우저(쿠키 방식)는 `Set-Cookie`로 자동 교체되고, 헤더로 보내는 클라이언트는 응답 헤더 `Authorization`을 보고 직접 교체합니다.

## 커밋 005: 관리자용 회원 다건조회 API `GET /api/v1/adm/members` (90강)

여기부터 4부(스프링 시큐리티)입니다.

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1AdmMemberController.java` | 새 파일. 관리자용 회원 컨트롤러, 회원 전체를 돌려주는 `getItems()` |
| `src/main/java/com/back/domain/member/member/dto/MemberWithUsernameDto.java` | 새 파일. `MemberDto`에 `username`을 더한 응답 DTO |
| `src/main/java/com/back/domain/member/member/service/MemberService.java` | `findAll()`과 `List` import 추가 |
| `src/test/java/com/back/domain/member/member/controller/ApiV1AdmMemberControllerTest.java` | 새 파일. 다건조회 테스트 `t1` |

참고 코드는 90강을 세 커밋(`MemberDto`로 구현 → `MemberWithUsernameDto`로 교체 → 테스트 추가)으로 나눴는데, "관리자용 다건조회 API"라는 개념 하나라 최종 모양으로 합쳤습니다. 참고 코드의 컨트롤러는 `package` 줄 뒤에 빈 줄이 두 개인데, 하나로 썼습니다.

### 이 API는 아직 아무나 부를 수 있다

- 이 커밋의 `getItems()`에는 **인증도 인가도 없습니다.** 로그인하지 않아도, 일반 회원(`user1`)이어도 회원 전체 목록이 나옵니다(아래 결과 화면은 `user1`로 부른 것입니다). 관리자만 쓰게 막는 것은 93강에서 합니다.
- 스프링 시큐리티 없이 막으려면 강의 예시처럼 **엔드포인트마다** 아래 코드를 넣어야 합니다. 관리자 API가 늘어날수록 같은 코드가 반복됩니다. 이 반복을 없애 주는 것이 스프링 시큐리티입니다(강의 예시일 뿐, 이 커밋에는 넣지 않았습니다).

```java
Member actor = rq.getActor();     // 인증: 너는 누구니?
if (!actor.isAdmin())             // 인가: 너는 여기 들어올 수 있니?
    throw new ServiceException("403-1", "관리자만 접근 가능합니다.");
```

### 90강 메모: 스프링 시큐리티가 말하는 인증·인가·로그인

| 용어 | 뜻 | 질문으로 말하면 |
|---|---|---|
| 인증 | 매 요청마다 요청의 인증 정보(`apiKey`, 액세스 토큰)가 유효한지 보고, **보낸 사람이 누구인지** 알아내는 것. 지금의 `rq.getActor()` | "이 요청을 보낸 너는 누구니?" |
| 인가 | 인증이 끝난 뒤, 그 사람이 **이 URL(API 엔드포인트)에 들어갈 권한**이 있는지 보는 것 | "네가 누군지는 알겠는데, 네 권한으로 여기 들어갈 수 있니?" |
| 로그인 | 클라이언트가 `username`, `password`를 보내 **인증 정보를 받아 가는** 것. 지금의 `POST /api/v1/members/login` | 인증과는 완전히 다른 일 |

- 글 수정 때 "요청한 사람이 작성자인가"를 보는 `Post.checkActorCanModify`도 넓은 의미의 인가지만, **스프링 시큐리티가 말하는 인가는 엔드포인트 접근 권한뿐**입니다. 그래서 시큐리티의 인가만으로 모든 인가를 대신할 수는 없습니다.

### 코드 상세 설명

> 줄 번호는 005 커밋 시점의 파일 기준입니다.

**`ApiV1AdmMemberController.java`** (새 파일)

```java
 1  package com.back.domain.member.member.controller;
 2
 3  import com.back.domain.member.member.dto.MemberWithUsernameDto;
 4  import com.back.domain.member.member.entity.Member;
 5  import com.back.domain.member.member.service.MemberService;
 6  import io.swagger.v3.oas.annotations.security.SecurityRequirement;
 7  import io.swagger.v3.oas.annotations.tags.Tag;
 8  import lombok.RequiredArgsConstructor;
 9  import org.springframework.transaction.annotation.Transactional;
10  import org.springframework.web.bind.annotation.GetMapping;
11  import org.springframework.web.bind.annotation.RequestMapping;
12  import org.springframework.web.bind.annotation.RestController;
13
14  import java.util.List;
15
16  @RestController
17  @RequestMapping("/api/v1/adm/members")
18  @RequiredArgsConstructor
19  @Tag(name = "ApiV1AdmMemberController", description = "관리자용 API 회원 컨트롤러")
20  @SecurityRequirement(name = "bearerAuth")
21  public class ApiV1AdmMemberController {
22      private final MemberService memberService;
23
24      @GetMapping
25      @Transactional(readOnly = true)
26      public List<MemberWithUsernameDto> getItems() {
27          List<Member> members = memberService.findAll();
28
29          return members.stream()
30                  .map(MemberWithUsernameDto::new)
31                  .toList();
32      }
33  }
```

- **[1]** 일반 회원 컨트롤러(`ApiV1MemberController`)와 같은 패키지입니다.
- **[2]** 빈 줄입니다.
- **[3~12]** 아래에서 쓰는 클래스들의 import입니다. 응답 DTO([3]), 엔티티([4]), 서비스([5]), Swagger 어노테이션([6~7]), 롬복([8]), 트랜잭션([9]), 스프링 웹 어노테이션([10~12])입니다.
- **[13]** 빈 줄, **[14]** `List` import, **[15]** 빈 줄입니다.
- **[16]** JSON을 돌려주는 REST 컨트롤러입니다.
- **[17]** 이 컨트롤러의 모든 주소는 `/api/v1/adm/members`로 시작합니다. 중간의 `adm`이 "관리자용"이라는 표시입니다. 주소만 봐도 관리자 API인지 알 수 있습니다.
- **[18]** `final` 필드([22])를 받는 생성자를 롬복이 만들어 줍니다(생성자 주입).
- **[19]** Swagger UI에서 이 컨트롤러의 API를 묶어 보여 줄 이름과 설명입니다.
- **[20]** Swagger의 `Authorize`에 넣은 값을 이 컨트롤러의 요청에 `Authorization` 헤더로 붙입니다(practiceSecurity4 커밋 005와 같은 방식).
- **[21]** 클래스 선언입니다.
- **[22]** 회원 목록을 가져올 서비스입니다. `Rq`는 아직 쓰지 않으므로 주입하지 않습니다. 그래서 인증 자체가 없습니다.
- **[23]** 빈 줄입니다.
- **[24]** `GET /api/v1/adm/members`입니다(경로를 더 붙이지 않음).
- **[25]** 읽기만 하는 트랜잭션입니다. 다른 조회 API와 같은 방식입니다.
- **[26]** 응답은 `RsData`로 감싸지 않고 **목록(JSON 배열)을 그대로** 돌려줍니다. 기존 글 다건조회(`GET /api/v1/posts`)와 같은 방식입니다.
- **[27]** 회원 전체를 가져옵니다.
- **[28]** 빈 줄입니다.
- **[29~31]** 엔티티 목록을 스트림으로 바꾸고, 하나씩 `MemberWithUsernameDto`로 바꿔(`::new`는 `member -> new MemberWithUsernameDto(member)`와 같음) 다시 리스트로 모읍니다. 엔티티를 그대로 내보내면 `password`, `apiKey`까지 나가므로 DTO로 필요한 값만 고릅니다.
- **[32~33]** 메서드 끝과 클래스 끝입니다.

**`MemberWithUsernameDto.java`** (새 파일)

```java
 1  package com.back.domain.member.member.dto;
 2
 3  import com.back.domain.member.member.entity.Member;
 4
 5  import java.time.LocalDateTime;
 6
 7  public record MemberWithUsernameDto(
 8          int id,
 9          LocalDateTime createDate,
10          LocalDateTime modifyDate,
11          String username,
12          String name
13  ) {
14      public MemberWithUsernameDto(Member member) {
15          this(
16                  member.getId(),
17                  member.getCreateDate(),
18                  member.getModifyDate(),
19                  member.getUsername(),
20                  member.getName()
21          );
22      }
23  }
```

- **[1~6]** 패키지, `Member` import, 날짜 타입 import와 빈 줄입니다.
- **[7]** `record`라서 필드, 생성자, getter가 자동으로 생깁니다. JSON으로 바꿀 때 이 필드 이름이 그대로 키가 됩니다.
- **[8~10, 12]** 기존 `MemberDto`와 같은 필드(`id`, `createDate`, `modifyDate`, `name`)입니다.
- **[11]** 새로 더한 `username`입니다. 관리자는 회원의 로그인 아이디까지 봐야 하므로 넣었습니다. 일반 API에서 쓰는 `MemberDto`에는 그대로 없습니다. 아이디는 다른 사람에게 보여 주지 않는 편이 안전하기 때문입니다.
- **[13]** 레코드 머리 끝, 본문 시작입니다.
- **[14]** `Member`를 받아 DTO를 만드는 생성자입니다. 컨트롤러의 `MemberWithUsernameDto::new`가 이것을 부릅니다.
- **[15~21]** `this(...)`로 레코드의 기본 생성자에 순서대로 값을 넘깁니다. 순서는 [8~12]의 필드 순서와 같아야 합니다.
- **[22~23]** 생성자 끝, 레코드 끝입니다.

**`MemberService.java`**

```java
 9  import java.util.List;
...
49
50      public Optional<Member> findById(int id) {
51          return memberRepository.findById(id);
52      }
53
54      public List<Member> findAll() {
55          return memberRepository.findAll();
56      }
57  }
```

- **[9]** `List` import입니다. 한 줄 늘어 아래 줄 번호가 1씩 밀렸습니다(`findById`는 전 [49~51] → 후 [50~52]).
- **[53]** `findById`와 사이의 빈 줄입니다.
- **[54~56]** 회원 전체 조회입니다. `MemberRepository`는 `JpaRepository`라 `findAll()`이 이미 있고, `select … from member`를 실행합니다. 컨트롤러가 리포지터리를 직접 쓰지 않도록 서비스에 한 줄로 감쌌습니다.

**`ApiV1AdmMemberControllerTest.java`** (새 파일)

```java
 1  package com.back.domain.member.member.controller;
 2
 3  import com.back.domain.member.member.entity.Member;
...
16  import java.util.List;
17
18  import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
19  import static org.springframework.test.web.servlet.result.MockMvcResultHandlers.print;
20  import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;
21
22  @ActiveProfiles("test")
23  @SpringBootTest
24  @AutoConfigureMockMvc
25  @Transactional
26  public class ApiV1AdmMemberControllerTest {
27      @Autowired
28      private MemberService memberService;
29      @Autowired
30      private MockMvc mvc;
31
32      @Test
33      @DisplayName("다건조회")
34      void t1() throws Exception {
35          ResultActions resultActions = mvc
36                  .perform(
37                          get("/api/v1/adm/members")
38                  )
39                  .andDo(print());
40
41          List<Member> members = memberService.findAll();
42
43          resultActions
44                  .andExpect(handler().handlerType(ApiV1AdmMemberController.class))
45                  .andExpect(handler().methodName("getItems"))
46                  .andExpect(status().isOk())
47                  .andExpect(jsonPath("$.length()").value(members.size()));
48
49          for (int i = 0; i < members.size(); i++) {
50              Member member = members.get(i);
51              resultActions
52                      .andExpect(jsonPath("$[%d].id".formatted(i)).value(member.getId()))
53                      .andExpect(jsonPath("$[%d].createDate".formatted(i)).value(Matchers.startsWith(member.getCreateDate().toString().substring(0, 20))))
54                      .andExpect(jsonPath("$[%d].modifyDate".formatted(i)).value(Matchers.startsWith(member.getModifyDate().toString().substring(0, 20))))
55                      .andExpect(jsonPath("$[%d].name".formatted(i)).value(member.getName()))
56                      .andExpect(jsonPath("$[%d].username".formatted(i)).value(member.getUsername()));
57          }
58      }
59  }
```

- **[1~20]** 패키지와 import입니다. [4~14]는 다른 컨트롤러 테스트와 같은 import(서비스, hamcrest `Matchers`, JUnit, 스프링 테스트, `MockMvc`, 트랜잭션)라 생략했습니다. [18]은 이 테스트가 `get`만 쓰므로 `*` 대신 `get` 하나만 static import합니다.
- **[22~25]** 다른 컨트롤러 테스트와 같은 설정입니다. `test` 프로필, 스프링 전체 띄우기, `MockMvc` 자동 설정, 테스트마다 롤백.
- **[27~30]** 기대값을 만들 서비스와 요청을 보낼 `MockMvc`를 주입받습니다.
- **[32~34]** 다건조회 테스트입니다.
- **[35~39]** `GET /api/v1/adm/members`를 **아무 인증 정보 없이** 보냅니다. 지금은 인증이 없으므로 성공해야 합니다(93강에서 이 테스트도 관리자 인증을 붙이게 됩니다).
- **[41]** 비교할 기대값으로 DB의 회원 전체를 직접 가져옵니다.
- **[43~46]** `getItems`가 처리하고 200이면 됩니다.
- **[47]** 응답 배열 길이가 DB 회원 수와 같아야 합니다(`$.length()`).
- **[49~50]** 회원을 하나씩 돌면서
- **[51~56]** 응답의 `i`번째 항목의 `id`, `createDate`, `modifyDate`(앞 20글자 비교, 소수점 아래 자릿수 차이 대비), `name`, `username`이 DB 값과 같은지 확인합니다. [56]이 새 DTO의 `username`을 확인하는 줄입니다.
- **[57~59]** `for`, 메서드, 클래스 끝입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (33개 = 32개 + `t1`).

**결과 화면**: Swagger에서 `ApiV1AdmMemberController`의 `GET /api/v1/adm/members` 실행. 일부러 일반 회원 `user1`로 `Authorize`했는데도 200으로 회원 전체(`system`, `admin`, `user1`…)가 `username`과 함께 나옵니다. 아직 관리자 확인이 없다는 뜻입니다.

![005 후](docs/images/005-adm-members.png)

### 확인 질문과 답

- Q. 그냥 `MemberDto`에 `username`을 추가하면 안 되나요?
  - A. 그러면 일반 API(`/me`, 로그인 응답 등)에도 `username`이 나갑니다. 관리자에게만 필요한 정보라서 DTO를 따로 만들었습니다.
- Q. 지금 이 API를 비로그인 상태로 부르면 어떻게 되나요?
  - A. 200으로 전체 목록이 나옵니다. 컨트롤러가 `rq.getActor()`를 부르지 않으니 인증 검사가 아예 없습니다. 테스트 `t1`도 인증 없이 성공합니다.
- Q. 글 작성자만 글을 수정할 수 있게 하는 검사는 스프링 시큐리티의 "인가"인가요?
  - A. 아닙니다. 시큐리티의 인가는 "이 엔드포인트에 들어올 수 있나"만 봅니다. 작성자 확인은 계속 `Post.checkActorCanModify` 같은 우리 코드가 합니다.

## 커밋 006: 내 정보 조회 응답을 간단하게, `username` 추가 (91강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | `me()`가 `RsData<MemberDto>` 대신 `MemberWithUsernameDto`를 그대로 돌려줌, import 1줄 |
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | `t3`, `t4`가 새 응답 모양(`$.id`, …, `$.username`)을 확인 |

참고 코드는 91강을 두 커밋(테스트 먼저 → 구현)으로 나눴는데, 테스트만 있는 커밋이라 진행 규칙대로 구현과 합쳤습니다.

### 왜 바꾸나

- 전에는 `{"resultCode": "200-1", "msg": "유저1님의 정보입니다.", "data": {…}}`처럼 `RsData`로 감쌌습니다. 그런데 내 정보 조회는 성공하면 항상 `200-1`이고, 메시지도 프론트가 쓸 일이 없습니다. 실패(401 등)는 어차피 예외 처리기가 `RsData`로 따로 응답합니다.
- 그래서 조회 API는 **데이터만** 돌려주도록 간단하게 합니다. 글 다건조회(`GET /api/v1/posts`)나 커밋 005의 관리자 다건조회처럼, 조회 결과 그대로를 주는 방식입니다.
- 내 정보라서 내 로그인 아이디(`username`)를 보여 줘도 됩니다. 그래서 `MemberDto` 대신 커밋 005에서 만든 `MemberWithUsernameDto`를 씁니다.

### 코드 상세 설명

> 줄 번호는 006 커밋 시점의 파일 기준입니다.

**`ApiV1MemberController.java`**

전 (005):

```java
 3  import com.back.domain.member.member.dto.MemberDto;
 4  import com.back.domain.member.member.entity.Member;
...
118     @GetMapping("/me")
119     @Transactional(readOnly = true)
120     public RsData<MemberDto> me() {
121         Member actor = memberService.findById(rq.getActor().getId()).get();
122
123         return new RsData<>(
124                 "200-1",
125                 "%s님의 정보입니다.".formatted(actor.getName()),
126                 new MemberDto(actor)
127         );
128     }
129 }
```

후 (006):

```java
 3  import com.back.domain.member.member.dto.MemberDto;
 4  import com.back.domain.member.member.dto.MemberWithUsernameDto;
 5  import com.back.domain.member.member.entity.Member;
...
119     @GetMapping("/me")
120     @Transactional(readOnly = true)
121     public MemberWithUsernameDto me() {
122         Member actor = memberService.findById(rq.getActor().getId()).get();
123
124         return new MemberWithUsernameDto(actor);
125     }
126 }
```

- **[4]** 새 import입니다. 한 줄 늘어서 아래 줄 번호가 1씩 밀렸습니다.
- **[3]** `MemberDto` import는 그대로 둡니다. 회원가입(`join`)과 로그인 응답에서 계속 씁니다. `RsData` import도 같은 이유로 그대로입니다.
- **[121]** 전의 [120]입니다. 반환 타입이 `RsData<MemberDto>`에서 `MemberWithUsernameDto`로 바뀌었습니다. 스프링이 이 객체를 바로 JSON 객체로 바꿔 응답합니다.
- **[122]** 그대로입니다(커밋 003). 토큰으로 누구인지 확인하고 DB에서 최신 정보를 가져옵니다.
- **[124]** 전의 [123~127] 다섯 줄을 대신합니다. 결과 코드와 메시지 없이, 회원 정보 DTO만 돌려줍니다.
- **[125~126]** 메서드 끝, 클래스 끝입니다.

**`ApiV1MemberControllerTest.java`**: `t3`([129~137])과 `t4`([155~163])에서 같은 부분이 똑같이 바뀌었습니다.

전 (005), `t3`:

```java
130                 .andExpect(handler().handlerType(ApiV1MemberController.class))
131                 .andExpect(handler().methodName("me"))
132                 .andExpect(status().isOk())
133                 .andExpect(jsonPath("$.resultCode").value("200-1"))
134                 .andExpect(jsonPath("$.msg").value("%s님의 정보입니다.".formatted(member.getName())))
135                 .andExpect(jsonPath("$.data").exists())
136                 .andExpect(jsonPath("$.data.id").value(member.getId()))
137                 .andExpect(jsonPath("$.data.createDate").value(Matchers.startsWith(member.getCreateDate().toString().substring(0, 20))))
138                 .andExpect(jsonPath("$.data.modifyDate").value(Matchers.startsWith(member.getModifyDate().toString().substring(0, 20))))
139                 .andExpect(jsonPath("$.data.name").value(member.getName()));
```

후 (006), `t3`:

```java
130                 .andExpect(handler().handlerType(ApiV1MemberController.class))
131                 .andExpect(handler().methodName("me"))
132                 .andExpect(status().isOk())
133                 .andExpect(jsonPath("$.id").value(member.getId()))
134                 .andExpect(jsonPath("$.createDate").value(Matchers.startsWith(member.getCreateDate().toString().substring(0, 20))))
135                 .andExpect(jsonPath("$.modifyDate").value(Matchers.startsWith(member.getModifyDate().toString().substring(0, 20))))
136                 .andExpect(jsonPath("$.username").value(member.getUsername()))
137                 .andExpect(jsonPath("$.name").value(member.getName()));
```

- **[130~132]** 그대로입니다. `me`가 처리하고 200이면 됩니다.
- 전의 **[133~135]**(`resultCode`, `msg`, `data` 존재 확인)는 지웠습니다. 응답에 이제 그런 키가 없습니다.
- **[133]** 전의 [136]입니다. `$.data.id` → `$.id`. 회원 정보가 응답의 맨 위에 바로 있으므로 `data.`가 빠집니다.
- **[134~135]** 전의 [137~138]입니다. 날짜도 같은 이유로 `data.`가 빠졌습니다.
- **[136]** 새 줄입니다. 새로 들어간 `username`을 확인합니다.
- **[137]** 전의 [139]입니다. `$.data.name` → `$.name`.
- `t4`(쿠키로 `apiKey`를 보내는 같은 테스트)도 전 [161~167]이 후 [159~163]으로 똑같이 바뀌었습니다. 위에서 `t3`이 두 줄 줄어서 `t4`의 줄 번호가 2씩 당겨졌습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (33개, 개수 그대로).

**결과 화면**: Swagger `Authorize`에 `user1 {액세스 토큰}`을 넣고 `GET /api/v1/members/me` 실행

전 (005): `resultCode`, `msg`, `data`로 감싼 응답

![006 전](docs/images/006-me-before.png)

후 (006): 회원 정보만, `username` 포함

![006 후](docs/images/006-me.png)

### 확인 질문과 답

- Q. 인증이 실패하면 응답 모양은 어떻게 되나요?
  - A. 전과 같습니다. `rq.getActor()`가 `ServiceException`을 던지면 전역 예외 처리기가 `{"resultCode": "401-1", "msg": "로그인 후 이용해주세요."}` 같은 `RsData`로 응답합니다. 성공 응답만 간단해졌습니다.
- Q. 회원가입·로그인 응답도 `RsData`를 빼나요?
  - A. 이 커밋에서는 아닙니다. 그 응답들은 "회원가입이 완료되었습니다", "환영합니다" 같은 메시지와 결과 코드가 의미가 있어서 그대로 둡니다.

## 커밋 007: 관리자용 회원 단건조회 API `GET /api/v1/adm/members/{id}` (92강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1AdmMemberController.java` | `getItem(@PathVariable int id)` 추가, `PathVariable` import 1줄 |
| `src/test/java/com/back/domain/member/member/controller/ApiV1AdmMemberControllerTest.java` | `t2` 단건조회 테스트 추가 |

참고 코드는 92강을 두 커밋(테스트 먼저 → 구현)으로 나눴는데, 테스트만 있는 커밋이라 진행 규칙대로 구현과 합쳤습니다.

### 왜 추가하나

- 커밋 005에서 관리자용 회원 **다건**조회를 만들었습니다. 관리자 화면에서 회원 한 명을 눌러 자세히 보려면 **단건**조회도 필요합니다.
- 응답 모양은 다건조회의 원소 하나와 같은 `MemberWithUsernameDto`입니다. 관리자는 다른 회원의 `username`도 볼 수 있어야 하기 때문입니다.
- 아직 인증·권한 검사는 없습니다. 아무나 호출할 수 있는 상태이고, 관리자만 쓰게 막는 것은 93강(다음 커밋)에서 합니다.

### 코드 상세 설명

> 줄 번호는 007 커밋 시점의 파일 기준입니다.

**`ApiV1AdmMemberController.java`**

전 (006):

```java
10  import org.springframework.web.bind.annotation.GetMapping;
11  import org.springframework.web.bind.annotation.RequestMapping;
...
24      @GetMapping
25      @Transactional(readOnly = true)
26      public List<MemberWithUsernameDto> getItems() {
27          List<Member> members = memberService.findAll();
28
29          return members.stream()
30                  .map(MemberWithUsernameDto::new)
31                  .toList();
32      }
33  }
```

후 (007):

```java
10  import org.springframework.web.bind.annotation.GetMapping;
11  import org.springframework.web.bind.annotation.PathVariable;
12  import org.springframework.web.bind.annotation.RequestMapping;
...
25      @GetMapping
26      @Transactional(readOnly = true)
27      public List<MemberWithUsernameDto> getItems() {
28          List<Member> members = memberService.findAll();
29
30          return members.stream()
31                  .map(MemberWithUsernameDto::new)
32                  .toList();
33      }
34
35      @GetMapping("/{id}")
36      @Transactional(readOnly = true)
37      public MemberWithUsernameDto getItem(@PathVariable int id) {
38          Member member = memberService.findById(id).get();
39
40          return new MemberWithUsernameDto(member);
41      }
42  }
```

- **[11]** 새 import입니다. 한 줄 늘어서 아래 줄 번호가 1씩 밀렸습니다(전 [24~32] → 후 [25~33], 내용은 그대로).
- **[34]** 메서드 사이 빈 줄입니다.
- **[35]** 클래스의 `@RequestMapping("/api/v1/adm/members")` 뒤에 `/{id}`가 붙어 `GET /api/v1/adm/members/{id}`가 됩니다. `{id}`는 경로의 그 자리 값을 받는 변수 자리입니다.
- **[36]** 읽기만 하므로 읽기 전용 트랜잭션입니다. 다건조회와 같습니다.
- **[37]** `@PathVariable int id`: 경로의 `{id}` 값(예: `/1`의 `1`)을 `int`로 바꿔 `id`에 넣습니다. 매개변수 이름과 경로 변수 이름이 같아서 이름을 따로 적지 않습니다. 반환 타입은 `RsData` 없이 DTO 그대로입니다(91강의 조회 API 방식).
- **[38]** id로 회원을 찾습니다. `findById`는 `Optional<Member>`를 돌려주고, `.get()`으로 꺼냅니다. 없는 id면 `NoSuchElementException`이 납니다(강의 코드 그대로, 이 커밋에서는 없는 id 처리를 하지 않습니다).
- **[40]** 찾은 회원을 `MemberWithUsernameDto`로 바꿔 돌려줍니다.
- **[41~42]** 메서드 끝, 클래스 끝입니다.

**`ApiV1AdmMemberControllerTest.java`**

전 (006):

```java
56                      .andExpect(jsonPath("$[%d].username".formatted(i)).value(member.getUsername()));
57          }
58      }
59  }
```

후 (007):

```java
56                      .andExpect(jsonPath("$[%d].username".formatted(i)).value(member.getUsername()));
57          }
58      }
59
60      @Test
61      @DisplayName("단건조회")
62      void t2() throws Exception {
63          int id = 1;
64
65          ResultActions resultActions = mvc
66                  .perform(
67                          get("/api/v1/adm/members/" + id)
68                  )
69                  .andDo(print());
70
71          Member member = memberService.findById(id).get();
72
73          resultActions
74                  .andExpect(handler().handlerType(ApiV1AdmMemberController.class))
75                  .andExpect(handler().methodName("getItem"))
76                  .andExpect(status().isOk())
77                  .andExpect(jsonPath("$.id").value(member.getId()))
78                  .andExpect(jsonPath("$.createDate").value(Matchers.startsWith(member.getCreateDate().toString().substring(0, 20))))
79                  .andExpect(jsonPath("$.modifyDate").value(Matchers.startsWith(member.getModifyDate().toString().substring(0, 20))))
80                  .andExpect(jsonPath("$.name").value(member.getName()))
81                  .andExpect(jsonPath("$.username").value(member.getUsername()));
82      }
83  }
```

- **[59]** 테스트 사이 빈 줄입니다. 전의 [59] `}`(클래스 끝)는 [83]으로 내려갔습니다.
- **[60~62]** 새 테스트 `t2`, 이름은 "단건조회"입니다.
- **[63]** 조회할 회원 id입니다. 초기 데이터에서 1번은 `system` 회원입니다.
- **[65~69]** `GET /api/v1/adm/members/1`을 보내고 요청·응답을 출력합니다. 인증 헤더는 아직 필요 없습니다.
- **[71]** 응답과 비교할 회원을 DB에서 직접 가져옵니다.
- **[74~76]** `ApiV1AdmMemberController.getItem`이 처리했고 200인지 확인합니다.
- **[77~81]** 응답 맨 위에 있는 `id`, `createDate`, `modifyDate`, `name`, `username`이 DB 값과 같은지 확인합니다. 날짜는 앞 20글자(초 단위 + 소수점까지)만 비교합니다. DB와 JSON의 소수점 자릿수가 달라질 수 있어서입니다(다건조회와 같은 방식).
- **[82~83]** 메서드 끝, 클래스 끝입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (34개, `t2` 1개 늘어남).

**결과 화면**: Swagger에서 `GET /api/v1/adm/members/{id}`에 `id`=1 입력 후 실행

![007 관리자 단건조회](docs/images/007-adm-member.png)

### 확인 질문과 답

- Q. `/{id}`에 숫자가 아닌 값(예: `/abc`)을 넣으면 어떻게 되나요?
  - A. `int`로 바꿀 수 없어서 `getItem`이 실행되기 전에 스프링이 타입 변환 오류를 냅니다(400 계열 응답). 메서드 안 코드는 실행되지 않습니다.
- Q. 지금 이 API는 누가 호출할 수 있나요?
  - A. 아무나 호출할 수 있습니다. `Rq`도 쓰지 않아서 로그인조차 확인하지 않습니다. 화면에서 `Authorize`에 토큰을 넣었지만 결과에 영향이 없습니다. 관리자만 쓰게 막는 것은 93강(커밋 008)에서 합니다.

## 커밋 008: 관리자용 API는 관리자만 사용하도록 제한 (93강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/entity/Member.java` | `isAdmin()` 추가: `username`이 `system`·`admin`이면 관리자 |
| `src/main/java/com/back/domain/member/member/controller/ApiV1AdmMemberController.java` | `Rq` 주입, `getItems()`·`getItem()` 맨 앞에서 로그인 확인 + 관리자 아니면 `403-1` |
| `src/test/java/com/back/domain/member/member/controller/ApiV1AdmMemberControllerTest.java` | `t1`·`t2`는 `admin`으로 요청, `t3`·`t4`(`user1`이면 403) 추가 |

참고 코드는 93강을 두 커밋(테스트 먼저 → 구현)으로 나눴는데, 테스트만 있는 커밋이라 진행 규칙대로 구현과 합쳤습니다.

### 왜 바꾸나

- 커밋 005·007의 관리자용 API는 인증도 인가도 없어서, 로그인하지 않은 사람도 회원 전체의 `username`을 볼 수 있었습니다.
- 90강에서 정리한 대로 두 단계로 막습니다.
  - **인증**(너 누구야?): `rq.getActor()`. 로그인 정보가 없거나 틀리면 401.
  - **인가**(너 이거 해도 돼?): `actor.isAdmin()`. 로그인은 했지만 관리자가 아니면 403.
- 아직 회원에 "역할(role)" 컬럼이 없습니다. 그래서 이번에는 `username`이 `system`이나 `admin`인 회원을 관리자로 봅니다. 가장 간단한 기준으로 먼저 기능을 막아 두는 단계입니다.
- 검사는 URL 패턴으로 한꺼번에 하지 않고, 각 메서드 맨 앞에서 직접 합니다(강의 방식).

### 코드 상세 설명

> 줄 번호는 008 커밋 시점의 파일 기준입니다.

**`Member.java`**

전 (007):

```java
43      public void modifyApiKey(String apiKey) {
44          this.apiKey = apiKey;
45      }
46  }
```

후 (008):

```java
43      public void modifyApiKey(String apiKey) {
44          this.apiKey = apiKey;
45      }
46
47      public boolean isAdmin() {
48          if ("system".equals(username)) return true;
49          if ("admin".equals(username)) return true;
50
51          return false;
52      }
53  }
```

- **[47]** "이 회원이 관리자인가?"를 엔티티가 스스로 답하는 메서드입니다. 판단 규칙을 한곳에 두면, 나중에 역할 컬럼으로 바꿀 때 이 메서드만 고치면 됩니다.
- **[48~49]** 초기 데이터의 `system`, `admin` 회원이면 관리자입니다. `"system".equals(username)`처럼 상수를 앞에 두면 `username`이 `null`이어도 NPE가 나지 않습니다.
- **[51]** 그 밖의 회원은 관리자가 아닙니다.
- 토큰으로 만든 `Member`(커밋 002, DB 조회 없음)에도 `username`이 들어 있어서 `isAdmin()`이 그대로 동작합니다.

**`ApiV1AdmMemberController.java`**

전 (007):

```java
 5  import com.back.domain.member.member.service.MemberService;
 6  import io.swagger.v3.oas.annotations.security.SecurityRequirement;
...
21  public class ApiV1AdmMemberController {
22      private final MemberService memberService;
23
24      @GetMapping
25      @Transactional(readOnly = true)
26      public List<MemberWithUsernameDto> getItems() {
27          List<Member> members = memberService.findAll();
...
35      @GetMapping("/{id}")
36      @Transactional(readOnly = true)
37      public MemberWithUsernameDto getItem(@PathVariable int id) {
38          Member member = memberService.findById(id).get();
```

후 (008):

```java
 5  import com.back.domain.member.member.service.MemberService;
 6  import com.back.global.exception.ServiceException;
 7  import com.back.global.rq.Rq;
 8  import io.swagger.v3.oas.annotations.security.SecurityRequirement;
...
24  public class ApiV1AdmMemberController {
25      private final MemberService memberService;
26      private final Rq rq;
27
28      @GetMapping
29      @Transactional(readOnly = true)
30      public List<MemberWithUsernameDto> getItems() {
31          Member actor = rq.getActor();
32
33          if (!actor.isAdmin())
34              throw new ServiceException("403-1", "권한이 없습니다.");
35
36          List<Member> members = memberService.findAll();
...
43      @GetMapping("/{id}")
44      @Transactional(readOnly = true)
45      public MemberWithUsernameDto getItem(@PathVariable int id) {
46          Member actor = rq.getActor();
47
48          if (!actor.isAdmin())
49              throw new ServiceException("403-1", "권한이 없습니다.");
50
51          Member member = memberService.findById(id).get();
```

- **[6~7]** 권한 오류를 던질 `ServiceException`, 로그인한 사람을 알아낼 `Rq`의 import입니다. 두 줄 늘어서 아래 줄 번호가 2씩 밀렸습니다.
- **[26]** `Rq`를 주입받습니다. `@RequiredArgsConstructor`가 `final` 필드로 생성자를 만들어 줍니다. 한 줄 늘어서 그 아래는 3씩 밀렸습니다.
- **[31]** 인증입니다. 요청의 `Authorization` 헤더나 쿠키로 누구인지 알아냅니다. 정보가 없거나 틀리면 여기서 401 예외가 나고 아래는 실행되지 않습니다.
- **[33~34]** 인가입니다. 로그인한 사람이 관리자가 아니면 `403-1 권한이 없습니다.`를 던집니다. 전역 예외 처리기가 이를 `RsData` 응답(403)으로 바꿉니다.
- **[35~36]** 빈 줄과 기존 코드입니다(전 [27]). 검사를 모두 통과한 경우에만 회원 목록을 조회합니다.
- **[46~49]** 단건조회도 같은 검사를 맨 앞에 넣었습니다. 관리자 API마다 같은 4줄이 반복되는데, 이 중복은 뒤의 강의에서 정리합니다.
- **[51]** 기존 코드(전 [38])입니다.

**`ApiV1AdmMemberControllerTest.java`**

`t1`(다건조회), 전 (007):

```java
34      void t1() throws Exception {
35          ResultActions resultActions = mvc
36                  .perform(
37                          get("/api/v1/adm/members")
38                  )
```

후 (008):

```java
34      void t1() throws Exception {
35          Member actor = memberService.findByUsername("admin").get();
36          String actorApiKey = actor.getApiKey();
37
38          ResultActions resultActions = mvc
39                  .perform(
40                          get("/api/v1/adm/members")
41                                  .header("Authorization", "Bearer " + actorApiKey)
42                  )
```

- **[35~36]** 이제 관리자만 성공하므로 `admin` 회원의 `apiKey`를 준비합니다.
- **[41]** 그 `apiKey`를 `Authorization: Bearer …` 헤더로 보냅니다. 나머지 검증은 그대로입니다.
- `t2`(단건조회, [88~89], [96])도 같은 4줄이 똑같이 들어갔습니다.

새 테스트 `t3`(다건조회, 권한 없음):

```java
64      @Test
65      @DisplayName("다건조회, without permission")
66      void t3() throws Exception {
67          Member actor = memberService.findByUsername("user1").get();
68          String actorApiKey = actor.getApiKey();
69
70          ResultActions resultActions = mvc
71                  .perform(
72                          get("/api/v1/adm/members")
73                                  .header("Authorization", "Bearer " + actorApiKey)
74                  )
75                  .andDo(print());
76
77          resultActions
78                  .andExpect(handler().handlerType(ApiV1AdmMemberController.class))
79                  .andExpect(handler().methodName("getItems"))
80                  .andExpect(status().isForbidden())
81                  .andExpect(jsonPath("$.resultCode").value("403-1"))
82                  .andExpect(jsonPath("$.msg").value("권한이 없습니다."));
83      }
```

- **[67~68]** 일반 회원 `user1`의 `apiKey`입니다. "로그인은 했지만 관리자가 아닌" 경우를 만듭니다.
- **[72~73]** 같은 관리자 API를 `user1` 인증으로 부릅니다.
- **[78~79]** 요청이 `getItems`까지 도착했는지 확인합니다. 막힌 곳이 메서드 안의 권한 검사라는 뜻입니다.
- **[80~82]** 403 상태, `403-1` 코드, "권한이 없습니다." 메시지를 확인합니다.
- 새 테스트 `t4`([113~134])는 단건조회(`/api/v1/adm/members/1`, `getItem`)로 같은 내용을 확인합니다.
- 테스트 순서는 참고 코드처럼 `t1`, `t3`, `t2`, `t4`입니다(성공·실패를 쌍으로 둠).

**테스트 결과**: `./gradlew test` 전체 통과 (36개, `t3`·`t4` 2개 늘어남).

**결과 화면**: Swagger `Authorize`에 `{아이디} {액세스 토큰}`을 넣고 `GET /api/v1/adm/members` 실행

`user1`: 403 `권한이 없습니다.`

![008 user1](docs/images/008-adm-members-user1.png)

`admin`: 200 회원 목록

![008 admin](docs/images/008-adm-members-admin.png)

### 확인 질문과 답

- Q. 로그인하지 않고 호출하면 403인가요?
  - A. 아닙니다. [31] `rq.getActor()`에서 먼저 막혀 401(`401-1 로그인 후 이용해주세요.`)입니다. "누구인지 모름"은 401, "누구인지는 알지만 권한 없음"은 403입니다.
- Q. 이름이 `admin`인 회원을 새로 가입하면 관리자가 되나요?
  - A. `username`이 `unique`라서 이미 있는 `admin`으로는 가입할 수 없습니다. 다만 "아이디가 곧 권한"인 방식은 임시 방법이고, 실제 서비스에서는 역할 정보를 따로 둡니다.

## 커밋 009: 관리자용 게시물 통계 API `GET /api/v1/adm/posts/count` (94강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/post/controller/ApiV1AdmPostController.java` | 새 파일. 관리자용 글 컨트롤러, `count()`가 전체 글 수를 `{"all": N}`으로 응답, 관리자 권한 검사 |
| `src/test/java/com/back/domain/post/post/controller/ApiV1AdmPostControllerTest.java` | 새 파일. `t1`(admin → 200, 글 수), `t2`(user1 → 403) |

참고 코드는 94강을 세 커밋(테스트 → 구현 → 관리자 권한 검사 추가)으로 나눴습니다. 테스트만 있는 커밋과 권한 검사 몇 줄짜리 커밋을 구현과 합쳤습니다. `t2`(권한 없음 테스트)는 참고 코드에 없지만, 커밋 008과 같은 방식으로 권한 검사를 확인하려고 추가했습니다.

### 왜 추가하나

- 관리자 화면에는 "글이 모두 몇 개인지" 같은 통계가 필요합니다. 일반 회원용 글 API(`/api/v1/posts`)와 섞지 않고, 관리자용 주소(`/api/v1/adm/posts`) 아래에 따로 컨트롤러를 둡니다(회원 쪽 `ApiV1AdmMemberController`와 같은 구조).
- 응답을 숫자 하나(`3`)가 아니라 `{"all": 3}` 객체로 줍니다. 나중에 "오늘 쓴 글 수" 같은 통계를 필드만 추가해서 늘릴 수 있습니다.
- 관리자용이므로 커밋 008처럼 메서드 맨 앞에서 인증(`rq.getActor()`)과 인가(`isAdmin()`)를 합니다.

### 코드 상세 설명

> 줄 번호는 009 커밋 시점의 파일 기준입니다. 두 파일 모두 새 파일이라 전 코드는 없습니다.

**`ApiV1AdmPostController.java`** (새 파일)

```java
 1  package com.back.domain.post.post.controller;
 2
 3  import com.back.domain.member.member.entity.Member;
 4  import com.back.domain.post.post.service.PostService;
 5  import com.back.global.exception.ServiceException;
 6  import com.back.global.rq.Rq;
 7  import io.swagger.v3.oas.annotations.security.SecurityRequirement;
 8  import io.swagger.v3.oas.annotations.tags.Tag;
 9  import lombok.RequiredArgsConstructor;
10  import org.springframework.transaction.annotation.Transactional;
11  import org.springframework.web.bind.annotation.GetMapping;
12  import org.springframework.web.bind.annotation.RequestMapping;
13  import org.springframework.web.bind.annotation.RestController;
14
15  @RestController
16  @RequestMapping("/api/v1/adm/posts")
17  @RequiredArgsConstructor
18  @Tag(name = "ApiV1AdmPostController", description = "관리자용 API 글 컨트롤러")
19  @SecurityRequirement(name = "bearerAuth")
20  public class ApiV1AdmPostController {
21      private final PostService postService;
22      private final Rq rq;
23
24      public record AdmPostCountResBody(
25              long all
26      ) {
27      }
28
29      @GetMapping("/count")
30      @Transactional(readOnly = true)
31      public AdmPostCountResBody count() {
32          Member actor = rq.getActor();
33
34          if (!actor.isAdmin())
35              throw new ServiceException("403-1", "권한이 없습니다.");
36
37          return new AdmPostCountResBody(
38                  postService.count()
39          );
40      }
41  }
```

- **[1]** 글 컨트롤러들과 같은 패키지입니다.
- **[3~13]** 권한 검사에 쓰는 `Member`·`ServiceException`·`Rq`, 글 수를 셀 `PostService`, 스프링·Swagger·Lombok 애너테이션의 import입니다.
- **[15]** JSON을 응답하는 컨트롤러입니다.
- **[16]** 이 클래스의 모든 주소 앞에 `/api/v1/adm/posts`가 붙습니다. `adm`이 들어가 관리자용임이 주소에서 보입니다.
- **[17]** `final` 필드([21~22])를 받는 생성자를 Lombok이 만들어 줍니다(생성자 주입).
- **[18]** Swagger 화면에서 이 컨트롤러를 묶을 이름과 설명입니다.
- **[19]** Swagger의 `Authorize`에 넣은 토큰을 이 컨트롤러 요청에 붙이게 합니다.
- **[21]** 글 수를 세는 서비스입니다. `PostService.count()`는 이미 있습니다(`postRepository.count()`).
- **[22]** 누가 요청했는지 알아낼 `Rq`입니다.
- **[24~27]** 응답 모양을 정하는 record입니다. 필드 `all` 하나라서 `{"all": 3}`으로 바뀝니다. 컨트롤러 안에 두어 이 API 전용임을 드러냅니다.
- **[29]** `GET /api/v1/adm/posts/count`입니다.
- **[30]** 세기만 하므로 읽기 전용 트랜잭션입니다.
- **[32]** 인증: 로그인 안 했으면 401입니다.
- **[34~35]** 인가: 관리자가 아니면 403입니다(커밋 008과 같은 4줄).
- **[37~39]** 전체 글 수를 record에 담아 돌려줍니다. 조회 API라 `RsData`로 감싸지 않습니다(91강 방식).
- **[40~41]** 메서드 끝, 클래스 끝입니다.

**`ApiV1AdmPostControllerTest.java`** (새 파일)

```java
24  public class ApiV1AdmPostControllerTest {
25      @Autowired
26      private MockMvc mvc;
27
28      @Autowired
29      private PostService postService;
30
31      @Autowired
32      private MemberService memberService;
33
34      @Test
35      @DisplayName("count")
36      void t1() throws Exception {
37          Member actor = memberService.findByUsername("admin").get();
38          String actorApiKey = actor.getApiKey();
39
40          ResultActions resultActions = mvc
41                  .perform(
42                          get("/api/v1/adm/posts/count")
43                                  .header("Authorization", "Bearer " + actorApiKey)
44                  )
45                  .andDo(print());
46
47          resultActions
48                  .andExpect(handler().handlerType(ApiV1AdmPostController.class))
49                  .andExpect(handler().methodName("count"))
50                  .andExpect(status().isOk())
51                  .andExpect(jsonPath("$.all").value(postService.count()));
52      }
53
54      @Test
55      @DisplayName("count, without permission")
56      void t2() throws Exception {
57          Member actor = memberService.findByUsername("user1").get();
58          String actorApiKey = actor.getApiKey();
...
67          resultActions
68                  .andExpect(handler().handlerType(ApiV1AdmPostController.class))
69                  .andExpect(handler().methodName("count"))
70                  .andExpect(status().isForbidden())
71                  .andExpect(jsonPath("$.resultCode").value("403-1"))
72                  .andExpect(jsonPath("$.msg").value("권한이 없습니다."));
73      }
74  }
```

- **[1~23]** 패키지, import, 클래스 애너테이션은 다른 컨트롤러 테스트와 같습니다(`test` 프로필, 스프링 전체 띄움, `MockMvc` 자동 설정, 테스트마다 롤백).
- **[25~32]** 요청을 보낼 `MockMvc`, 정답(글 수)을 구할 `PostService`, 요청자 `apiKey`를 구할 `MemberService`를 주입받습니다.
- **[37~38]** 관리자 `admin`의 `apiKey`를 준비합니다.
- **[42~43]** `GET /api/v1/adm/posts/count`를 `admin` 인증으로 보냅니다.
- **[48~50]** `count` 메서드가 처리했고 200인지 확인합니다.
- **[51]** 응답의 `all`이 DB의 실제 글 수와 같은지 확인합니다. 숫자를 하드코딩하지 않아서 초기 데이터가 바뀌어도 깨지지 않습니다.
- **[54~73]** `t2`: 일반 회원 `user1`로 같은 요청을 보내 403, `403-1`, "권한이 없습니다."를 확인합니다([60~65]는 `t1`의 요청 부분과 같고 사람만 다릅니다).

**테스트 결과**: `./gradlew test` 전체 통과 (38개, 새 테스트 2개).

**결과 화면**: Swagger `Authorize`에 `{아이디} {액세스 토큰}`을 넣고 `GET /api/v1/adm/posts/count` 실행

`user1`: 403 `권한이 없습니다.`

![009 user1](docs/images/009-post-count-user1.png)

`admin`: 200 `{"all": 3}`

![009 admin](docs/images/009-post-count-admin.png)

### 확인 질문과 답

- Q. 왜 `long` 하나를 그대로 돌려주지 않고 record로 감싸나요?
  - A. 숫자만 주면 응답이 `3`이 되어 무엇의 개수인지 알 수 없고, 다른 통계를 더할 자리도 없습니다. `{"all": 3}`이면 이름이 붙고, 필드를 추가해도 기존 클라이언트가 깨지지 않습니다.
- Q. 관리자 API가 세 개가 되었는데, 권한 검사 코드는 몇 번 반복되나요?
  - A. 세 번(회원 다건·단건, 글 수)입니다. 메서드마다 같은 4줄을 쓰는 방식이라 API가 늘수록 빠뜨릴 위험도 커집니다. 이 문제가 뒤에서 스프링 시큐리티로 넘어가는 이유 중 하나입니다.

## 커밋 010: 스프링 시큐리티 도입, 모든 요청 허용·h2-console 허용·CSRF 비활성화 (95~97강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `build.gradle.kts` | `spring-boot-starter-security`, `spring-boot-starter-security-test` 의존성 2줄 |
| `src/main/java/com/back/global/security/SecurityConfig.java` | 새 파일. 모든 요청 허용, h2-console iframe 허용, CSRF 비활성화 |

- 96강 참고 코드는 의존성 2줄만 추가한 커밋입니다. 그 상태로는 테스트 38개 중 34개가 깨지고(아래 메모), 내용도 한두 줄이라 진행 규칙대로 97강 설정과 합쳤습니다.
- 95강은 개념만 있는 강의라 아래 메모로 남깁니다.

### 95강 메모: 입구컷은 빠를수록 좋다

- "입구컷" = 요청을 처리하기 전에, 될 수 없는 요청을 맨 앞에서 끊어 내는 것입니다.
- 커밋 008·009에서 관리자 API 맨 앞에 `rq.getActor()` → `isAdmin()` 검사를 넣은 것이 입구컷입니다. 맨 앞에서 끊었기 때문에 그 아래 코드는 "관리자가 요청했다"는 전제 위에서 간단하게 쓸 수 있습니다.
- 검사가 뒤로 갈수록, 앞에서 이미 한 일(조회, 계산)을 버리게 되고 "여기까지 왔으면 누구지?"를 계속 신경 써야 합니다.
- 더 앞으로 당기면 컨트롤러에 오기 전(필터)에서 끊을 수 있습니다. 이것이 스프링 시큐리티가 하는 일입니다.

### 96강 메모: 스프링 시큐리티는 우리 인증 방식을 모른다

- 스프링 시큐리티는 "누가 로그인했는지 확인(인증)하고, 무엇을 할 수 있는지 정하는(인가)" 일을 **필터**에서 대신 해 주는 프레임워크입니다.
- 의존성만 넣고 아무 설정도 하지 않으면 기본 설정으로 동작합니다.
  - **모든 요청은 로그인한 사용자만** 쓸 수 있습니다.
  - 자체 사용자(`user` + 실행할 때마다 콘솔에 찍히는 비밀번호)와 기본 로그인 페이지(`/login`)를 씁니다.
  - 우리의 `apiKey`/`accessToken` 인증은 전혀 모릅니다. 그래서 올바른 헤더를 보내도 막습니다("독단적으로 작동").
- 실제로 의존성만 넣고 확인한 결과:
  - `./gradlew test`: 38개 중 34개 실패. 33개가 `No handler`, 즉 요청이 컨트롤러에 **도착하기도 전에** 필터에서 막혔습니다(나머지 1개는 `NoSuchElementException`. 요청이 막혀 처리되지 않았으니, 테스트가 뒤에서 찾는 데이터가 없었습니다).
  - `GET /api/v1/posts` → 401, Swagger 화면(`/swagger-ui/index.html`) → `/login`으로 이동.
- 직접 구현 vs 스프링 시큐리티:

| 구분 | 직접 구현(지금까지) | 스프링 시큐리티 |
|---|---|---|
| 권한 검사 위치 | 각 컨트롤러 메서드의 `if` | 필터, 설정, 애너테이션(`@PreAuthorize` 등) |
| 방식 | 코드로 직접 처리 | 설정으로 선언(선언적) |
| 유지보수 | 바꿀 때 여러 곳 수정 | 설정 한곳 수정 |
| 일관성 | 개발자마다 다를 수 있음 | 프레임워크가 보장 |

### 왜 바꾸나 (97강)

- 시큐리티를 쓰기로 했지만, 아직 우리 인증 방식을 시큐리티에 알려 주지 않았습니다. 그래서 일단 **시큐리티가 아무것도 막지 않게** 설정해 이전처럼 돌아가게 합니다. 인증 연결은 이후 강의에서 합니다.
- 함께 h2-console이 시큐리티 기본 보안 헤더 때문에 깨지지 않게 하고, REST API라서 필요 없는 CSRF 방어를 끕니다.

### 코드 상세 설명

> 줄 번호는 010 커밋 시점의 파일 기준입니다.

**`build.gradle.kts`**

전 (009):

```kotlin
25  	implementation("org.springframework.boot:spring-boot-starter-webmvc")
26  	implementation("org.springdoc:springdoc-openapi-starter-webmvc-ui:3.2.0")
...
36  	testImplementation("org.springframework.boot:spring-boot-starter-webmvc-test")
37  	testCompileOnly("org.projectlombok:lombok")
```

후 (010):

```kotlin
25  	implementation("org.springframework.boot:spring-boot-starter-webmvc")
26  	implementation("org.springframework.boot:spring-boot-starter-security")
27  	implementation("org.springdoc:springdoc-openapi-starter-webmvc-ui:3.2.0")
...
37  	testImplementation("org.springframework.boot:spring-boot-starter-webmvc-test")
38  	testImplementation("org.springframework.boot:spring-boot-starter-security-test")
39  	testCompileOnly("org.projectlombok:lombok")
```

- **[26]** 스프링 시큐리티 스타터입니다. 이 한 줄로 시큐리티 필터들이 모든 요청 앞에 자동으로 끼어듭니다.
- **[38]** 테스트에서 시큐리티를 다루는 도구(예: 가짜 로그인 사용자 `@WithMockUser`)입니다. 지금은 쓰지 않지만 참고 코드대로 함께 넣습니다.
- 아래 줄들은 한 줄씩 밀렸을 뿐 그대로입니다.

**`SecurityConfig.java`** (새 파일)

```java
 1  package com.back.global.security;
 2
 3  import lombok.RequiredArgsConstructor;
 4  import org.springframework.context.annotation.Bean;
 5  import org.springframework.context.annotation.Configuration;
 6  import org.springframework.security.config.annotation.web.builders.HttpSecurity;
 7  import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
 8  import org.springframework.security.config.annotation.web.configurers.HeadersConfigurer;
 9  import org.springframework.security.web.SecurityFilterChain;
10
11  @Configuration
12  @RequiredArgsConstructor
13  public class SecurityConfig {
14      @Bean
15      public SecurityFilterChain filterChain(HttpSecurity http) {
16          http
17                  .authorizeHttpRequests(
18                          auth -> auth
19                                  .requestMatchers("/favicon.ico").permitAll()
20                                  .requestMatchers("/h2-console/**").permitAll()
21                                  .requestMatchers("/**").permitAll()
22                                  .anyRequest().authenticated()
23                  )
24                  .headers(
25                          headers -> headers
26                                  .frameOptions(
27                                          HeadersConfigurer.FrameOptionsConfig::sameOrigin
28                                  )
29                  )
30                  .csrf(AbstractHttpConfigurer::disable);
31
32          return http.build();
33      }
34  }
```

- **[1]** 시큐리티 관련 설정을 모을 `global.security` 패키지입니다.
- **[3~9]** Lombok, 스프링 설정, 시큐리티 설정 도구들의 import입니다.
- **[11]** 설정 클래스입니다. 안의 `@Bean` 메서드가 만든 객체를 스프링이 관리합니다.
- **[12]** 지금은 주입받을 필드가 없지만, 나중에 필터 등을 주입받을 자리입니다(참고 코드 그대로).
- **[14~15]** `SecurityFilterChain` 빈을 직접 만듭니다. 이 빈이 있으면 시큐리티 기본 설정 대신 이 설정을 씁니다. `HttpSecurity`는 설정을 조립하는 도구입니다.
- **[17~23]** 인가 규칙입니다. 위에서부터 처음 맞는 규칙이 적용됩니다.
  - **[19]** 브라우저가 자동으로 요청하는 아이콘은 누구나 허용합니다.
  - **[20]** H2 DB 관리 화면은 누구나 허용합니다.
  - **[21]** `/**`(모든 주소)를 누구나 허용합니다. 사실상 시큐리티가 아무것도 막지 않게 합니다. 인증·인가는 지금까지처럼 `Rq`와 각 메서드의 검사가 합니다.
  - **[22]** 위에 안 걸린 나머지는 로그인 필요. [21]이 전부를 허용하므로 지금은 쓰이지 않지만, 나중에 [21]을 좁힐 때를 위한 기본값입니다.
  - [19~20]도 [21]에 포함되지만, 나중에 [21]을 바꿔도 이 둘은 계속 열려 있어야 해서 따로 적어 둡니다.
- **[24~29]** 응답 헤더 설정입니다. 시큐리티는 기본으로 `X-Frame-Options: DENY`를 붙여 다른 페이지가 이 페이지를 `iframe`으로 넣지 못하게 합니다(클릭재킹 방어). 그런데 h2-console은 화면을 `iframe`으로 나눠 그리므로 깨집니다. `sameOrigin`으로 바꿔 **같은 사이트 안의 iframe**은 허용합니다. 결과 화면의 `x-frame-options: SAMEORIGIN`이 이 설정입니다.
- **[30]** CSRF 방어를 끕니다. CSRF 방어가 켜져 있으면 POST·PUT·DELETE 요청마다 서버가 발급한 CSRF 토큰이 있어야 해서, 글쓰기 같은 API가 403으로 막힙니다. 이 서버는 화면(폼)을 그리지 않는 REST API이고, 인증 정보를 `Authorization` 헤더로 받거나 쿠키(`HttpOnly`, 기본 `SameSite=Lax`)로 받으므로 CSRF 토큰 방식이 필요 없습니다(98강에서 자세히).
- **[32]** 조립한 설정으로 필터 체인을 만들어 돌려줍니다.

**테스트 결과**

- 의존성만 넣었을 때: 38개 중 34개 실패(위 96강 메모).
- `SecurityConfig` 추가 후: `./gradlew test` 전체 통과 (38개, 테스트 코드 변경 없음).

**결과 화면**

전 (의존성만, `SecurityConfig` 없음): `http://localhost:8090/swagger-ui/index.html`에 들어가면 시큐리티 기본 로그인 페이지(`/login`)로 이동

![010 전](docs/images/010-swagger-before.png)

후 (010): Swagger에서 `user1`로 `POST /api/v1/posts` 실행 → 201. CSRF 토큰 없이 POST가 되고, 응답 헤더에 `x-frame-options: SAMEORIGIN`

![010 후](docs/images/010-write.png)

### 확인 질문과 답

- Q. `/**`를 전부 허용하면 시큐리티를 넣은 의미가 없지 않나요?
  - A. 지금은 그렇습니다. 이 커밋의 목표는 "시큐리티가 들어와도 기존 기능이 그대로 돌아가는 상태"를 만드는 것입니다. 관리자 API 검사도 여전히 각 메서드의 `isAdmin()`이 합니다. 우리 인증을 시큐리티에 연결한 뒤에 [21]을 좁혀 갑니다.
- Q. CSRF를 끄면 위험하지 않나요?
  - A. CSRF는 "브라우저가 자동으로 붙여 보내는 쿠키"를 악용하는 공격입니다. `Authorization` 헤더는 브라우저가 자동으로 붙이지 않고, 쿠키는 `SameSite=Lax`(기본값)라서 다른 사이트에서 보낸 POST에는 실리지 않습니다. 상태를 바꾸는 요청을 GET으로 만들지 않는다는 전제에서, REST API는 CSRF 토큰 없이도 안전합니다(98강).

## 커밋 011: 비밀번호를 BCrypt로 암호화해서 저장 (98~104강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/SecurityConfig.java` | `PasswordEncoder` 빈(`BCryptPasswordEncoder`) 등록 |
| `src/main/java/com/back/domain/member/member/service/MemberService.java` | 가입할 때 비밀번호 암호화, `checkPassword()` 추가 |
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | 로그인 비밀번호 비교를 `memberService.checkPassword()`로 |
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | `t1`에 암호화 저장 확인 2줄, `t7` 비밀번호 불일치 테스트 추가 |

- 98~103강은 개념만 있는 강의라 아래 메모로 남깁니다.
- 참고 코드는 `checkPassword()`의 오류 코드를 `401-1`로 바꿨습니다. 그런데 `401-1`은 바로 위의 "존재하지 않는 아이디입니다."와 같은 코드라, 원래 코드(`401-2`)를 그대로 썼습니다.
- 테스트 2가지(암호화 저장 확인, 비밀번호 불일치)는 참고 코드에 없지만 이번 변경을 확인하려고 추가했습니다.

### 98강 메모: REST API에서 CSRF 방어를 안 해도 되는 이유, 쿠키의 SameSite

- CSRF는 "다른 사이트가 사용자의 브라우저를 시켜, 자동으로 붙는 쿠키와 함께 우리 서버에 요청을 보내게 하는" 공격입니다.
- 쿠키의 `SameSite` 속성이 그 "자동으로 붙는" 범위를 정합니다.

| 옵션 | 쿠키가 전송되는 경우 | 보안성 |
|---|---|---|
| `None` | 다른 사이트에서 보낸 요청에도 전송(HTTPS 필수) | 낮음 |
| `Lax` | 같은 사이트 + 다른 사이트에서의 링크 이동·GET 폼 | 보통 |
| `Strict` | 같은 사이트에서만 | 높음 |

- 2020년 이후 대부분의 브라우저는 따로 정하지 않으면 `Lax`입니다. 그래서 다른 사이트에서 보낸 POST·PUT·DELETE에는 쿠키가 실리지 않습니다.
- 전제: 상태를 바꾸는 요청(글 작성·삭제, 회원정보 변경)은 GET으로 만들지 않고, CORS로 허용할 출처를 엄격히 관리합니다.
- 인증 정보 저장 방식(둘 다 CSRF에 안전):
  - 프론트·백 도메인을 맞출 수 있으면(`www.slog.gg`, `api.slog.gg`): 쿠키(`HttpOnly`, `SameSite=Lax`). fetch에 `credentials: "include"`가 필요합니다(쿠키 기준으로는 같은 사이트지만 Origin 기준으로는 다른 출처라서).
  - 그 밖의 경우: `localStorage`에 두고 `Authorization` 헤더에 직접 넣습니다. 브라우저가 자동으로 붙이지 않으니 CSRF가 성립하지 않습니다.

### 99강 메모: 시큐리티가 잘 작동하는 미래의 모습

- 지금: 요청 → `ApiV1AdmPostController.count()` 실행 → 그 안에서 인증(`rq.getActor()`)·인가(`isAdmin()`).
- 바라는 모습: 요청 → **스프링 시큐리티가 인증·인가** → 통과한 요청만 `count()` 실행. 그러면 컨트롤러에서 `Rq` 주입과 검사 4줄이 사라지고 `postService.count()`만 남습니다.
- 그런데 시큐리티는 다음을 모릅니다.
  - DB(JPA, `Member` 엔티티·리포지터리)
  - JWT(`accessToken`), `apiKey`(리프레시 토큰 역할), 그리고 둘을 같이 쓴다는 것
  - `Authorization` 헤더와 쿠키를 둘 다 받는다는 것

### 100강 메모: 시큐리티는 액션 메서드보다 먼저 작동한다

- **필터(Filter)**: 요청이 서버에 도착하면 가장 먼저 요청을 가로채 검사·가공합니다(학교 정문 경비). 시큐리티의 인증·인가가 여기서 일어납니다.
- **인터셉터(Interceptor)**: 필터 다음, 컨트롤러 직전에 한 번 더 확인합니다(교실 앞 선생님).
- 그래서 권한이 없으면 액션 메서드는 **아예 실행되지 않고** 바로 거절됩니다. 커밋 010에서 의존성만 넣었을 때 테스트가 `No handler`로 실패한 이유입니다.

### 101강 메모: 시큐리티에 우리가 맞춰야 한다

- 시큐리티는 보안을 위해 자기 방식대로 움직입니다. 시큐리티를 우리 방식으로 바꾸려 하기보다, **우리 인증 결과를 시큐리티가 알아듣는 형태로 넘겨 주는** 쪽으로 작업합니다.

### 102강 메모: 인증 여부를 최종 판단하는 필터가 있다

- 시큐리티의 많은 필터 중 `UsernamePasswordAuthenticationFilter` 근처에서 "인증되었는가"를 판단합니다.
- 그 **앞에** 우리가 만든 필터를 끼워 넣어, `apiKey`/`accessToken`으로 알아낸 사용자를 시큐리티가 이해하는 형태로 바꿔 둡니다. 그래야 뒤의 필터들이 올바르게 판단합니다.
- 흐름: 요청 → 시큐리티 시작 → **우리 필터**(JWT·apiKey → 시큐리티용 인증 정보) → 인증 → 인가 → 컨트롤러.

### 103강 메모: 타임리프보다 REST API에서 시큐리티 작업이 많은 이유

- 타임리프 같은 서버 렌더링 사이트는 폼 로그인·세션·쿠키라는 시큐리티 기본 방식 그대로라, 설정만으로 대부분 해결됩니다.
- REST API + JWT는 세션 대신 토큰을 헤더로 주고받습니다. 시큐리티 기본 동작과 달라서, 필터를 만들고 인증 객체를 직접 만들어 주는 추가 작업이 필요합니다.

### 왜 바꾸나 (104강)

- 지금은 DB의 `password` 컬럼에 `1234`가 **그대로** 들어 있습니다. 암호화해서 저장해야 하는 이유:
  1. DB가 해킹당해도 비밀번호 원문이 새지 않습니다(사람들은 여러 사이트에 같은 비밀번호를 씁니다).
  2. 내부 직원·개발자도 원문을 볼 수 없습니다.
  3. 법(개인정보 보호 관련)으로 정해져 있습니다.
- **되돌릴 수 없는(단방향) 암호화**를 씁니다. 저장된 값에서 원래 비밀번호를 알아낼 수 없고, 로그인할 때는 입력값을 같은 방식으로 검사해 저장값과 맞는지만 확인합니다.
- 시큐리티 의존성에 들어 있는 `BCryptPasswordEncoder`를 씁니다. BCrypt는 같은 비밀번호라도 매번 다른 소금값(salt)을 섞어서 결과가 달라지고, 일부러 느리게 계산해 무차별 대입을 어렵게 합니다.

### 코드 상세 설명

> 줄 번호는 011 커밋 시점의 파일 기준입니다.

**`SecurityConfig.java`**

전 (010):

```java
 8  import org.springframework.security.config.annotation.web.configurers.HeadersConfigurer;
 9  import org.springframework.security.web.SecurityFilterChain;
10
11  @Configuration
12  @RequiredArgsConstructor
13  public class SecurityConfig {
14      @Bean
15      public SecurityFilterChain filterChain(HttpSecurity http) {
```

후 (011):

```java
 8  import org.springframework.security.config.annotation.web.configurers.HeadersConfigurer;
 9  import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
10  import org.springframework.security.crypto.password.PasswordEncoder;
11  import org.springframework.security.web.SecurityFilterChain;
12
13  @Configuration
14  @RequiredArgsConstructor
15  public class SecurityConfig {
16      @Bean
17      public PasswordEncoder passwordEncoder() {
18          return new BCryptPasswordEncoder();
19      }
20
21      @Bean
22      public SecurityFilterChain filterChain(HttpSecurity http) {
```

- **[9~10]** BCrypt 구현체와 그 인터페이스 `PasswordEncoder`의 import입니다. 두 줄 늘어서 아래가 2씩 밀렸습니다.
- **[16~19]** `PasswordEncoder` 빈을 등록합니다. 반환 타입을 인터페이스로 두어, 쓰는 쪽(`MemberService`)은 "비밀번호 암호화 도구"만 알고 BCrypt인지는 모르게 합니다. 나중에 알고리즘을 바꿔도 이 메서드만 고치면 됩니다.
- **[20]** 빈 줄입니다. 그 아래 `filterChain`은 위치만 밀렸고 내용은 그대로입니다(전 [14~] → 후 [21~]).

**`MemberService.java`**

전 (010):

```java
 6  import lombok.RequiredArgsConstructor;
 7  import org.springframework.stereotype.Service;
...
15  public class MemberService {
16      private final AuthTokenService authTokenService;
17      private final MemberRepository memberRepository;
...
23      public Member join(String username, String password, String nickname) {
24          findByUsername(username)
25                  .ifPresent(_ -> {
26                      throw new ServiceException("409-1", "이미 존재하는 아이디입니다.");
27                  });
28
29          Member member = new Member(username, password, nickname);
30
31          return memberRepository.save(member);
32      }
33
34      public Optional<Member> findByUsername(String username) {
```

후 (011):

```java
 6  import lombok.RequiredArgsConstructor;
 7  import org.springframework.security.crypto.password.PasswordEncoder;
 8  import org.springframework.stereotype.Service;
...
16  public class MemberService {
17      private final AuthTokenService authTokenService;
18      private final PasswordEncoder passwordEncoder;
19
20      private final MemberRepository memberRepository;
...
26      public Member join(String username, String password, String nickname) {
27          findByUsername(username)
28                  .ifPresent(_ -> {
29                      throw new ServiceException("409-1", "이미 존재하는 아이디입니다.");
30                  });
31
32          password = passwordEncoder.encode(password);
33
34          Member member = new Member(username, password, nickname);
35
36          return memberRepository.save(member);
37      }
38
39      public void checkPassword(Member member, String password) {
40          if (!passwordEncoder.matches(password, member.getPassword()))
41              throw new ServiceException("401-2", "비밀번호가 일치하지 않습니다.");
42      }
43
44      public Optional<Member> findByUsername(String username) {
```

- **[7]** `PasswordEncoder` import입니다.
- **[18]** `SecurityConfig`에서 등록한 빈을 생성자 주입으로 받습니다. **[19]** 빈 줄로 "도구들"과 리포지터리를 구분합니다(참고 코드 그대로).
- **[32]** 가입할 때 비밀번호를 암호화한 값으로 바꿉니다. 엔티티를 만들기 **전에** 바꾸므로 DB에는 처음부터 암호화된 값만 들어갑니다. 가입은 모두 이 메서드를 거치므로(초기 데이터 `BaseInitData` 포함) 한 곳만 고치면 됩니다.
- **[34~36]** 그대로입니다(전 [29~31]).
- **[39~42]** 비밀번호 확인을 서비스로 옮깁니다. 암호화된 값은 `equals`로 비교할 수 없습니다(같은 `1234`도 암호화할 때마다 결과가 다름). `matches(입력값, 저장값)`가 저장값 안의 소금값으로 입력값을 다시 계산해 비교합니다. 틀리면 기존과 같은 `401-2`를 던집니다.

**`ApiV1MemberController.java`**

전 (010):

```java
89          if (!member.getPassword().equals(reqBody.password()))
90              throw new ServiceException("401-2", "비밀번호가 일치하지 않습니다.");
```

후 (011):

```java
89          memberService.checkPassword(
90                  member,
91                  reqBody.password()
92          );
```

- **[89~92]** 컨트롤러가 비밀번호를 직접 `equals`로 비교하던 2줄을 서비스 호출로 바꿨습니다. 저장값이 암호화되어 있어 `equals`는 항상 실패하고, "어떻게 비교하는지"(암호화 방식)는 서비스가 알아야 할 일이기 때문입니다. 틀리면 서비스가 예외를 던지므로 다음 줄로 넘어가지 않습니다.

**`ApiV1MemberControllerTest.java`**

전 (010):

```java
33      @Autowired
34      private MockMvc mvc;
...
64                  .andExpect(jsonPath("$.data.name").value(member.getName()));
65      }
```

후 (011):

```java
13  import org.springframework.security.crypto.password.PasswordEncoder;
...
33      @Autowired
34      private MockMvc mvc;
35      @Autowired
36      private PasswordEncoder passwordEncoder;
...
67                  .andExpect(jsonPath("$.data.name").value(member.getName()));
68
69          assertThat(member.getPassword()).isNotEqualTo("1234");
70          assertThat(passwordEncoder.matches("1234", member.getPassword())).isTrue();
71      }
```

- **[13], [35~36]** 테스트에서도 같은 `PasswordEncoder` 빈을 받아 씁니다. 세 줄이 늘어 아래가 3씩 밀렸습니다.
- **[69]** 가입한 회원의 저장된 비밀번호가 입력한 `1234` 그대로가 **아님**을 확인합니다(암호화되었는가).
- **[70]** 그래도 `matches`로는 `1234`와 맞는다고 나오는지 확인합니다(올바르게 암호화되었는가).

새 테스트 `t7`:

```java
235      @Test
236      @DisplayName("로그인, 비밀번호 불일치")
237      void t7() throws Exception {
238          ResultActions resultActions = mvc
239                  .perform(
240                          post("/api/v1/members/login")
241                                  .contentType(MediaType.APPLICATION_JSON)
242                                  .content("""
243                                          {
244                                              "username": "user1",
245                                              "password": "wrong-password"
246                                          }
247                                          """.stripIndent())
248                  )
249                  .andDo(print());
250
251          resultActions
252                  .andExpect(handler().handlerType(ApiV1MemberController.class))
253                  .andExpect(handler().methodName("login"))
254                  .andExpect(status().isUnauthorized())
255                  .andExpect(jsonPath("$.resultCode").value("401-2"))
256                  .andExpect(jsonPath("$.msg").value("비밀번호가 일치하지 않습니다."));
257      }
```

- **[240~247]** `user1`로, 틀린 비밀번호로 로그인합니다.
- **[252~256]** `login`이 처리했고, 401·`401-2`·"비밀번호가 일치하지 않습니다."인지 확인합니다. `t2`(올바른 비밀번호 로그인)는 그대로 통과하므로, 맞는 비밀번호는 통과·틀린 비밀번호는 거절이 둘 다 확인됩니다.

**테스트 결과**: `./gradlew test` 전체 통과 (39개, `t7` 1개 늘어남).

**개발 DB 주의**: 개발용 DB 파일(`db_dev.mv.db`, git에서 제외됨)에는 이전 실행 때 넣은 평문 `1234`가 남아 있어서, 이 커밋부터는 로그인이 실패합니다. 초기 데이터는 회원이 하나도 없을 때만 만들어지므로, `db_dev.mv.db`를 지우고 다시 실행해야 암호화된 초기 데이터가 들어갑니다.

**결과 화면**: `db_dev.mv.db`를 지우고 실행한 뒤 `/h2-console`에서 `SELECT ID, USERNAME, PASSWORD FROM MEMBER` 실행. 모든 비밀번호가 `$2a$10$…`(BCrypt, 비용 10) 형태이고, 다섯 명 모두 원래 `1234`인데 값이 전부 다릅니다(소금값). 이 상태에서 `user1`/`1234` 로그인은 200, 틀린 비밀번호는 401이었습니다.

![011 h2 member](docs/images/011-h2-member.png)

### 확인 질문과 답

- Q. 다섯 명 모두 비밀번호가 `1234`인데 왜 저장값이 다 다른가요?
  - A. BCrypt가 암호화할 때마다 무작위 소금값(salt)을 섞기 때문입니다. 소금값은 결과 문자열 안(`$2a$10$` 뒤 22글자)에 함께 저장되므로, `matches`는 그 소금값을 꺼내 입력값을 같은 방식으로 다시 계산해 비교할 수 있습니다. 같은 비밀번호끼리 같은 값이 되지 않아서, 미리 계산해 둔 표(레인보우 테이블)로 한꺼번에 알아내는 공격이 통하지 않습니다.
- Q. "비밀번호 찾기"에서 원래 비밀번호를 알려 줄 수 있나요?
  - A. 없습니다. 단방향 암호화라 서버도 원문을 모릅니다. 그래서 보통 "비밀번호 재설정"(새 비밀번호를 정하게 함)으로 처리합니다.

## 커밋 012: `UsernamePasswordAuthenticationFilter` 앞에서 작동하는 커스텀 필터 추가 (105강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | 새 파일. 요청마다 한 번 실행되는 필터, 지금은 요청 주소를 DEBUG 로그로만 남김 |
| `src/main/java/com/back/global/security/SecurityConfig.java` | 필터 주입, `addFilterBefore(…, UsernamePasswordAuthenticationFilter.class)`로 시큐리티 필터 체인에 등록 |
| `src/main/resources/application.yaml` | `com.back: DEBUG` 로그 레벨 추가 |

참고 코드는 105강을 네 커밋(필터 추가 → 체인에 등록 → `System.out.println` 대신 `logger.debug` → 로그 레벨 DEBUG)으로 나눴습니다. 각각 1~3줄이고 "우리 필터를 정확한 자리에 끼운다"는 한 개념이라 하나로 합쳤습니다. 중간 단계의 `System.out.println`은 바로 다음 커밋에서 바뀌므로 최종 모습(`logger.debug`)만 남겼습니다.

### 왜 추가하나

- 102강에서 정리한 대로, 시큐리티는 `UsernamePasswordAuthenticationFilter` 근처에서 "인증되었는가"를 판단합니다. 그 **앞에** 우리 필터가 있어야, 나중에 `apiKey`/`accessToken`으로 알아낸 사용자를 시큐리티가 이해하는 형태로 미리 넣어 둘 수 있습니다.
- 이번 커밋은 그 **자리만** 잡습니다. 필터는 아직 아무것도 바꾸지 않고, 정말로 모든 요청마다 그 자리에서 실행되는지 로그로 확인합니다. 실제 인증 처리는 이후 강의에서 채웁니다.

### 코드 상세 설명

> 줄 번호는 012 커밋 시점의 파일 기준입니다.

**`CustomAuthenticationFilter.java`** (새 파일)

```java
 1  package com.back.global.security;
 2
 3  import jakarta.servlet.FilterChain;
 4  import jakarta.servlet.ServletException;
 5  import jakarta.servlet.http.HttpServletRequest;
 6  import jakarta.servlet.http.HttpServletResponse;
 7  import lombok.RequiredArgsConstructor;
 8  import org.springframework.stereotype.Component;
 9  import org.springframework.web.filter.OncePerRequestFilter;
10
11  import java.io.IOException;
12
13  @Component
14  @RequiredArgsConstructor
15  public class CustomAuthenticationFilter extends OncePerRequestFilter {
16      @Override
17      protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
18          logger.debug("Processing request for " + request.getRequestURI());
19
20          filterChain.doFilter(request, response);
21      }
22  }
```

- **[1]** `SecurityConfig`와 같은 `global.security` 패키지입니다. 시큐리티 관련 코드를 한곳에 모읍니다.
- **[3~6]** 서블릿 필터가 다루는 요청·응답·다음 필터(`FilterChain`)와 예외 타입의 import입니다.
- **[7~9]** Lombok, 스프링 빈 등록(`@Component`), 필터의 부모 클래스 `OncePerRequestFilter`의 import입니다.
- **[13]** 스프링 빈으로 등록합니다. 그래야 `SecurityConfig`가 주입받아 시큐리티 체인에 넣을 수 있습니다.
- **[14]** 지금은 필드가 없지만, 다음 강의에서 `MemberService`·`Rq` 같은 것을 주입받을 자리입니다.
- **[15]** `OncePerRequestFilter`를 상속합니다. 이름 그대로 **한 요청에 한 번만** 실행되도록 보장해 주는 필터입니다. `@Component`라서 서블릿 컨테이너 필터로도 자동 등록되고([결과 화면] 첫 줄 `configured for use`), 시큐리티 체인에도 등록되는데, 이 부모 클래스 덕분에 두 번 실행되지 않습니다(아래 로그에서 요청 하나당 한 줄).
- **[16~17]** 필터가 할 일을 적는 메서드입니다. 요청(`request`), 응답(`response`), 그리고 "다음 필터로 넘기는 손잡이"(`filterChain`)를 받습니다.
- **[18]** 어떤 주소의 요청이 이 필터를 지나가는지 DEBUG 레벨로 남깁니다. `logger`는 부모 클래스(`GenericFilterBean`)가 이미 만들어 둔 로거입니다. `System.out.println`과 달리 레벨로 켜고 끌 수 있고, 시간·스레드·클래스 이름이 함께 찍힙니다.
- **[20]** **다음 필터로 요청을 넘깁니다.** 이 줄이 없으면 요청이 여기서 멈춰 컨트롤러까지 가지 못하고 빈 응답이 나갑니다(107강의 실험 2가 바로 이것). 필터는 "검사·가공 후 넘기기"가 기본입니다.

**`SecurityConfig.java`**

전 (011):

```java
11  import org.springframework.security.web.SecurityFilterChain;
12
13  @Configuration
14  @RequiredArgsConstructor
15  public class SecurityConfig {
16      @Bean
17      public PasswordEncoder passwordEncoder() {
...
37                  .csrf(AbstractHttpConfigurer::disable);
38
39          return http.build();
```

후 (012):

```java
11  import org.springframework.security.web.SecurityFilterChain;
12  import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
13
14  @Configuration
15  @RequiredArgsConstructor
16  public class SecurityConfig {
17      private final CustomAuthenticationFilter customAuthenticationFilter;
18
19      @Bean
20      public PasswordEncoder passwordEncoder() {
...
40                  .csrf(AbstractHttpConfigurer::disable)
41                  .addFilterBefore(customAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);
42
43          return http.build();
```

- **[12]** 기준이 될 시큐리티 필터 클래스의 import입니다.
- **[17]** 우리 필터를 주입받습니다. 커밋 010에서 미리 붙여 둔 `@RequiredArgsConstructor`가 이제 쓰입니다. **[18]** 빈 줄.
- **[40]** 전에는 여기서 `;`로 끝났는데, 뒤에 설정을 하나 더 잇기 위해 `;`를 뺐습니다.
- **[41]** 시큐리티 필터 체인에서 `UsernamePasswordAuthenticationFilter` **바로 앞에** 우리 필터를 끼웁니다. "인증되었나"를 판단하는 필터보다 먼저 실행되게 하려는 것입니다.

**`application.yaml`**

전 (011):

```yaml
23  logging:
24    level:
25      org.hibernate.orm.jdbc.bind: TRACE
```

후 (012):

```yaml
23  logging:
24    level:
25      com.back: DEBUG
26      org.hibernate.orm.jdbc.bind: TRACE
```

- **[25]** `com.back` 패키지와 그 아래 모든 클래스의 로그 레벨을 DEBUG로 낮춥니다. 스프링 부트 기본 레벨은 INFO라서, 이 줄이 없으면 [18]의 `logger.debug`는 찍히지 않습니다. 반대로 운영에서는 이 줄을 빼거나 INFO로 올려 디버그 로그를 끌 수 있습니다(`System.out.println`으로는 못 하는 일).

**테스트 결과**: `./gradlew test` 전체 통과 (39개, 개수 그대로). 필터가 요청을 그대로 다음으로 넘기므로 동작은 바뀌지 않습니다.

**결과 화면**: API 응답은 그대로라 Swagger 대신 서버 콘솔 로그를 캡처했습니다. 서버를 띄우고 `GET /api/v1/posts`, `GET /api/v1/posts/1`을 보낸 뒤 `CustomAuthenticationFilter` 줄만 추렸습니다. 요청마다 딱 한 줄씩 찍힙니다.

![012 필터 로그](docs/images/012-filter-log.png)

### 확인 질문과 답

- Q. [20] `filterChain.doFilter(...)`를 지우면 어떻게 되나요?
  - A. 요청이 우리 필터에서 멈춥니다. 뒤의 시큐리티 필터도, 컨트롤러도 실행되지 않고 아무 내용 없는 200 응답이 나갑니다. 필터는 막을 이유가 없으면 반드시 다음으로 넘겨야 합니다.
- Q. `addFilterBefore`를 빼면 이 필터는 실행되지 않나요?
  - A. 실행은 됩니다. `@Component`라서 서블릿 필터로 자동 등록되기 때문입니다. 다만 그때는 시큐리티 필터 체인 **밖에서**, 시큐리티와 상관없는 순서로 실행됩니다. "시큐리티가 인증을 판단하기 직전"이라는 정확한 자리를 보장하려고 `addFilterBefore`로 체인 안에 넣습니다.

## 커밋 013: 필터에서 인증이 필요 없는 요청은 통과, `apiKey`·`accessToken` 꺼내기, 순환 참조 해결 (106~108강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | `Rq` 주입. API가 아니거나 인증이 필요 없는 API면 통과, 그 밖에는 헤더·쿠키에서 `apiKey`·`accessToken`을 꺼내 DEBUG 로그 |
| `src/main/java/com/back/global/rq/Rq.java` | `getHeader()`, `getCookieValue()`를 `private` → `public` |
| `src/main/java/com/back/global/security/SecurityConfig.java` | `PasswordEncoder` 빈과 import 2줄 제거(→ `AppConfig`로 이동) |
| `src/main/java/com/back/global/app/AppConfig.java` | `PasswordEncoder` 빈 추가 |

- 106강은 개념만 있는 강의라 아래 메모로 남깁니다.
- 107강은 필터 실험 두 개를 하고 원래대로 되돌리는 강의입니다. 최종 코드가 바뀌지 않으므로 커밋하지 않고, 직접 실험한 결과만 메모로 남깁니다.
- 108강의 참고 커밋 두 개(필터 구현 → 순환 참조 해결)는 첫 커밋만으로는 앱이 뜨지 않으므로 하나로 합쳤습니다.

### 106강 메모: 로그 레벨

| 레벨 | 숫자 | 설명 |
|---|---|---|
| TRACE | 0 | 가장 상세, 디버깅용 |
| DEBUG | 1 | 개발·디버깅용 상세 정보 |
| INFO | 2 | 스프링 부트 기본값, 일반 정보·서비스 상태 |
| WARN | 3 | 경고, 문제 가능성 |
| ERROR | 4 | 에러, 예외 발생 |
| FATAL | 5 | 치명적 에러 |

- 정한 레벨 **이상**만 출력됩니다. 기본이 INFO라서 커밋 012에서 `com.back: DEBUG`를 넣기 전에는 `logger.debug`가 보이지 않았습니다.
- 운영에서는 보통 INFO 이상, 개발·테스트에서는 DEBUG로 낮추는 것이 좋습니다.

### 107강 메모: 필터 실험 (커밋하지 않음)

직접 코드를 바꿔 서버를 띄워 확인하고 되돌렸습니다.

- **실험 1**: 필터에서 `/api/`로 시작하는 요청이면 `filterChain.doFilter` 대신 직접 응답을 쓰고 `return`.

  ```java
  if (request.getRequestURI().startsWith("/api/")) {
      response.setStatus(HttpServletResponse.SC_NOT_FOUND);
      response.setContentType("application/json;charset=UTF-8");
      response.getWriter().write("{\"resultCode\": \"404-1\", \"msg\": \"메롱\"}");
      return;
  }
  ```

  - 결과: `GET /api/v1/posts/1` → `404`, 본문 `{"resultCode": "404-1", "msg": "메롱"}`. 컨트롤러는 실행되지 않습니다. `/swagger-ui/index.html`(API 아님)은 그대로 200.
  - 의미: 필터는 컨트롤러보다 먼저 실행되고, **요청을 여기서 끝내 버릴 수 있습니다**(입구컷). 시큐리티가 401·403을 내는 것도 이런 방식입니다.
- **실험 2**: `filterChain.doFilter(request, response);`를 주석 처리.
  - 결과: `GET /api/v1/posts/1`도 `/swagger-ui/index.html`도 **200, 본문 0바이트**. 아무 응답도 쓰지 않고 다음으로도 넘기지 않았으니 빈 응답이 나갑니다.
  - 의미: 막을 이유가 없으면 반드시 `doFilter`로 넘겨야 합니다.
- **원상복구**: 커밋 012 상태로 되돌렸습니다.

### 왜 바꾸나 (108강)

- 우리 필터가 앞으로 할 일은 "`apiKey`/`accessToken`으로 누구인지 알아내 시큐리티에 알려 주기"입니다. 그 첫 단계로 **인증 정보를 꺼내는 것**까지 합니다. 꺼내는 규칙은 `Rq.getActor()`와 같습니다(`Authorization: Bearer {apiKey} {accessToken}` 헤더 우선, 없으면 쿠키).
- 모든 요청에 이 일을 할 필요는 없습니다. API가 아닌 요청(Swagger 화면, h2-console 등)과 로그인처럼 인증 전에 부르는 API는 **바로 통과**시킵니다(입구컷을 반대로, "할 일 없으면 빨리 내보내기").
- 필터가 `Rq`를 주입받자 앱이 아예 뜨지 않았습니다(순환 참조). 그래서 `PasswordEncoder` 빈을 `SecurityConfig`에서 `AppConfig`로 옮겨 고리를 끊습니다.

### 순환 참조가 생긴 이유

필터에 `Rq`만 주입하고 `./gradlew test`를 돌리면 39개가 모두 실패합니다. 스프링 컨텍스트가 만들어지지 않기 때문입니다.

```
Error creating bean with name 'memberService': Requested bean is currently in creation:
Is there an unresolvable circular reference or an asynchronous initialization dependency?
```

로그를 따라가면 생성자 주입이 이렇게 한 바퀴를 돕니다.

```
memberService ─(PasswordEncoder 필요)→ securityConfig ─(필터 필요)→ customAuthenticationFilter
      ↑                                                                    │
      └──────────────(MemberService 필요)── rq ←─────(Rq 필요)─────────────┘
```

- `PasswordEncoder` 빈을 `SecurityConfig`가 만들고 있어서, `MemberService`를 만들려면 `SecurityConfig`가 먼저 있어야 했습니다.
- `SecurityConfig`는 생성자로 필터를, 필터는 `Rq`를, `Rq`는 `MemberService`를 원합니다.
- 생성자 주입끼리 원을 이루면 누구도 먼저 만들어질 수 없습니다.
- 해결: `PasswordEncoder`를 아무것도 주입받지 않는 `AppConfig`로 옮깁니다. 그러면 `MemberService → AppConfig`에서 끝나 고리가 끊깁니다. "비밀번호 암호화 도구"는 시큐리티 필터 설정과 상관없는 앱 전체의 도구라 `AppConfig`에 두는 것이 더 자연스럽기도 합니다.

### 코드 상세 설명

> 줄 번호는 013 커밋 시점의 파일 기준입니다.

**`CustomAuthenticationFilter.java`**

전 (012):

```java
 1  package com.back.global.security;
 2
 3  import jakarta.servlet.FilterChain;
...
11  import java.io.IOException;
12
13  @Component
14  @RequiredArgsConstructor
15  public class CustomAuthenticationFilter extends OncePerRequestFilter {
16      @Override
17      protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
18          logger.debug("Processing request for " + request.getRequestURI());
19
20          filterChain.doFilter(request, response);
21      }
22  }
```

후 (013):

```java
 1  package com.back.global.security;
 2
 3  import com.back.global.exception.ServiceException;
 4  import com.back.global.rq.Rq;
 5  import jakarta.servlet.FilterChain;
...
13  import java.io.IOException;
14  import java.util.List;
15
16  @Component
17  @RequiredArgsConstructor
18  public class CustomAuthenticationFilter extends OncePerRequestFilter {
19      private final Rq rq;
20
21      @Override
22      protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
23          logger.debug("Processing request for " + request.getRequestURI());
24
25          // API 요청이 아니라면 패스
26          if (!request.getRequestURI().startsWith("/api/")) {
27              filterChain.doFilter(request, response);
28              return;
29          }
30
31          // 인증, 인가가 필요없는 API 요청이라면 패스
32          if (List.of("/api/v1/members/login", "/api/v1/members/logout", "/api/v1/members/join").contains(request.getRequestURI())) {
33              filterChain.doFilter(request, response);
34              return;
35          }
36
37          String apiKey;
38          String accessToken;
39
40          String headerAuthorization = rq.getHeader("Authorization", "");
41
42          if (!headerAuthorization.isBlank()) {
43              if (!headerAuthorization.startsWith("Bearer "))
44                  throw new ServiceException("401-2", "Authorization 헤더가 Bearer 형식이 아닙니다.");
45
46              String[] headerAuthorizationBits = headerAuthorization.split(" ", 3);
47
48              apiKey = headerAuthorizationBits[1];
49              accessToken = headerAuthorizationBits.length == 3 ? headerAuthorizationBits[2] : "";
50          } else {
51              apiKey = rq.getCookieValue("apiKey", "");
52              accessToken = rq.getCookieValue("accessToken", "");
53          }
54
55          logger.debug("apiKey : " + apiKey);
56          logger.debug("accessToken : " + accessToken);
57
58          filterChain.doFilter(request, response);
59      }
60  }
```

- **[3~4]** 형식이 틀린 헤더에 던질 `ServiceException`, 헤더·쿠키를 읽을 `Rq`의 import입니다. **[14]** [32]의 `List.of`용 import입니다.
- **[19]** `Rq`를 주입받습니다. 헤더·쿠키를 읽는 코드가 이미 `Rq`에 있으니 다시 쓰지 않고 빌려 씁니다. `Rq`는 싱글톤이지만, 안에 주입된 `HttpServletRequest`가 스프링이 넣어 준 프록시라서 호출할 때마다 **지금 처리 중인 요청**을 가리킵니다. 그래서 필터에서 써도 매 요청의 헤더·쿠키를 읽습니다.
- **[25~29]** 주소가 `/api/`로 시작하지 않으면(Swagger 화면, h2-console, favicon 등) 인증 정보를 볼 필요가 없으니 **바로 다음 필터로 넘기고 끝**냅니다. `return`이 없으면 아래 코드까지 실행되므로 꼭 있어야 합니다.
- **[31~35]** 로그인·로그아웃처럼 아직 인증 정보가 없거나 필요 없는 API도 바로 통과시킵니다.
  - 참고 코드 그대로 `/api/v1/members/join`이 들어 있지만, 이 프로젝트의 회원가입 주소는 `POST /api/v1/members`라서 이 항목은 실제로는 걸리지 않습니다. 지금은 아래에서 값을 꺼내 로그만 남기므로 동작에 영향은 없습니다.
- **[37~38]** 꺼낼 두 값입니다. 아래 `if`/`else` 양쪽에서 반드시 값이 들어가므로 초기값 없이 선언합니다.
- **[40]** `Authorization` 헤더를 읽습니다. 없으면 빈 문자열입니다.
- **[42~49]** 헤더가 있으면 `Bearer {apiKey} {accessToken}` 형식으로 보고 나눕니다(`Rq.getActor()`와 같은 규칙).
  - **[43~44]** `Bearer `로 시작하지 않으면 401-2를 던집니다. 다만 필터에서 던진 예외는 컨트롤러 밖이라 `GlobalExceptionHandler`가 잡지 못합니다. 예쁜 `RsData` 응답으로 바꾸는 일은 이후 강의 몫입니다.
  - **[46]** 공백으로 최대 3조각으로 나눕니다(`Bearer`, `apiKey`, `accessToken`).
  - **[48~49]** 둘째 조각이 `apiKey`, 셋째 조각이 있으면 `accessToken`, 없으면 빈 문자열입니다(`apiKey`만 보내는 경우).
- **[50~53]** 헤더가 없으면 쿠키 `apiKey`, `accessToken`에서 꺼냅니다(브라우저 로그인 방식).
- **[55~56]** 꺼낸 값을 DEBUG 로그로 확인합니다. 다음 강의에서 이 값으로 회원을 찾아 시큐리티에 넘기게 됩니다. (토큰을 로그에 남기는 것은 개발 중 확인용이고, 운영에서는 레벨을 올려 찍히지 않게 해야 합니다.)
- **[58]** 아직은 꺼내기만 하고 막지는 않으므로 항상 다음 필터로 넘깁니다.

**`Rq.java`**

전 (012):

```java
79      private String getHeader(String name, String defaultValue) {
...
96      private String getCookieValue(String name, String defaultValue) {
```

후 (013):

```java
79      public String getHeader(String name, String defaultValue) {
...
96      public String getCookieValue(String name, String defaultValue) {
```

- **[79], [96]** 필터([40], [51~52])가 쓸 수 있게 `public`으로 엽니다. 몸체는 그대로입니다.

**`SecurityConfig.java`**

전 (012):

```java
 8  import org.springframework.security.config.annotation.web.configurers.HeadersConfigurer;
 9  import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
10  import org.springframework.security.crypto.password.PasswordEncoder;
11  import org.springframework.security.web.SecurityFilterChain;
...
17      private final CustomAuthenticationFilter customAuthenticationFilter;
18
19      @Bean
20      public PasswordEncoder passwordEncoder() {
21          return new BCryptPasswordEncoder();
22      }
23
24      @Bean
25      public SecurityFilterChain filterChain(HttpSecurity http) {
```

후 (013):

```java
 8  import org.springframework.security.config.annotation.web.configurers.HeadersConfigurer;
 9  import org.springframework.security.web.SecurityFilterChain;
...
15      private final CustomAuthenticationFilter customAuthenticationFilter;
16
17      @Bean
18      public SecurityFilterChain filterChain(HttpSecurity http) {
```

- 전 **[9~10]** BCrypt import 2줄, 전 **[19~23]** `passwordEncoder()` 빈 5줄을 지웠습니다. 순환 고리에서 `MemberService → SecurityConfig` 연결을 끊는 변경입니다. 나머지(필터 체인 설정)는 그대로입니다.

**`AppConfig.java`**

전 (012):

```java
 3  import org.springframework.beans.factory.annotation.Autowired;
 4  import org.springframework.context.annotation.Configuration;
 5  import org.springframework.core.env.Environment;
...
28      public static boolean isNotProd() {
29          return !isProd();
30      }
31  }
```

후 (013):

```java
 3  import org.springframework.beans.factory.annotation.Autowired;
 4  import org.springframework.context.annotation.Bean;
 5  import org.springframework.context.annotation.Configuration;
 6  import org.springframework.core.env.Environment;
 7  import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
 8  import org.springframework.security.crypto.password.PasswordEncoder;
...
31      public static boolean isNotProd() {
32          return !isProd();
33      }
34
35      @Bean
36      public PasswordEncoder passwordEncoder() {
37          return new BCryptPasswordEncoder();
38      }
39  }
```

- **[4], [7~8]** `@Bean`과 BCrypt 관련 import입니다.
- **[35~38]** `SecurityConfig`에 있던 것과 똑같은 빈입니다. `AppConfig`는 생성자로 아무것도 주입받지 않으므로 다른 빈과 고리를 만들지 않습니다. `MemberService`는 빈 타입(`PasswordEncoder`)으로 주입받으므로 고칠 필요가 없습니다.

**테스트 결과**

- 필터에 `Rq`만 주입했을 때: 39개 모두 실패(순환 참조로 스프링 컨텍스트 생성 실패).
- `PasswordEncoder`를 `AppConfig`로 옮긴 뒤: `./gradlew test` 전체 통과 (39개).

**결과 화면**: API 응답은 그대로라 서버 콘솔 로그를 캡처했습니다. Swagger 화면·로그인은 바로 통과(주소 한 줄만), `GET /api/v1/members/me`는 헤더로 보내든 쿠키로 보내든 `apiKey`·`accessToken`을 꺼냅니다.

![013 필터 로그](docs/images/013-filter-log.png)

### 확인 질문과 답

- Q. [28], [34]의 `return`을 빠뜨리면 어떻게 되나요?
  - A. `doFilter`로 뒤쪽(컨트롤러까지)을 다 실행한 다음, 다시 돌아와서 아래 코드를 계속 실행합니다. 마지막 [58]에서 `doFilter`를 **한 번 더** 부르게 되어 같은 요청이 두 번 처리되는 이상한 일이 생깁니다. 필터에서 "여기서 넘기고 끝"이면 `doFilter` 뒤에 `return`을 붙입니다.
- Q. 순환 참조를 `@Lazy` 같은 것으로 풀 수도 있지 않나요?
  - A. 가능은 합니다. 하지만 고리 자체가 "암호화 도구가 엉뚱한 곳(시큐리티 필터 설정)에 있어서" 생긴 것이라, 빈을 제자리(`AppConfig`)로 옮겨 고리를 없애는 쪽이 원인을 고치는 방법입니다.

## 커밋 014: 필터는 로그인 안 한 요청도 통과시킨다 (109~110강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | `apiKey`도 `accessToken`도 없으면 바로 다음 필터로 넘기는 8줄 추가 |

109강은 개념만 있는 강의(커밋 013에서 해결한 순환 참조 오류 해설)라 아래 메모로 남깁니다.

### 109강 메모: 순환 참조 오류 읽는 법

앱을 실행(`bootRun`)하면 순환 참조는 이런 그림으로 나옵니다.

```
The dependencies of some of the beans in the application context form a cycle:
┌─────┐
|  customAuthenticationFilter
↑     ↓
|  rq
↑     ↓
|  memberService
↑     ↓
|  securityConfig
└─────┘
```

- 위에서 아래로 "↓ 방향이 필요로 한다"로 읽습니다.
  1. `customAuthenticationFilter`를 만들려면 `rq`가 필요
  2. `rq`를 만들려면 `memberService`가 필요
  3. `memberService`를 만들려면 `securityConfig`가 필요(`PasswordEncoder` 빈을 거기서 만들었기 때문)
  4. `securityConfig`를 만들려면 다시 `customAuthenticationFilter`가 필요 → 원점
- 생성자 주입은 "필요한 것이 먼저 만들어져 있어야" 하므로, 원을 이루면 아무도 먼저 만들어질 수 없습니다.
- 오류 메시지 끝의 `spring.main.allow-circular-references=true`는 마지막 수단입니다. 고리 중 가장 어색한 연결(여기서는 `memberService → securityConfig`)을 끊는 것이 정석이고, 커밋 013에서 `PasswordEncoder`를 `AppConfig`로 옮겨 그렇게 했습니다.

### 왜 바꾸나 (110강)

- `CustomAuthenticationFilter`는 **모든 API 요청**을 한 번씩 지나가게 됩니다. 그런데 글 목록·글 상세처럼 로그인하지 않아도 되는 API가 있습니다.
- 그래서 이 필터의 역할은 "신분증이 있으면 확인해 두는 것"까지입니다. 신분증(인증 정보)이 **아예 없는** 요청은 막지 않고 그대로 통과시킵니다.
- "이 API는 로그인이 필요하다"는 판단은 필터가 아니라 뒤에서 합니다. 지금은 컨트롤러의 `rq.getActor()`가(`401-1 로그인 후 이용해주세요.`), 나중에는 시큐리티 설정이 합니다.
- 비유하면, 이 필터는 "모든 사람의 신분증을 확인만 하고, 입장 여부는 다른 경비원이 정하는" 자리입니다.
- 다음 커밋에서 이 아래에 "인증 정보가 있을 때 실제로 누구인지 확인하는" 코드가 들어갑니다. 그 전에 "없으면 나가기"를 먼저 세워 두는 것입니다(95강의 입구컷).

### 코드 상세 설명

> 줄 번호는 014 커밋 시점의 파일 기준입니다.

**`CustomAuthenticationFilter.java`**

전 (013):

```java
55          logger.debug("apiKey : " + apiKey);
56          logger.debug("accessToken : " + accessToken);
57
58          filterChain.doFilter(request, response);
59      }
60  }
```

후 (014):

```java
55          logger.debug("apiKey : " + apiKey);
56          logger.debug("accessToken : " + accessToken);
57
58          boolean isApiKeyExists = !apiKey.isBlank();
59          boolean isAccessTokenExists = !accessToken.isBlank();
60
61          if (!isApiKeyExists && !isAccessTokenExists) {
62              filterChain.doFilter(request, response);
63              return;
64          }
65
66          filterChain.doFilter(request, response);
67      }
68  }
```

- **[58]** `apiKey`가 있는지입니다. 헤더도 쿠키도 없으면 위에서 빈 문자열(`""`)이 들어오므로 `isBlank()`로 판단합니다.
- **[59]** `accessToken`이 있는지입니다. 이름을 붙여 두면 아래 조건이 문장처럼 읽히고, 다음 커밋에서도 다시 씁니다.
- **[60]** 빈 줄입니다.
- **[61]** 둘 다 없으면 = 로그인하지 않은 요청이면.
- **[62]** 아무 검사 없이 다음 필터로 넘깁니다.
- **[63]** 여기서 끝냅니다. 다음 커밋에서 이 아래에 인증 코드가 들어가므로, 인증 정보 없는 요청이 그 코드로 내려가지 않게 하는 `return`입니다.
- **[64~65]** 블록 끝과 빈 줄입니다.
- **[66]** 전의 [58]입니다. 인증 정보가 있는 요청도 아직은 그냥 넘깁니다. 지금은 [62]와 [66]이 같은 일을 하지만, 다음 커밋에서 [65] 자리에 인증 처리가 들어가면 둘이 달라집니다.

**테스트 결과**: `./gradlew test` 전체 통과 (39개, 개수 그대로). 인증 정보가 있든 없든 아직은 모두 통과시키므로 동작은 바뀌지 않습니다.

**결과 화면**: API 응답이 바뀌지 않아 diff를 캡처했습니다.

![014 diff](docs/images/014-diff.png)

### 확인 질문과 답

- Q. 로그인하지 않은 사람이 글쓰기(`POST /api/v1/posts`)를 부르면 필터가 통과시키는데, 괜찮나요?
  - A. 괜찮습니다. 필터는 통과시키지만 컨트롤러의 `rq.getActor()`가 `401-1 로그인 후 이용해주세요.`로 막습니다. 필터가 직접 막으면 글 목록 같은 공개 API까지 막히게 됩니다.
- Q. `apiKey`는 없고 `accessToken`만 있는 요청은 어떻게 되나요?
  - A. [61]의 조건은 "둘 다 없을 때"만 참이므로 통과 처리에 걸리지 않고 아래로 내려갑니다. 쿠키에 `accessToken`만 남은 경우 등이 여기에 해당하고, 다음 커밋의 인증 코드가 처리합니다.

## 커밋 015: 필터에서 `apiKey`·`accessToken`으로 인증, 유효하지 않으면 컨트롤러 전에 입구컷 (111~112강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | `MemberService` 주입. 인증 정보가 하나라도 있으면 회원 확인·토큰 재발급. 본문을 `work()`로 옮기고 `ServiceException`을 직접 잡아 JSON 응답 |
| `src/main/java/com/back/global/rq/Rq.java` | `setHeader()`를 `private` → `public` |
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | `t11`에서 "컨트롤러가 처리했는지" 확인 2줄 제거 |

- 111강(필터에서 인증 수행)만 적용하면 `t11`이 실패합니다. 그 실패를 112강(필터에서 예외 직접 처리)이 고칩니다. 테스트가 깨진 채로 커밋하지 않으려고 둘을 하나로 합쳤습니다.
- 참고 코드와 다른 점 한 가지: 필터의 오류 응답 `Content-Type`을 `application/json` 대신 `application/json;charset=UTF-8`로 했습니다. 참고 코드 그대로면 테스트는 통과하지만 실제 서버에서는 한글이 깨집니다(아래 "한글 깨짐" 참고).

### 왜 바꾸나

- **111강**: 커밋 014까지 필터는 인증 정보를 꺼내기만 했습니다. 이제 `apiKey`·`accessToken` 중 **하나라도 있으면** 필터에서 실제로 누구인지 확인합니다. 방법은 `Rq.getActor()`와 똑같습니다(토큰이 유효하면 토큰 정보로 `Member` 생성, 아니면 `apiKey`로 DB 조회, 토큰이 무효였으면 재발급).
  - 지금은 `Rq.getActor()`와 **코드가 중복**됩니다. 인증은 요청당 필터에서 한 번만 하면 되므로, `Rq.getActor()` 쪽 로직은 이후 강의에서 없앨 예정입니다(이 저장소 범위인 112강까지는 둘 다 남습니다).
- **112강**: 필터에서 `apiKey`가 틀리면 `ServiceException(401-3)`이 납니다. 그런데 `GlobalExceptionHandler`(`@RestControllerAdvice`)는 **컨트롤러에서 난 예외만** 잡습니다. 필터는 그보다 앞이라 아무도 잡아 주지 않습니다. 그래서 필터가 직접 `try`/`catch`로 잡아 JSON 응답을 써야 합니다.
- 결과: 인증 정보가 틀린 요청은 **컨트롤러에 들어가기 전에** 401로 끝납니다(입구컷).

### 111강만 적용했을 때: `t11` 실패

```
FAIL ApiV1PostControllerTest.글 작성, with wrong authorization header:
com.back.global.exception.ServiceException: 401-3 : API 키가 유효하지 않습니다.
39 tests, 1 failures
```

- `t11`은 `Authorization: Bearer wrong-api-key`로 글쓰기를 요청하고 401-3 응답을 기대합니다.
- 전에는 컨트롤러의 `rq.getActor()`가 예외를 던졌고, `GlobalExceptionHandler`가 401 응답으로 바꿨습니다.
- 이제는 그보다 먼저 필터가 같은 예외를 던지는데, 잡는 곳이 없어서 응답이 아니라 **예외 그대로** 테스트 밖으로 터집니다.

### 코드 상세 설명

> 줄 번호는 015 커밋 시점의 파일 기준입니다.

**`CustomAuthenticationFilter.java`**: 위쪽(import, 필드, `doFilterInternal`)

전 (014):

```java
 3  import com.back.global.exception.ServiceException;
 4  import com.back.global.rq.Rq;
 5  import jakarta.servlet.FilterChain;
...
13  import java.io.IOException;
14  import java.util.List;
15
16  @Component
17  @RequiredArgsConstructor
18  public class CustomAuthenticationFilter extends OncePerRequestFilter {
19      private final Rq rq;
20
21      @Override
22      protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
23          logger.debug("Processing request for " + request.getRequestURI());
24
25          // API 요청이 아니라면 패스
26          if (!request.getRequestURI().startsWith("/api/")) {
```

후 (015):

```java
 3  import com.back.domain.member.member.entity.Member;
 4  import com.back.domain.member.member.service.MemberService;
 5  import com.back.global.exception.ServiceException;
 6  import com.back.global.rq.Rq;
 7  import com.back.global.rsData.RsData;
 8  import jakarta.servlet.FilterChain;
...
16  import java.io.IOException;
17  import java.util.List;
18  import java.util.Map;
19
20  @Component
21  @RequiredArgsConstructor
22  public class CustomAuthenticationFilter extends OncePerRequestFilter {
23      private final MemberService memberService;
24      private final Rq rq;
25
26      @Override
27      protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
28          logger.debug("Processing request for " + request.getRequestURI());
29
30          try {
31              work(request, response, filterChain);
32          } catch (ServiceException e) {
33              RsData<Void> rsData = e.getRsData();
34              response.setContentType("application/json;charset=UTF-8");
35              response.setStatus(rsData.statusCode());
36              response.getWriter().write("""
37                      {
38                          "resultCode": "%s",
39                          "msg": "%s"
40                      }
41                      """.formatted(rsData.resultCode(), rsData.msg()));
42          }
43      }
44
45      private void work(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
46          // API 요청이 아니라면 패스
47          if (!request.getRequestURI().startsWith("/api/")) {
```

- **[3~4]** 인증 결과로 만들 `Member`, 토큰 해석·회원 조회에 쓸 `MemberService`의 import입니다. **[7]** 오류 응답 내용을 담은 `RsData`, **[18]** 토큰 내용(payload)을 받을 `Map`의 import입니다.
- **[23]** `MemberService`를 주입받습니다. 커밋 013에서 순환 참조 고리를 끊어 두었기 때문에 필터 → `MemberService` 주입이 문제없이 됩니다.
- **[30~31]** 필터가 하던 일 전부를 `work()`로 옮기고, 여기서는 그것을 `try`로 감싸 부르기만 합니다. 실제 일과 예외 처리를 분리하려는 것입니다.
- **[32]** `work()` 안에서 난 `ServiceException`(401-2 헤더 형식 오류, 401-3 `apiKey` 오류)을 잡습니다. `filterChain.doFilter`도 `work()` 안에서 부르므로, 뒤쪽에서 난 `ServiceException`이 여기까지 올라오는 경우도 같은 형식으로 응답합니다.
- **[33]** 예외가 가진 결과 코드·메시지를 `RsData`로 꺼냅니다(`GlobalExceptionHandler`가 쓰는 것과 같은 메서드).
- **[34]** 응답이 JSON이고 UTF-8임을 알립니다. `getWriter()`를 부르기 **전에** 정해야 글자 인코딩에 반영됩니다.
- **[35]** HTTP 상태 코드입니다. `401-3`의 앞부분 `401`이 `statusCode()`입니다.
- **[36~41]** 응답 본문을 직접 씁니다. 컨트롤러 밖이라 객체를 JSON으로 바꿔 주는 스프링 MVC의 도움을 받을 수 없어서 문자열로 만듭니다. `"""`(텍스트 블록)에 `%s` 두 곳을 `formatted`로 채웁니다.
  - `filterChain.doFilter`를 부르지 않고 메서드가 끝나므로 요청은 여기서 끝납니다. 107강 실험 1과 같은 방식의 입구컷입니다.
- **[45]** 전의 `doFilterInternal` 본문을 그대로 옮긴 새 메서드입니다. 이 클래스 안에서만 쓰므로 `private`입니다. 아래 [46~85]는 전의 [25~64]와 내용이 같고 위치만 21줄 밀렸습니다.

**`CustomAuthenticationFilter.java`**: 아래쪽(인증 처리)

전 (014):

```java
61          if (!isApiKeyExists && !isAccessTokenExists) {
62              filterChain.doFilter(request, response);
63              return;
64          }
65
66          filterChain.doFilter(request, response);
67      }
68  }
```

후 (015):

```java
 82          if (!isApiKeyExists && !isAccessTokenExists) {
 83              filterChain.doFilter(request, response);
 84              return;
 85          }
 86
 87          Member member = null;
 88          boolean isAccessTokenValid = false;
 89
 90          if (isAccessTokenExists) {
 91              Map<String, Object> payload = memberService.payload(accessToken);
 92
 93              if (payload != null) {
 94                  int id = (int) payload.get("id");
 95                  String username = (String) payload.get("username");
 96                  String name = (String) payload.get("name");
 97                  member = new Member(id, username, name);
 98
 99                  isAccessTokenValid = true;
100              }
101          }
102
103          if (member == null) {
104              member = memberService
105                      .findByApiKey(apiKey)
106                      .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
107          }
108
109          if (isAccessTokenExists && !isAccessTokenValid) {
110              String actorAccessToken = memberService.genAccessToken(member);
111
112              rq.setCookie("accessToken", actorAccessToken);
113              rq.setHeader("Authorization", actorAccessToken);
114          }
115
116          filterChain.doFilter(request, response);
117      }
118  }
```

- **[82~85]** 그대로입니다(커밋 014). 인증 정보가 하나도 없으면 여기서 나갑니다. 그래서 아래는 "하나라도 있는" 요청만 옵니다.
- **[87~88]** 알아낼 회원과 "토큰이 유효했는지"를 담을 변수입니다.
- **[90~91]** 토큰이 있으면 먼저 토큰을 해석합니다. `payload()`는 서명이 틀리거나 만료됐으면 `null`을 돌려줍니다.
- **[93~99]** 토큰이 유효하면 그 안의 `id`, `username`, `name`으로 `Member`를 만듭니다. **DB를 조회하지 않습니다**(커밋 002·003의 방식). 유효했다고 표시해 둡니다.
- **[103~107]** 토큰이 없거나 무효라서 아직 회원을 모르면 `apiKey`로 DB에서 찾습니다. 없으면 `401-3`을 던지고, 이것을 위의 [32]가 잡아 응답합니다.
- **[109~114]** 토큰을 보냈는데 무효(만료 등)였고 `apiKey`로는 인증됐다면, 새 토큰을 만들어 쿠키와 `Authorization` 응답 헤더로 돌려줍니다(커밋 004의 재발급).
- **[116]** 인증을 통과한 요청을 다음 필터로 넘깁니다.
- 여기서 알아낸 `member`는 아직 어디에도 넘기지 않습니다. 컨트롤러는 여전히 `rq.getActor()`로 같은 일을 한 번 더 합니다. 이 결과를 시큐리티에 넘겨 주는 것이 113강 이후의 내용입니다.

**`Rq.java`**

전 (014):

```java
86      private void setHeader(String name, String value) {
```

후 (015):

```java
86      public void setHeader(String name, String value) {
```

- **[86]** 필터([113])가 응답 헤더를 쓸 수 있게 `public`으로 엽니다. 몸체는 그대로입니다. (`setCookie`는 로그인에서 이미 쓰고 있어서 원래 `public`입니다.)

**`ApiV1PostControllerTest.java`**: `t11`

전 (014):

```java
265          resultActions
266                  .andExpect(handler().handlerType(ApiV1PostController.class))
267                  .andExpect(handler().methodName("write"))
268                  .andExpect(status().isUnauthorized())
269                  .andExpect(jsonPath("$.resultCode").value("401-3"))
270                  .andExpect(jsonPath("$.msg").value("API 키가 유효하지 않습니다."));
```

후 (015):

```java
265          resultActions
266                  .andExpect(status().isUnauthorized())
267                  .andExpect(jsonPath("$.resultCode").value("401-3"))
268                  .andExpect(jsonPath("$.msg").value("API 키가 유효하지 않습니다."));
```

- 전의 **[266~267]** 두 줄을 지웠습니다. "`ApiV1PostController.write`가 이 요청을 처리했다"는 확인인데, 이제 요청이 필터에서 끝나 컨트롤러까지 가지 않으므로 처리한 핸들러가 없습니다. 남겨 두면 `No handler`로 실패합니다.
- **[266~268]** 상태 코드 401, 결과 코드, 메시지 확인은 그대로입니다. 클라이언트가 받는 응답은 같아야 하기 때문입니다.

### 한글 깨짐: 참고 코드와 다르게 한 부분

참고 코드는 [34]가 `response.setContentType("application/json")`입니다. 이대로 실제 서버를 띄워 확인하니 이렇게 나왔습니다.

```
$ curl -H "Authorization: Bearer wrong-api-key" http://localhost:8090/api/v1/posts
{
    "resultCode": "401-3",
    "msg": "API ?? ???? ????."
}
```

- 서블릿 응답의 기본 글자 인코딩은 ISO-8859-1이라 한글을 표현하지 못해 `?`가 됩니다.
- 테스트(`MockMvc`)는 실제 서버(톰캣)를 거치지 않는 가짜 응답 객체를 쓰는데, 거기서는 한글이 깨지지 않아 통과합니다. 그래서 테스트만으로는 드러나지 않고, 실제 서버로 확인해야 보입니다.
- `application/json;charset=UTF-8`로 바꾸니 실제 서버에서도 `"msg": "API 키가 유효하지 않습니다."`로 나옵니다. 107강 실험 1의 코드도 이 형태였습니다.

**테스트 결과**

- 111강만 적용: 39개 중 1개 실패(`t11`).
- 112강까지 적용: `./gradlew test` 전체 통과 (39개).

**실제 서버에서 확인한 것**

| 요청 | 결과 |
|---|---|
| `GET /api/v1/posts` (인증 정보 없음) | 200. 필터가 그냥 통과시킴 |
| `GET /api/v1/posts` + `Bearer wrong-api-key` | **401-3**. 전에는 공개 API라 200이었음 |
| `GET /api/v1/posts` + `Authorization: Basic abc` | 401-2 `Authorization 헤더가 Bearer 형식이 아닙니다.` |
| `GET /api/v1/members/me` + `Bearer user1` | 200 |
| `GET /api/v1/members/me` + `Bearer user1 wrong-token` | 200, `Set-Cookie: accessToken=…` **2번**, `Authorization` 응답 헤더 |

- 둘째 줄이 이번 커밋의 동작 변화입니다. 로그인이 필요 없는 API라도 **틀린 신분증을 내밀면** 입구에서 막힙니다. 신분증을 아예 안 내면 통과합니다.
- 마지막 줄에서 쿠키가 두 번 내려오는 것은, 필터와 `Rq.getActor()`가 각각 한 번씩 재발급하기 때문입니다. 위에서 말한 중복이 눈에 보이는 지점이고, `Rq.getActor()`의 로직을 없애면 한 번이 됩니다.

**결과 화면**: Swagger `Authorize`에 `wrong-api-key`만 넣고 `POST /api/v1/posts` 실행

전 (014): 컨트롤러까지 간 뒤 `GlobalExceptionHandler`가 응답. `"data": null`이 있음

![015 전](docs/images/015-write-before.png)

후 (015): 필터가 직접 쓴 응답. `resultCode`, `msg`만 있음

![015 후](docs/images/015-write.png)

### 확인 질문과 답

- Q. 왜 `GlobalExceptionHandler`가 필터의 예외를 못 잡나요?
  - A. `@RestControllerAdvice`는 스프링 MVC(`DispatcherServlet`)가 컨트롤러를 실행하다 난 예외를 처리하는 장치입니다. 필터는 `DispatcherServlet`보다 앞에서 실행되므로 그 범위 밖입니다. 그래서 필터에서는 `try`/`catch`로 직접 응답을 만들어야 합니다.
- Q. 전과 후의 응답 본문이 조금 다른데(`"data": null` 유무) 괜찮나요?
  - A. `resultCode`와 `msg`는 같아서 테스트와 일반적인 클라이언트 처리에는 문제가 없습니다. 다만 완전히 같게 하려면 필터에서도 `RsData`를 JSON 변환기로 직렬화해 쓰면 됩니다. 강의 코드는 문자열로 직접 쓰는 간단한 방식을 택했습니다.
