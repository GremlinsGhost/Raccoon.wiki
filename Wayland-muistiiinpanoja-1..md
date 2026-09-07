Syyskuu 2026

Tavoite olis
- Saada yhteys Waylandiin
- Selvittää miten viestit muodostetaan ja mitä ne on
- Koitettu saada jotain näkymään näytölle

Tähän mennes räpellettyä
- Yhdistetty Wayland socketiin
- kokeiltu viestin headerin toimintaa
- Lähetetty get_registry-pyyntö
- Luettu registry.global-tapahtumia ja vähän mietitty debug systeemiä elämän helpottamiseen
- Koitettu hahmottaa wl_compositorin ja wl_shm n merkitystä
- Kokeilin ensimmäisiä buffer ja surface viestejä

Mitä alan hahmottaa ja mitä uutta tarvitaa
- Waylandissa kaikki tapahtuu objekteilla. Se on vähän ko laatikko järjestelmä.. 
- Viestit sisältävät objektin IDn, opcoden ja pituuden
- Registry kertoo mitä rajapintoja komposiittori tarjoaa.. ja tähän raccooniin tehään pikku kirjasto keräin
- wl_compositor luo pintoja
- wl_shm liittyy pikselidatan jakamiseen
- Komentoja lähetetään socketin kautta ja tapahtumia luetaan takaisin

Nyky tila
- raccoon ei vielä näytä mitään. Mut lähellä voitas olla
- pitää opetella wayland termejä ja toimintaa enempi 
- 




## Wayland



(Tää projekti ei oo laittamas koko protokollaa omaan käyttöön vaan mä käytän vain niitä mitä tarvitaan. Eli piirto ja ehkä näppäimmistö/hiiri systeemiä koitetaan saada. Jos siis ymmärsin oikein ni saattas olla jonkinlainen mahollisuus. Nää on harjottelu muistiinpanoja joten termit ja koodiesimerkit suurella todennäköisyydellä on virheellisiä)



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
| `wl_surface` | Ikkunan piiro aludta. Siihe liitetää buffereit | WaylansSurface |
| `wl_shm`| Jaetun muistin hallinta. Mahollistaa bufferien jakamisen clienttien ja komposiittien välillä ilman kopiointia | WaylandBuffer + mmap |
| `wl_buffer` | varsinaine pikselidata. Liitetään pintaan | `create_wl_buffer`|
| `wl_seat` | syöte(hiiri ja näppis) | `conn.seat`(ei käytet viälä) |
| `xlg_surface/ xdq_toplevel` | ikkunan käyttäytymine (resize, close, maximize) | (puuttuu) |

(Jatka säätöö myöhemmin)

### Pähkinän kuores kulkee siis

