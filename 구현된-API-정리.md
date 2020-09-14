USERPOST 유저 정보를 불러오는 API 

	• userId, userPw, token으로 사용자 정보를 받아옴
	• _id, userId, username, studnum 줄 수 있음
	• 400, 401, 403, 500 에러 발생 가능
		○400에러 : 유효하지 않은 토큰, 학번, 이메일 주소 or ID(없거나 이미 있거나) 
 		○401에러 : 유효하지 않은 토큰
		○403에러 : 유효한 유저정보를 찾지 못함
 		○409에러 : DB에 이미 존재하는 데이터
                ○500에러 : 이메일을 보내는 데 실패함 

타입정의

	• clientInfo 클라이언트 DB schema
		○ id - int
		○ name - string
		○ token - string
		○ valid - bool

	• UserInfo DB schema
		○ ID - int
		○ Name - string
		○ studnum - int
		○ email - string
		○ userId - string
		○ userPw - string
		○ CreatedAt time.Time

	• type of user
		○ administrator usertype = -1
		○ student        Usertype = iota
		○ PROFESSOR
		○ INSTRUCTOR
		○ EXTERNAL

	• type of user
		○ UNKOWN EventType = -1
		○ ACCESSED EventType = 100
		○ CREATED EventType = 101
		○ UPDATED EventType = 102
		○ DELETED EventType = 103
		○ LOGIN EventType = 200
		○ LOGOUT EventType = 201
		○ INVALIDMASTERKEY EventType= 401
		○ INVALIDTOKEN EventType= 402
		○ USERNOTFOUND EventType = 403
		○ INCORRECTPASSWORD EventType = 404

	• log 이벤트 발생 시 기록 남기는 DB schema
		○ User   int
		○ Client     int
		○ Event     EventType
		○ Message string
		○ CreatedAt time.Time

	• RequestUserInfo /v1/get 으로 들어오는 요청 타입
		○ Token string 'json:"token" binding:"required" '
		○ UserID string 'json:"userId" binding:"required" '
		○ UserPW string 'json:"userPw" binding:"required" '
	• ResponseUserInfo /v1/get 으로 들어오는 요청에 대한 응답
		○ ID int 'json: "_id" '
		○ UserID string 'json:"userId" '
		○ Name string 'json:"name"'
                ○StudNum** int 'json:"studNum"'

 **v1\userPut.go**

	• ResponseUserCreate 유저생성완료 응답
		○ UserName string `json:"userName" binding:"required"`
		○ UserNumber int32  `json:"userNumber" binding:"required"`
		○ UserEmail  string `json:"userEmail" binding:"required"`
		○ UserID     string `json:"userId" binding:"required"`
		
	• RequestToken /v1/user/request/token PUT 요청
		○ UserID     string `json:"userId" binding:"required"`
		○ UserPW     string `json:"userPw" binding:"required"`
	• UserReqTokenPut /v1/user/request/token PUT 요청
		○ -> RequestUserToken
                ○ <- ResponseUserPut

**database\wrapper.go**

	• Message Logging 용 Message
	• RecordLog 기록용
	• GetClientList Client 리스트들을 전부 가져옴
	• GetClientInfo client 정보 가져옴
	• ChenckClientToken 유효한 토큰인지 확인
	• GetUser ID로 유저 정보를 불러온다
	• GetUserByUserUd userId로 유저 정보를 불러온다
	• GetUserByUserIDIgnoreAvailability GetUserByUserId와 같으나, 비활성 계정도 확인한다
	• GetUserByEmail userEmail로 유저 정보를 불러온다
	• GetUserByEmailNotAvailable userEmail로 유저 정보를 불러온다
	• GetUserByUserNumber userNumber로 유저 정보를 불러온다
	• CreateUser 유저 정보 갱신
	• UpdateUser 유저 정보 갱신
	• DeleteUserByUserEmail 특정 이메일의 유저 삭제
	• DeleteClientInfo client 삭제
	• UpdateClientInfo client 정보 갱신

**v1\userGet.go -> v1\get.go**

	• UderGet Healthcheck용 API (절대 프로그램적으로 사용하지 말 것)
	• DatabeasGet Healthcheck용 API (절대 프로그램적으로 사용하지 말 것)
        •  ClientGet Healthcheck용 API (절대 프로그램적으로 사용하지 말 것)

**client-types.go**

	 • RequestClientUpdate /v1/client PUT으로 들어오는 요청
		○ MasterKey string `json:"masterkey" binding:"required"`
		○ ClientID  string `json:"clientId" binding:"required"`
		○ ClientPW  string `json:"clientPw" binding:"required"`
		○ ChangedPw string 'json:"changedPw"'
		○ Link      string `json:"link" binding:"required"`
		○ Description string 'json:"link" binding:"requird" '
		○ Valid bool 'json:"valid"'
		○ RenewToken bool 'json:"renewToken"'
		
	• ResponseClientUpdate /v1/client PUT 요청에 대한 응답
		○ Token string `json:"token"`
		○ Valid bool 'json:"valid"'

	• ClientPut 클라이언트 생성 혹은 업데이트를 해주는 API
		○ masterkey, clientId, clientPw, link, valid 를 요청으로 받음
		○ token을 반환함
		○ ->RequestClientUpdate
		○ <-ResponseClientUpdate
                ○  400, 401, 500 에러 발생가능

**config.go**

	• Environment 환경변수에서 받아올 값들
		○ "dev" or pord
		○ 기타 등등
	• Env 환경변수 전역변수
	• LoadSettings 환경변수 로드하는 함수
	
**database\mysql.go**

	• mysql 플러그인
	• Connect DB랑 연결
	• GetDB DB인터페이스 소환
	• DBInit 데이터베이스 초기화
	• Close DB 접속 끊기
	• Ping 접속 가능여부 확인용

**hashinig.go**

	• RabumsHASH 라붐스에서 자체적으로 사용하는 해싱 함수
	• RabymsHASHEDPasswdToken 해싱된 패스워드랑 토큰 원본 조합으로 토큰에 알맞은 해시값 구해냄
	• RabymsTokenHASH 주어진 토큰에 맞는 해시값을 구해내는 함수 (샘플용; 실질적으로 사용 안함)

**secret.go**

	• GenerateSecret 현 세션에서 사용할 마스터키를 생성한다.
	• GenerateNewToken 임의의 토큰을 생성해서 반환한다.
	• Obeject2JWT JWT 가져오는 함수
	• JWT2Object JWT 검증하는 함수
        • CheckIsMasterkey 들어온 입력이 마스터키인지 확인한다.

/v1/user

	• Get
		○ Healthcheck 용
	• POST
		○ 유저 정보 가져오는 요청(테스트 필요)
	• PUT
		○ 유저 정보 입력하는 요청
		○ 유저 정보 생성 혹은 갱신하는 요청(작업중)
	• DELETE
		○ 유저 정보 삭제하는 요청(구현 필요)

/v1/client

	• GET
                ○현재 사용 가능한 클라이언트 리스트 및 사용량 정보(구현 필요)
	• POST
                ○ 클라이언트 세부 개인 정보 가져오는 요청(구현 필요)
	• PUT
                ○클라이언트 추가 혹은 갱신하는 요청(테스트 요)
	• DELETE
                ○클라이언트 삭제하는 요청(구현 필요)