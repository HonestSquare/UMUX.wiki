# UMUX 코드 해설
본 문서는 API 레벨 5(2.0.0 Busan)를 기반으로 작성하였습니다.
## 콘솔창 입출력
### 콘솔창 입출력
#### `c`
`c(msg: string)`
* 콘솔창에서 방으로 메시지를 입력하는 메서드입니다.

##
## 초기화
#### `ROOMNAME : string`
#### `MAXPLAYERS : int `
#### `PLAYERNAME : string`
* 방장 이름입니다. 그대로 두는 것을 권장합니다.
* 기본값은 `' '`입니다.

#### `PUBLIC : bool`
* 공개방 여부입니다. 
* `true`는 공개방, `false`는 비공개방으로 열립니다.
* 기본값은 `true`입니다.

#### `NOPLAYER : bool`
방장 표식 여부입니다. 
* `true`는 공개, `false`는 비공개로 열립니다.
* 'false'일 경우 `ChatSystem` 클래스의 일부 메서드 사용에 제약을 받게 됩니다.
* 기본값은 `true`입니다.

#### `ROOM.setCustomStadium`
`ROOM.setCustomStadium(id : maps)`
* 봇방 기본 유즈맵입니다.
* 기본값은 `maps[0]`입니다.
#### `ROOM.setScoreLimit`
`ROOM.setScoreLimit(id : ScoresObject)`
#### `ROOM.setTimeLimit`
`ROOM.setTimeLimit(id : ScoresObject)`

## GameManger 클래스
최소 지원 레벨: 5(2.0.0) | 권장 지원 레벨: 7(2.1.0)

게임 속 이벤트 제어를 담당하는 클래스입니다.
### `gameStats : int`
### `error : bool`
### `ballPos : vector2`
* 최소 지원 레벨: 5(2.0.0) | 권장 지원 레벨: 6(2.0.1)
* 공의 좌표를 저장하는 변수입니다.
### `stateRecording : bool`
### `onGameStart`
* 게임이 시작될 때 실행하는 메서드입니다
.
### `onGameTick`
* 게임 진행중에 실행하는 메서드입니다.

### `onGameStop`
* 게임이 종료될 때 실행하는 메서드입니다.

### `onGamePause`
`onGamePause(byPlayer : PlayerObject)`
* 게임이 중단될 때 실행하는 메서드입니다.

### `onGameUnpause`
`onGameUnpause(byPlayer : PlayerObject)`
* 게임 중단 후 다시 진행될 때 실행하는 메서드입니다.

### `onPlayerJoin`
`onPlayerJoin(player : PlayerObject)`
* 플레이어가 입장할 때 실행하는 메서드입니다.

### `onPlayerLeave`
`onPlayerLeave(player : PlayerObject)`
* 플레이어가 퇴장할 때 실행하는 메서드입니다.

### `onStadiumChange`
`onStadiumChange(mapName : string)`
* 맵이 교체될 때 실행하는 메서드입니다.

### `onPositionReset`
### `onPlayerBallKick`
### `onTeamGoal`
`onTeamGoal(team : TeamID)`
* 득/실점 골 판정이 날 때 실행하는 메서드입니다.

### `onTeamVictory`
`onTeamVictory(scores : ScoresObject)`
* 게임 승리가 판정났을 때 실행하는 메서드입니다.

### `onRoomLink`
`onRoomLink(address : string)`
* 최소 지원 레벨: 5(2.0.0) | 권장 지원 레벨: 7(2.1.0)
* 서버 가동 직후 링크가 생성될 시점에 호출되는 메서드입니다.

### `onKickRateLimitSet`
`onKickRateLimitSet(min : int, rate : int, brust : int, player : PlayerObject)`
### `getBallPosX`
* 최소 지원 레벨: 5(2.0.0) | 권장 지원 레벨: 6(2.0.1)
### `getBallPosY`
* 최소 지원 레벨: 5(2.0.0) | 권장 지원 레벨: 6(2.0.1)
### `getBallPosition`
* 최소 지원 레벨: 5(2.0.0) | 권장 지원 레벨: 6(2.0.1)
### `startRecording`
### `stopRecording`
##
## Administration 클래스
최소 지원 레벨: 5(2.0.0) | 권장 지원 레벨: 7(2.1.0)

