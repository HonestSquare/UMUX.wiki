# UMUX 코드 해설
본 내용은 2.0.0을 기준으로 작성하였습니다.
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
### `gameStats`
### `error`
### `ballPos`
### `stateRecording`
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
`onTeamVictory(scores : ScoresObject)`
### `onKickRateLimitSet`
`onTeamVictory(scores : ScoresObject)`
### `getBallPosX`
`onTeamVictory(scores : ScoresObject)`
### `getBallPosY`
`onTeamVictory(scores : ScoresObject)`
### `getBallPosition`
`onTeamVictory(scores : ScoresObject)`
### `startRecording`
`onTeamVictory(scores : ScoresObject)`
### `stopRecording`
`onTeamVictory(scores : ScoresObject)`
##
## Administration 클래스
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
### `addSuperBlacklist`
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
## TimeManager 클래스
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