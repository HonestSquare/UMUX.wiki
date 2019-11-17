# UMUX 코드 설명
## 콘솔창 입출력
### 콘솔창 입출력
#### `c`
`c(msg: string)`
콘솔창에서 방으로 메시지를 입력하는 메서드입니다.

##
## 봇방 초기화
### `HBInit`
#### `roomName : string`
#### `maxPlayers : int `
#### `playerName : string`
방장 이름입니다. 그대로 두는 것을 권장합니다.
기본값은 `' '`입니다.
#### `public : bool`
공개방 여부입니다. 
`true`는 공개방, `false`는 비공개방으로 열립니다.
기본값은 `true`입니다.
#### `geo: {"code": string, "lat" : float, "lon" : float}`
#### `noPlayer: bool`

### `room.setCustomStadium`
`room.setCustomStadium(id : map)`
봇방 기본 유즈맵입니다.
기본값은 `map[0]`입니다.
### `room.setScoreLimit`
`room.setScoreLimit(id : ScoresObject)`
### `room.setTimeLimit`
`room.setTimeLimit(id : ScoresObject)`

## GameManger 클래스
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
### `onPlayerBall`
### `onTeamGoal`
`onTeamGoal(team : TeamID)`
### `onTeamVictory`
`onTeamVictory(scores : ScoresObject)`
##
## Administration 클래스
### `onPlayerAdminChange`
### `onPlayerKicked`
### `adminHelp`
### `adminComHelp`
### `updateAdmins`
### `updatePassword`
### `setAdmin`
### `setScore`
### `setTeam`
### `setTime`
### `setTeamsLock`
### `setReset`
### `setPassword`
### `missPassword`
### `getAdmin`
### `getAdminstats`
### `getSubAdmin`
### `checkAdmins`
### `checkSubAdmins`
### `clearBans`
### `showPassword`
### `releasePassword`
### `filterPlayer`
### `doKick`
### `getMute`
### `releaseMute`
### `putPause`
### `unPause`
##
## Notice 클래스
### `devCheck`
`devCheck(player : PlayerObject)`
### `info`
### `help`
### `infoplayer`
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
### `getFace`
### `onPlayerChat`
`onPlayerChat(player : PlayerObject, msg : string)`
### `filterWords`
`filterWords(player : PlayerObject, msg : string)`
### `send`
`send(player : PlayerObject, msg : string, chatPublic : bool)`
### `alltoChat`
`alltoChat(player : PlayerObject, msg : string, type : bool)`
### `whisperChat`
`whisperChat(player : PlayerObject, msg : string)`
### `teamChat`
`teamChat(player : PlayerObject, msg : string)`
### `allChat`
`allChat(player : PlayerObject, msg : string)`
##
## Commands 클래스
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
### `etcHelp`
`etcHelp(player : PlayerObject, msg : string)`
### `recommendCom`
`recommendCom(kind : string, commands : string)`
### `helpJoinP`
`helpJoinP(player : PlayerObject)`
### `helpJoinA`
### `helpScore`
`helpScore(player : PlayerObject)`
### `helpMaps`
`helpMaps(player : PlayerObject, msg : string)`
### `infoRoom`
`infoRoom(player : PlayerObject, msg : string)`
### `setJoinPlayer`
`setJoinPlayer(includedTeam : TeamID, toTeam : TeamID, name : string, id : int)`
### `setJoinSpec`
`setJoinSpec(player : PlayerObject)`
### `setJoinRed`
`setJoinRed(player : PlayerObject)`
### `setJoinBlue`
`setJoinBlue(player : PlayerObject)`
### `loadMap`
`loadMap(player : PlayerObject, mapId : int)`
##
## Player 클래스
### `onPlayerTeamChange`
`onPlayerTeamChange(player : PlayerObject)`
### `onPlayerActivity`
### `getIdofPlayer`
`getIdofPlayer(player : PlayerObject)`
### `getNumbersFun`
### `getMarks`
`getMarks(pub : bool, player : PlayerObject, fmsg : string, lmsg : string)`
### `getTeamofPlayer`
`getTeamofPlayer(player : PlayerObject)`
### `updatePlayers`
`updatePlayers(player : PlayerObject)`
### `updateMarks`
### `checkMarks`
`checkMarks(player : PlayerObject)`
### `setAvatar`
`setAvatar(player : PlayerObject, msg : string)`
##
## TimeManager 클래스
### `getDate`
### `updateTimsg`
### `showDate`
### `getTimsg`
### `updateDate`
### `showTimsg`
### `getTime`
### `updateTime`
### `showTime`
##
## IoSystem 클래스
### `log`
`log(io : bool, msg : string)`
콘솔창을 입출력하는 메서드입니다.
`io`가 `true`이면 콘솔창에서 방으로 입력을,
`false`이면 방에서 콘솔창으로 출력을 합니다.
### `setLine`
`setLine(amount : string, line : int)`

## 기타
### `var commands`