방 운영과 직결되는 관리 클래스입니다.
### `kicked : bool`
### `dynamicAdmin : bool`
* 플레이어의 권한 동적 할당의 여부를 가지는 변수입니다.

### `teamsLock : bool`
* 플레이어 팀 이동 명령어의 사용 권한을 가지는 변수입니다.

### `hostLock : bool`
* 방장의 팀 이동 권한을 가지는 변수입니다. 
* `NOPLAYER`의 값이 `false`일 때만 유효합니다.

### `muteList : []int`
* 채팅 금지자 명단입니다.
* 플레이어의 공용 ID를 데이터로 저장합니다.

### `password : string`
### `onPlayerAdminChange`
### `onPlayerKicked`
### `adminHelp`

### `addBlacklist`
`addBlacklist(name : string)`
* 블랙리스트를 등록하는 메서드입니다.
* `name`의 인자값은 플레이어의 닉네임입니다.

### `addSuperBlacklist`
`addSuperBlacklist(PublicId : int)`
* 슈퍼 블랙리스트를 등록하는 메서드입니다.
* `PublicId`의 인자값은 플레이어의 공용 ID입니다.

### `getAdminstats`
### `getMute`
### `setAdmin`
### `setSubAdmin`
### `setDynamicAdmin`
### `setScore`
### `setTime`
### `setTeamsLock`
### `setAutoReset`
### `setPassword`
### `setMapLock`
### `setMute`
### `setKick`
### `setClearBans`
### `showPassword`
### `missPassword`
### `filerPlayer`
### `checkBlacklists`
### `checkSuperBlacklists`
### `updateAdmins`
### `updatePassword`
### `releaseMute`
### `releasePassword`
### `deleteAdmin`
### `deleteSubAdmin`
### `putPause`
### `unPause`
##
## Notice 클래스
최소 지원 레벨: 5(2.0.0) | 권장 지원 레벨: 7(2.1.0)

알림 및 메시지를 관리하는 클래스입니다.
### `devCheck`
`devCheck(player : PlayerObject)`
### `info`
### `help`
### `infoPlayer`
### `notice`
### `cnot`
### `locked`
### `unlocked`
### `acess`
`acess(player : PlayerObject)`
### `msgCommand`
`msgCommand(msg : string)`
### `alterMsg`
### `ruleCommand`
`ruleCommand(msg : string)`
### `anounce`
`anounce(msg : string, target : playerid, color : color, style : int, sound : int)`
### `getColor`
`getColor(color : color)`
### `getStyle`
`getStyle(style : int)`
##
## ChatSystem 클래스
최소 지원 레벨: 5(2.0.0) | 권장 지원 레벨: 7(2.1.0)

채팅 시스템에 관련된 클래스입니다.
### `face`
### `ffWords`
### `fWords`
### `getChatMode`
### `getFace`
### `getSpace`
### `onPlayerChat`
`onPlayerChat(player : PlayerObject, msg : string)`
### `filterWords`
`filterWords(player : PlayerObject, msg : string)`
### `sendAllChat`
`sendAllChat(player : PlayerObject, msg : string)`
* 전체 채팅을 출력하는 메서드입니다.
### `sendHideChat`
`sendHideChat(player : PlayerObject, msg : string, type : bool)`
### `sendWhisperChat`
`sendWhisperChat(player : PlayerObject, msg : string, type : bool)`
* 귓속말 채팅을 출력하는 메서드입니다.
### `sendTeamChat`
`sendTeamChat(player : PlayerObject, msg : string, type : bool)`
* 팀 채팅을 출력하는 메서드입니다.
### `sendMsg`
`sendMsg(msg : string, target : int)`
* 일반 메시지를 출력하는 메서드입니다.
* `target`은 플레이어의 공용 ID입니다.
* `NOPLAYER`의 값이 `true`이면 일반 메시지가 아닌 `Notice` 클래스의 `announce` 메서드로 출력됩니다.
### `setAllChat`
`setAllChat(player : PlayerObject, msg : string)`
### `setWhisperChat`
`setWhisperChat(player : PlayerObject, msg : string)`
### `setTeamChat`
`setTeamChat(player : PlayerObject, msg : string)`
### `setChatMode`
- API 레벨 6(2.0.1) 이전: `setTeamChat(player : PlayerObject, msg : string)`
- API 레벨 7(2.1.0) 이후: `setTeamChat(player : int, msg : string)`

