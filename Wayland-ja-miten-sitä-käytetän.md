## Wayland

Wayland on ikkunointi protokolla. Eli se määrittelee säännöt sil miten sovellukset (clients) piirtää sisältönsä ruudulle ja miten ne puhuu näyttöpalvelimen (compositor) kans. 


#### Eli : 

Client = Raccoon. Piirtää ite ikkunan sisälöön

Compositor (komposiitti) = Näyttöpalvelin joka kerää kaikkien clienttien puskurit (buffer), yhdistää ne ja näyttää ruudul. Hallitsee myös ikkunoitten sijoittelua, kokoa ja syötteitä.


| Objekti  | selitys | mite käytän |
|-----------|-----------|-----------|
| wl_display | Yhteyden root node (juurisolmu) | `self.object[1] =;"wl_display` |
| `wl_registry` | Hakemisto kaikista tarjotuista globaaleista objekteista (compositor, shm, seat, jne) | `_parse_global()` purkaa nää |
| wl_compositor | luo pintoja (wl_surface) | `conn.compositor |
