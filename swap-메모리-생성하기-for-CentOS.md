### Swap 생성
```
block_size = 1024
total_size = [block_size] * swap_size(Byte) 
ex) 1GB 할당: 블럭 사이즈 1024 x swap 1024 Byte = 104,8576
```
```
$ dd if=/dev/zero of=/swap bs=[block_size] count=[total_size]
$ mkswap /swap [total_size]
$ chmod 0600 /swap
$ sync
$ swapon /swap  // 부팅시 활성화를 위해 etc/rc.d/rc.local 등록 해주세요.
$ free
```

### Swap 해제
`$ swapoff /swap`
