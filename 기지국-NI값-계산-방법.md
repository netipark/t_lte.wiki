### 확인 방법
```
tail -f /spico/running/logs/phy_meas.log
```
<br/>

### 수식

```
NI = 10*LOG10(niAccPowerAvg/niAccPowerAvgCntr) - 144.5 – hwGainAdjust
```
<br/>

hwGainAdjust는 HW마다 다른데, 대략 **13.25**로 대입

<br/>

### 기준

- 단말이 없을 때, NI가 -97dBm이하일때 정상

- -90dBm이상이면 높음

<br/>

### 엑셀 파일

https://github.com/netipark/t_lte/files/6145441/NI.zip
