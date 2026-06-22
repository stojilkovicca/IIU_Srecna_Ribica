# IIU_Srecna_Ribica

# 🐟 Srećna Ribica – IoT sistem za praćenje stanja akvarijuma

## Opis projekta

Srećna Ribica predstavlja IoT sistem za nadzor uslova u akvarijumu korišćenjem Arduino Uno i Raspberry Pi uređaja.

Sistem prikuplja podatke sa više senzora i na osnovu njihovih vrednosti određuje trenutno stanje okruženja. Podaci se prikazuju putem RGB diode i dostupni su preko Flask web servisa u JSON formatu.

---

## Funkcionalnosti

- Očitavanje temperature okruženja
- Detekcija plamena
- Merenje nivoa osvetljenja
- Vizuelni prikaz stanja pomoću RGB diode
- Slanje podataka Raspberry Pi uređaju
- Prikaz podataka putem Flask REST API servisa
- JSON prikaz trenutnog stanja sistema

---

## Korišćene komponente

| Komponenta | Količina |
|------------|-----------|
| Arduino Uno | 1 |
| Raspberry Pi 4 Model B | 1 |
| Flame senzor KY-026 | 1 |
| Temperaturni senzor | 1 |
| LDR fotootpornik | 1 |
| RGB LED | 1 |
| Otpornik 10kΩ | 1 |
| Otpornici 220Ω | 3 |
| Breadboard | 1 |
| USB kabl | 1 |
| Jumper kablovi | više |

---

## Arhitektura sistema

```
Flame senzor
       │
Temperaturni senzor
       │
LDR senzor
       │
       ▼
 Arduino Uno
       │
       │ USB serijska komunikacija
       ▼
 Raspberry Pi
       │
       ▼
 Flask Web Servis
       │
       ▼
 JSON prikaz u browseru
```

---

## Povezivanje senzora

### Temperaturni senzor

| Pin senzora | Arduino |
|------------|----------|
| AO | A0 |
| + | 5V |
| G | GND |

### Flame senzor

| Pin senzora | Arduino |
|------------|----------|
| AO | A1 |
| + | 5V |
| G | GND |

### LDR

| Komponenta | Arduino |
|------------|----------|
| LDR | A2 |
| LDR | 5V |
| Otpornik 10kΩ | GND |

### RGB LED

| Boja | Arduino pin |
|-------|------------|
| Zelena | D9 |
| Crvena | D10 |
| Plava | D11 |

RGB LED koristi zajedničku anodu (Common Anode).

---

## Stanja sistema

| Stanje | Boja RGB diode |
|---------|---------------|
| SREĆNA | Zelena |
| POSPANA | Plava |
| HLADNA | Ljubičasta |
| PRETOPLA | Crvena |
| OPASNOST | Trepćuća crvena |

---

## Logika sistema

### OPASNOST

Aktivira se kada flame senzor detektuje plamen.

```cpp
flame < 300
```

RGB dioda treperi crvenom bojom.

---

### HLADNA

Aktivira se kada je temperatura preniska.

```cpp
temp > 170
```

RGB dioda svetli ljubičasto.

---

### PRETOPLA

Aktivira se kada je temperatura previsoka.

```cpp
temp < 150
```

RGB dioda svetli crveno.

---

### POSPANA

Aktivira se kada je nivo osvetljenja nizak.

```cpp
light < 120
```

RGB dioda svetli plavo.

---

### SREĆNA

Aktivira se kada su svi uslovi normalni.

RGB dioda svetli zeleno.

---

## Raspberry Pi aplikacija

Raspberry Pi prima podatke sa Arduino uređaja preko USB serijske komunikacije.

Podaci se čitaju sa porta:

```text
/dev/ttyACM0
```

Nakon prijema podataka Flask aplikacija ih prikazuje putem web servisa.

---

## Pokretanje projekta

### Instalacija biblioteka

```bash
pip3 install pyserial --break-system-packages
pip3 install flask --break-system-packages
```

### Pokretanje Flask servisa

```bash
python3 app.py
```

---

## REST API

### Endpoint

```http
GET /
```

### Primer odgovora

```json
{
  "flame": 826,
  "light": 470,
  "state": "SRECNA",
  "temp": 166
}
```

### Opis parametara

| Parametar | Opis |
|------------|------------|
| temp | Vrednost temperaturnog senzora |
| flame | Vrednost flame senzora |
| light | Vrednost senzora osvetljenja |
| state | Trenutno stanje sistema |

---

## Struktura projekta

```
Srecna-ribica/
│
├── arduino/
│   └── srecna_ribica.ino
│
├── raspberry/
│   ├── app.py
│   └── arduino_reader.py
│
├── dokumentacija/
│   ├── dokumentacija.pdf
│   ├── fritzing_shema.png
│  
│   
│
└── README.md
```

---

## Autori

Nemanja Stanković – 2022/0172

Tamara Cvejić – 2022/0163

Aleksandar Stojilković - 2022/0102

Fakultet organizacionih nauka  
Predmet: Internet inteligentnih uređaja
