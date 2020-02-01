# UMUX 코드 해설
본 문서는 API 레벨 5(2.0.0 Busan)를 기반으로 작성하였습니다.
## 콘솔창 입출력
### 콘솔창 입출력
#### `c`
`c(msg: string)`
콘솔창에서 방으로 메시지를 입력하는 메서드입니다.

##
## 초기화
#### `ROOMNAME : string`
#### `MAXPLAYERS : int `
#### `PLAYERNAME : string`
방장 이름입니다. 그대로 두는 것을 권장합니다.
기본값은 `' '`입니다.
#### `PUBLIC : bool`
공개방 여부입니다. 
`true`는 공개방, `false`는 비공개방으로 열립니다.
기본값은 `true`입니다.
#### `NOPLAYER : bool`
방장 표식 여부입니다. 
`true`는 공개, `false`는 비공개로 열립니다.
'false'일 경우 ChatSystem 클래스의 일부 메서드 사용에 제약을 받게 됩니다.
기본값은 `true`입니다.

#### `ROOM.setCustomStadium`
`ROOM.setCustomStadium(id : map)`
봇방 기본 유즈맵입니다.
기본값은 `map[0]`입니다.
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
### `onGameTick`
### `onGameStop`
### `onGamePause`
`onGamePause(byPlayer : PlayerObject)`
### `onGameUnpause`
`onGameUnpause(byPlayer : PlayerObject)`
### `onPlayerJoin`
`onPlayerJoin(player : PlayerObject)`
### `onPlayerLeave`
`onPlayerLeave(player : PlayerObject)`
### `onStadiumChange`
`onStadiumChange(mapName : string)`
### `onPositionReset`
### `onPlayerBallKick`
### `onTeamGoal`
`onTeamGoal(team : TeamID)`
### `onTeamVictory`
`onTeamVictory(scores : ScoresObject)`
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
### `kicked`
### `dynamicAdmin`
### `teamsLock`
### `hostLock`
### `muteList`
### `password`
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
### `sendHideChat`
`sendHideChat(player : PlayerObject, msg : string, type : bool)`
### `sendWhisperChat`
`sendWhisperChat(player : PlayerObject, msg : string, type : bool)`
### `sendTeamChat`
`sendTeamChat(player : PlayerObject, msg : string, type : bool)`
### `sendMsg`
### `setAllChat`
`setAllChat(player : PlayerObject, msg : string)`
### `setWhisperChat`
`setWhisperChat(player : PlayerObject, msg : string)`
### `setTeamChat`
`setTeamChat(player : PlayerObject, msg : string)`
### `setChatMode`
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