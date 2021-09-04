## Alien ALR-F800 RFID Reader settings:

```
http://IP/auth/tagstream.html
Login: alien
Pass: password
TagStreamAddress: IP:4000 
TagStreamCustomFormat (Custom): %k, ${MSEC1}, %a
```

### проверить приходит ли что нибудь на 4000 порт:
```
nc -lvp 4000
```

### TagStreamCustomFormat (Custom): %k, ${MSEC1}, %a
```

100008020200000100000189, 1622570553397, 3
100008020200000100000269, 1622570553478, 3
100008020200000100000269, 1622570553602, 3
100008020200000100000189, 1622570553611, 3
100008020200000100000268, 1622570553616, 3
100008020200000100000267, 1622570553635, 3
```