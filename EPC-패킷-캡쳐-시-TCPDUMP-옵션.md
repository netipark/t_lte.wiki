### tcpdump 옵션

```
tcpdump -G 1800 -i any -s 0 -w trace_%Y%m%d_%H%M%S.pcap
```

/spico/running 에 들어가서, cfg 폴더를 압축해주세요.
tar -cvf cfg.tar cfg

/spico/ 에 들어가서, config 폴더를 압축해주세요.
tar -cvf config.tar config