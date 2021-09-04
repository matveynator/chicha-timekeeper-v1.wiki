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

### ### TagStreamCustomFormat: XML
```
{"id":24108,"tag_id":"100008020200000100000189","discovery_time":"2021-05-30T17:07:46.758+03:00","antenna":3,"created_at":"2021-05-30T17:07:52.601261+03:00","raceid":0,"lap_number":0},
{"id":24107,"tag_id":"100008020200000100000605","discovery_time":"2021-05-30T16:23:18.019+03:00","antenna":1,"created_at":"2021-05-30T16:23:26.455289+03:00","raceid":0,"lap_number":0},
```