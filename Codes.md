# UMUX 코드 설명
## 콘솔창 입출력
### 콘솔창 입출력
#### `log`
`log(io : bool, msg : string)`
콘솔창을 입출력하는 메서드입니다.
`io`가 `true`이면 콘솔창에서 방으로 입력을,
`false`이면 방에서 콘솔창으로 출력을 합니다.
#### `c`
`c(msg: str)`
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
### `onGameUnpause`
### `onPlayerJoin`
### `onPlayerLeave`
### `onStadiumChange`
### `onPositionReset`
### `onPlayerBall`
### `onTeamGoal`
### `onTeamVictory`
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
### `info`
### `help`
### `infoplayer`
### `notice`
### `cnot`
### `locked`
### `unlocked`
### `acess`
### `msgCommand`
### `alterMsg`
### `ruleCommand`
### `anounce`
### `getColor`
### `getStyle`
##
## ChatSystem 클래스
### `getFace`
### `onPlayerChat`
### `filterWords`
### `send`
### `alltoChat`
### `whisperChat`
### `teamChat`
### `sendChat`
### `allChat`
##
## Commands 클래스
### `plaster`
### `comHelp`
### `botHelp`
### `chatHelp`
### `mapHelp`
### `etcHelp`
### `recommendCom`
### `helpJoinP`
### `helpJoinA`
### `helpScore`
### `helpMaps`
### `infoRoom`
### `setJoinPlayer`
### `setJoinSpec`
### `setJoinRed`
### `setJoinBlue`
### `loadMap`
##
## PLayer 클래스
### `onPlayerTeamChange`
### `onPlayerActivity`
### `getIdofPlayer`
### `getNumbersFun`
### `getMarks`
### `getTeamofPlayer`
### `updatePlayers`
### `updateMarks`
### `checkMarks`
### `setAvatar`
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
## 기타
### `var commands`