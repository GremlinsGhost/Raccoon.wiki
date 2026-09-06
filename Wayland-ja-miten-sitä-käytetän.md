## Wayland


(Tää projekti ei oo laittamas koko protokollaa omaan käyttöön vaan mä käytän vain niitä mitä tsrvitaan. Eli piirto ja ehkä näppäimmistö/hiiri systeemiä koitetaan saada. Jos siis ymmärsin oikein ni saattas olla jonkinlainen mahollisuus.)



Wayland on ikkunointi protokolla. Eli se määrittelee säännöt sil miten sovellukset (clients) piirtää sisältönsä ruudulle ja miten ne puhuu näyttöpalvelimen (compositor) kans. Siit löytyy lisää infoo [omilta sivuiltaan](https://wayland.freedesktop.org/).
Noita objekteja löytyy heijän sivuiltaan myös [tästä linkistä](https://wayland.freedesktop.org/docs/html/).



#### Eli : 

Client: Raccoon. Piirtää ite ikkunan sisälöön

Compositor (komposiitti): Näyttöpalvelin joka kerää kaikkien clienttien puskurit (buffer), yhdistää ne ja näyttää ruudul. Hallitsee myös ikkunoitten sijoittelua, kokoa ja syötteitä.


| Objekti  | selitys | mite käytän |
|-----------|-----------|-----------|
| `wl_display` | Yhteyden root node (juurisolmu) | `self.object[1] =;"wl_display` |
| `wl_registry` | Hakemisto kaikista tarjotuista globaaleista objekteista (compositor, shm, seat, jne) | `_parse_global()` purkaa nää |
| `wl_compositor` | luo pintoja (wl_surface) | `conn.compositor` |

(Jatka säätöö myöhemmin)

### Pähkinän kuores kulkee siis

1 Client avaa Unix socketin (/run/user/1000/wayland'0) ja lähettää binaariviestin(vaiko binääri o.o)

2 Jokane viesti sisältää 
 * `object_id` mille objektil viesti menee

 * `opcode` mikä metodi kutsutaa

 * `length` viestin pituus

 * `payload` parametrit (esim uus id, koordinastit, fd)

3 Compositor (komposiitti) vastaa eventeillä (esim `wl_regidtry.global`, `wl_displsy.sync`, `wl_surface.enter`)

WaylandCore/connection.py hoitaa tän täl hetkel (sry jos oon siirtän hehe)

 * `send()` paketoi viestit
 * `_parse_events()` purkaa saapuvat eventit
 * `event_loop()` pyörittää viesti liikennet


Laajemmin se menee näin

<img width="600" height="800" alt="20260907_012748" src="https://github.com/user-attachments/assets/6e60a0d2-79cd-45e8-bc35-905e861a121b" /> 

Eli: 
Yhteys> sync > registry > globaalit objectit > bindaus > pinta > puskuri (buffer) + shm > attach > commit > event loop

### 1 Yhteys

```pythom
import socket
sock = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
sock.connect("/run/user/1000/wayland-0")  # UID vaihtelee
```
### 2 Sync

```pythom
import struct
# object_id=1, opcode=0, length=12 (header 8 + payload 4)
msg = struct.pack("IHHI", 1, 0, 12, 2)  
sock.send(msg)
```


### 3 Registy

```pythom
# object_id=1, opcode=1 (get_registry), new_id=3
msg = struct.pack("IHHI", 1, 1, 12, 3)
sock.send(msg)
```
 
### 4 globaalit objectit

```pythom
def parse_global(payload):
    name = struct.unpack("I", payload[:4])[0]
    
    # LUE 4 TAVUA (ei yhtä!)  
    interface_len = struct.unpack("I", payload[4:8])[0]
    interface = payload[8:8+interface_len].decode('utf-8')
    
    # Hypätään nullin yli ja padataan 4-tavuun
    offset = 8 + interface_len + 1
    while offset % 4 != 0:
        offset += 1
    version = struct.unpack("I", payload[offset:offset+4])[0]
    
    return name, interface, version
# Tulos: esim. (2, "wl_compositor", 4)
```