* 채팅 모드를 설정하는 메서드입니다.
##
## Commands 클래스
최소 지원 레벨: 5(2.0.0) | 권장 지원 레벨: 7(2.1.0)

명령어 동작을 담당하는 클래스입니다.
### `recommendCom`
`recommendCom(kind : string, commands : string)`
### `plaster`
`plaster(player : PlayerObject)`
### `comHelp`
`comHelp(player : PlayerObject, msg : string)`
### `botHelp`
`botHelp(player : PlayerObject, msg : string)`
### `chatHelp`
`chatHelp(player : PlayerObject, msg : string)`
### `mapHelp`
`mapHelp(player : PlayerObject, msg : string)`
### `helpJoinP`
`helpJoinP(player : PlayerObject)`
### `helpJoinA`
### `scoreHelp`
`scoreHelp(player : PlayerObject)`
### `etcHelp`
`etcHelp(player : PlayerObject, msg : string)`
### `qE_Chat`
### `qT_Chat`
### `qMark`
### `qChatmode`
### `infoRoom`
### `infoPlayers`
### `infoMaps`
`infoMaps(player : PlayerObject, msg : string)`
### `setChatMode`
### `setClearBans`
### `setJoinPlayer`
`setJoinPlayer(includedTeam : TeamID, toTeam : TeamID, name : string, id : int)`
### `setJoinSpec`
`setJoinSpec(player : PlayerObject)`
### `setJoinRed`
`setJoinRed(player : PlayerObject)`
### `setJoinBlue`
`setJoinBlue(player : PlayerObject)`
### `setMute`
### `setSleep`
### `setRecording`
### `loadMap`
`loadMap(player : PlayerObject, mapId : int)`
##
## Player 클래스
최소 지원 레벨: 5(2.0.0) | 권장 지원 레벨: 7(2.1.0)

게임 플레이어와 관련된 클래스입니다.
### `mark`
### `superBlacklist`
### `blacklist`
### `cntPlayers`
### `members`
### `network`
### `afkList`
### `onPlayerTeamChange`
### `onPlayerActivity`
### `initMember`
### `getLocalId`
### `getPublicId`
### `getPosX`
### `getPosY`
### `getPosition`
### `getAddress`
### `getNetwork`
### `setAvatar`
### `setSleep`
### `setTeam`
### `setX`
### `setY`
### `setAddress`
### `setSleepPlayer`
### `updateMarks`
### `updatePlayers`
### `checkMarks`
### `clearMember`
### `deleteSleppPlayer`
### `resetAvatar`
##
## Scores 클래스
최소 지원 레벨: 7(2.1.0) | 권장 지원 레벨: 7(2.1.0)

랭킹 및 전적 시스템의 작동 기반 클래스입니다.

##
## TimeManager 클래스
최소 지원 레벨: 5(2.0.0) | 권장 지원 레벨: 7(2.1.0)

날짜 및 시간과 관련된 클래스입니다.
### `getDate`
### `updateTimsg`
### `showDate`
### `updateNums`
### `optimizationTime`
### `getTimsg`
### `getMonth`
### `updateDate`
### `updateMonth`
### `showTimsg`
### `showMonth`
### `getTime`
### `updateTime`
### `showTime`
### `showNomarlTime`
##
## IoSystem 클래스
최소 지원 레벨: 5(2.0.0) | 권장 지원 레벨: 7(2.1.0)

내부 시스템 또는 서버 초기화를 담당하는 클래스입니다.
### `initialized`
### `VersionRoom`
### `VersionUMUX`
### `SecurityPatchLevel`
### `log`
`log(io : bool, msg : string)`
콘솔창을 입출력하는 메서드입니다.
`io`가 `true`이면 콘솔창에서 방으로 입력을,
`false`이면 방에서 콘솔창으로 출력을 합니다.
### `getInit`
### `getVersionRoom`
### `getVersionUMUX`
### `getSecurityPatchLevel`
### `setInit`
### `setLine`
`setLine(amount : string, line : int)`
### `showInfo`

## 기타
### `var commands`
### `const maps`
`maps = []stadiumObject`
### `const mapsName`
`mapsName = []string`