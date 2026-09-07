Nää on vanhoja muistiinpanoja. Laitan nää vaan talteen tännä.

## BashCore


### BashCore/BashCore.py 

Viel mockattu prosessitsulukko joka antaa raccoonille dataa ilman tulevia integraatioita

```Python
"rows": ["PID", "NAME", "CPU"]

```
Ajatuksena olis vähän visualisoida prosessinhallintaa. Mut ekana testaillaan uita muute. 

### BashCore/RunBash.py

Sisältää bash ajurin

```python
result =
    subpricess.run([scriot_path)]
    capture_output=True,
    text=True
```
Yrityksenä oli saada syncnode modulaariseks ja tietämättömäks bashista.


### Commands/*.sh

Pikkasia yksinkertasii komentoja jotka palauttaa pari juttua.
Esim diskinfo (dF -h)

Tää on ihan vaan testiks jos auttas pitään kevyenä ja suoraviivasen. Ja sit waylandin kans helpompi ko ei oo raskasta taakkaa. 

## SyncNodes

Jokane SyncNode kutsuu yhen Bash komennon. Sit palauttaa `{ok: True, low: output}` ja rekisteröidään CommandRegistyyn `register("disk", run)`

Mikropalvelin malli.. jokanen järjestelmä data tulee omast node moduulista. Ajatuksena olis et wayland vois myöhemmi kutsuu niit ja voitas hyödyntää uis ja debug virhe jutuis.

## Core

Komentijen rekisteri ja virheet.

`CommandRegistry COMMANDS ={}`
Keskusrekisteri johka SyncNodes tallentaa ittens. Laanennettava ja error on yksinkertane joka tuottaa `[command:Error] message`. Tätä tarvitaan debugcoressa.

## UiLayOut

Koko touhun ydin.
PanelRect = perud geometria x,y,w,h joka on wayland yhteensopiva

LayoutCompute= laskee paneelit (topbar,bottombar,left/right split jne). Ei widget helvettiä.

`usablr.h=root.h - TOPBAR_H - BOTTMBAR_H`

MotionProfile = drag, scroll, resize,ineryia,easing

Toimii ilman framework pöhöä.

UiLayoutManager = Yhistää kaiken (rect alustus, layoutin laskenta, resize logiikka, stagr itemit, easing
Yritetään jos toimis waulandindis myös.

### Raccoon.py

Kokoaa skinit, panelit, layoutin, syncnode datan, debug eventit, stage itemit, highlightin, bottombarin,debug renderin 

Waylandin kans muutetaan 
Event driven compoditor loopik, frame scheduling, surfacetree rendering.

### WaylandCore