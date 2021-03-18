#### 1. CLI 접속 방법
  - 1) eNB에 ssh 접속
  - 2) cli 명령 입력
```
Welcome to
   ___ __ __    __  ____  ___________
  /  _|  |  |  /  ]/    |/ ___|      |
 /  [_|  |  | /  /|  o  (   \_|      |
|    _|  |  |/  / |     |\__  |_|  |_|
|   [_|  :  /   \_|  _  |/  \ | |  |
|     |     \     |  |  |\    | |  |
|_____|\__,_|\____|__|__| \___| |__|
root@EL-4000:~#
root@EL-4000:~#
root@EL-4000:~#
root@EL-4000:~# cli

QCLI is binding with default core number 0

If you want to change the core number, restart QCLI and provide core number as argument

Welcome to LTE eNodeB Interface
Enter your command
OAM_LTE #>
OAM_LTE #>
```
  - 2) "OAM_LTE #>" 프롬프트 확인

#### 2. eNB에 접속 중인 UE(active) 수 조회

```
OAM_LTE #>Show Stats L3 S1AP All
-------------------------------------------------------------------
-------------------------------------------------------------------
Show.Stats.L3.S1AP.Active MME                 =  1
Show.Stats.L3.S1AP.MME Id                     =  0
Show.Stats.L3.S1AP.Number of Active UE        =  4
-------------------------------------------------------------------
-------------------------------------------------------------------
OAM_LTE #>
```