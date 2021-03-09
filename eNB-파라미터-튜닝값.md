### 파일별 설정값

#### [eNodeB_Data_Model_TR_196_based.xml] 
 
** Inactivity Timer 설정 ** 
``` 
<X_VENDOR_UE_INACTIVITY_TIMER>60
```
** RRC Timer 설정 ** 
```
<RRCTimers> 
          <T300>2000 
          <T301>2000 
          <T302>2000 
          <T304EUTRA>2000> 
          <T304IRAT>200 
          <T310>1000 
          <T311>1000 
          <T320>5 
          <N310>1 
          <N311>1 
          <X_VENDOR_WAIT_TIME>5 
```
 
#### [Proprietary_eNodeB_Data_Model.xml] 
 
** UE Timer 설정 ** 
```
<LLIM_CELL_SUSPEND_UE_ENTITY_TIMER_TIMERID_27_VALUE>1000 
<LLIM_REESTABLISH_UE_ENTITY_TIMER_TIMERID_28_VALUE>5000 
<UECC_RLF_WAIT_FOR_REEST_TIMER_TIMERID_19_VALUE> 1000 
```
 
** ERAB Timer 설정 ** 
``` 
<UECC_ERAB_SETUP_TIMER_TIMERID_15_VALUE>4500 
<UECC_ERAB_MODIFY_TIMER_TIMERID_16_VALUE>4500 
<UECC_ERAB_RELEASE_IND_TIMER_TIMERID_17_VALUE>4500 
<UECC_ERAB_RELEASE_CMD_TIMER_TIMERID_18_VALUE>4500
```