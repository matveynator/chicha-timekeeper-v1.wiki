## Alien ALR-F800 RFID Reader settings:

```
http://IP/auth/tagstream.html
Login: alien
Pass: password
TagStreamAddress: IP:4000 
TagStreamCustomFormat (Custom): %k, ${MSEC1}, %a
```

### проверить приходит ли что нибудь на 4000 порт "apt-get install nc socat"
### Linux:
```
socat - TCP-LISTEN:4000,fork,reuseaddr 
nc -lvp 4000
```
### MAC OS X:
```
nc -l 0.0.0.0 4000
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
<Alien-RFID-Tag>
  <TagID>1000 0802 0200 0001 0000 0796</TagID>
  <DiscoveryTime>2021/05/16 12:00:34.730</DiscoveryTime>
  <LastSeenTime>2021/05/16 12:00:34.730</LastSeenTime>
  <Antenna>2</Antenna>
  <ReadCount>1</ReadCount>
  <Protocol>2</Protocol>
</Alien-RFID-Tag>
<Alien-RFID-Tag>
  <TagID>1000 0802 0200 0001 0000 0796</TagID>
  <DiscoveryTime>2021/05/16 12:00:34.823</DiscoveryTime>
  <LastSeenTime>2021/05/16 12:00:34.823</LastSeenTime>
  <Antenna>3</Antenna>
  <ReadCount>1</ReadCount>
  <Protocol>2</Protocol>
</Alien-RFID-Tag>
```