1 Client avaa Unix socketin (/run/user/1000/wayland'0) ja lähettää binaariviestin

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


(Nää on vielä hyvin kesken eräset ja varmasti muuttuu viä paljon, mut nyt muistiin et ehkä hahmotan ko palailen projektin pariin)


### 1 Yhteys

WaylandCore/connection.py


```python
class WaylandConnection:
    def __init__(self, socket_path="/run/user/1000/wayland-0"):
        self.sock = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
        self.sock.connect(socket_path)
        self.objects = {1: "wl_display"}
        self.registry = None
        self.compositor = None
        self.shm = None
        self.seat = None
        self.running = True
```
### 2 Sync

WaylandCore/connection.py

testi.py


```python

conn.send(1, 0, struct.pack("I", 2))  # callback_id=2

```
`Send()` pakeroi viestin


WaylandCore/connection.py

```python

def send(self, obj_id, opcode, payload=b""):
    length = 8 + len(payload)
    msg = struct.pack("IHH", obj_id, opcode, length) + payload
    self.sock.send(msg)

```


### 3 Registy

testi.py

```python

conn.send(1, 1, struct.pack("I", 3))  # new_id=3
```

 
### 4 globaalit objectit


WaylandCore/connection.py

```python
def _parse_global(self, payload):
    name = struct.unpack("I", payload[:4])[0]
    
  
    interface_len = payload[4] 
    interface = payload[5:5+interface_len].decode('utf-8')
    
    version_offset = 5 + interface_len + 1
    while version_offset % 4 != 0:
        version_offset += 1
    version = struct.unpack("I", payload[version_offset:version_offset+4])[0]
    
    return name, interface, version
```

WaylandCore/registry_parser.py:
(Tän pitäs ol korjattu versio mut en oo ihan varma viä haha)

```python
def parse_global(payload):
    name = struct.unpack("I", payload[:4])[0]
    interface_len = struct.unpack("I", payload[4:8])[0]   # ← 4 tavua
    interface = payload[8:8+interface_len].decode('utf-8')
    offset = 8 + interface_len + 1
    while offset % 4 != 0:
        offset += 1
    version = struct.unpack("I", payload[offset:offset+4])[0]
    return name, interface, version
```


### 5 Binding (sidonta)


WaylandCore/connection.py metodissa `_parse_events`

```python

if interface == "wl_compositor":
    self.compositor = name
elif interface == "wl_shm":
    self.shm = name
elif interface == "wl_seat":
    self.seat = name

```

### 6 Pinnan luonti (surface)

WaylandCore/surface.py

```python
class WaylandSurface:
    def __init__(self, conn):
        self.conn = conn
        self.id = len(conn.objects) + 1
        conn.objects[self.id] = "wl_surface"
        
        # wl_compositor.create_surface
        msg = struct.pack("IHHI", conn.compositor, 0, 12, self.id)
        conn.sock.send(msg)

```
### 7 Buffer ja SHM (jaettu muisti)


WaylandCore/buffer.py


Luodaan jaettu muisti, mmapataan se ja lähetetään fd SCM_RIGHTS:lla.

```python
class WaylandBuffer:
    def __init__(self, conn, width, height):
        self.conn = conn
        self.width = width
        self.height = height
        self.stride = width * 4
        self.size = self.stride * height
        
        self.shm_name = "/raccoon-shm"
        self.fd = os.open(self.shm_name, os.O_CREAT | os.O_RDWR)
        os.ftruncate(self.fd, self.size)
        self.data = mmap.mmap(self.fd, self.size, mmap.MAP_SHARED,
                              mmap.PROT_READ | mmap.PROT_WRITE)
    
    def create_wl_buffer(self):
        shm_id = self.conn.shm
        pool_id = len(self.conn.objects) + 1
        buffer_id = pool_id + 1
        
        self.conn.objects[pool_id] = "wl_shm_pool"
        self.conn.objects[buffer_id] = "wl_buffer"
        
        # 1) wl_shm.create_pool (fd lähetetään SCM_RIGHTS:lla)
        msg = struct.pack("IHHII", shm_id, 0, 16, pool_id, self.size)
        self.conn.sock.sendmsg([msg], [(socket.SOL_SOCKET, socket.SCM_RIGHTS, struct.pack('i', self.fd))])
        
        # 2) wl_shm_pool.create_buffer
        msg = struct.pack("IHHIiii", pool_id, 0, 24, buffer_id, 0, self.width, self.height, self.stride)
        self.conn.sock.send(msg)
        
        return buffer_id

```

### 8 Attach (puskurin liittäminen

WaylandCore/surface.py

```python
def attach(self, buffer_id, x=0, y=0):
    self.conn.send(self.id, 0, struct.pack("III", buffer_id, x, y))
```

### 9 Commit 

WaylandCore/surface.py

```python
def commit(self):
    self.conn.send(self.id, 2)  # opcode 2 = commit

```

### 10 Event Loop 

```python
def event_loop_once(self):
    r, _, _ = select.select([self.sock], [], [], 0.01)
    if r:
        data = self.sock.recv(4096)
        if data:
            self._parse_events(data)
            return True
    return False

def _parse_events(self, data):
    offset = 0
    while offset < len(data):
        obj_id, opcode, length = struct.unpack("IHH", data[offset:offset+8])
        payload = data[offset+8:offset+length]
        # Käsittely (esim. registry-globalit, sync-done, buffer.release)
        offset += length
```