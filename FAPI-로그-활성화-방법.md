
##### 1. FAPI 대상 IP 지정 
 - eNodeB_Data_Model_TR_196_based.xml 파일에서 아래의 4개 IP 값을 FAPI 로그를 수집하고자 하는 PC의 IP로 지정한다.

```
   <FAPI_TRACER_IP_ADDRESS>91.1.0.123</FAPI_TRACER_IP_ADDRESS>
   <PACKET_RELAY_MODULE_HOST_NAME>91.1.0.123</PACKET_RELAY_MODULE_HOST_NAME>
   <SYSTEM_ANALYSER_IP_ADDRESS>91.1.0.123</SYSTEM_ANALYSER_IP_ADDRESS>
   <L1_IP_ADDRESS>91.1.0.123</L1_IP_ADDRESS>
```

##### 2. FAPI 로그 활성화
 - Proprietary_eNodeB_Data_Model.xml 파일에서 아래와 같이 설정: 0, 1, 1

```
   <!-- Allowed values 1- FILE_LOGGING 0- NETWORK_LOGGING -->
   <fapi_logging_mode>0</fapi_logging_mode>

   <!-- Allowed values 1- Enable 0- Disable -->
   <fapi_tracing>1</fapi_tracing>

   <!-- Allowed values 1- Enable 0- Disable -->
   <fapi_data_tracing>1</fapi_data_tracing>
```

##### 3. eNodeB에서 FAPI 로그 수집 PC로 Ping이 가는지 확인

##### 4. eNodeB 리부팅

##### 5. PC에서 FAPI 로그 분석 라이브러리가 설치된 wirewhark를 실행하여 FAPI 로그가 수신되는 지 확인

<br/>
