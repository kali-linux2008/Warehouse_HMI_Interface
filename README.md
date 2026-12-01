# Warehouse HMI Interface

Een besturings- en bedieningssysteem voor een geautomatiseerd hoogbouwmagazijn, gebouwd op een
**Siemens S7-PLC (TIA Portal V20)**, gesimuleerd in **Factory I/O**, met een **HMI** voor de operator
en een **MES-bridge** waarmee klanten en planners orders plaatsen die via **OPC UA** in de PLC
terechtkomen.

Het project dient als leer- en ontwikkelomgeving: alles is te testen zonder echte installatie,
met PLCSIM, Factory I/O en een meegeleverde PLC-simulator.

```
telefoon / browser ──HTTPS──▶ MES-bridge (Python) ──OPC UA──▶ PLC (S7-1500 / PLCSIM) ──▶ Factory I/O
MES-systeem ───────HTTPS + API-sleutel──▶ ┘                        ▲
                                                       HMI (WinCC Unified, F1–F6)
```

## Het magazijn

- **4 stellingen × 54 vakken = 216 opslaglocaties**, verdeeld over twee gangen (blauw en groen),
  elk met een eigen stapelkraan (K1 en K2).
- Vaknummer = `stelling · 100 + index`, met index `(laag − 1) · 9 + kolom` (9 kolommen, 6 lagen).
- Producten: **1** Base blauw, **2** Lid blauw, **11** Base groen, **12** Lid groen.
- De PLC berekent per vak een kleurcode voor de HMI: 0 leeg, 1–4 product, 9 storing.

## Onderdelen

| Map | Inhoud |
|---|---|
| [`tia-v20/`](tia-v20/) | PLC-code in SCL (types, DB `Magazijn`, cyclus, kraansimulatie, Factory I/O-kraan-FB) en een stap-voor-stap handleiding voor de HMI-schermen in TIA Portal V20 |
| [`magazijn-hmi/`](magazijn-hmi/) | HTML-ontwerpen van de HMI (1280 × 800, schermen F1–F6) als referentie voor WinCC |
| [`mes-bridge/`](mes-bridge/) | Python-server (aiohttp + SQLite) met operator-/plannerapp, klantportal, MES-API, OPC UA-koppeling met de PLC en een PLC-simulator |
| [`tools/opcua-toolkit/`](tools/opcua-toolkit/) | Windows-toolkit (read-only) om certificaten te maken, een beveiligde OPC UA-verbinding te testen en de PLC-nodes te verkennen — start met `START.bat` |
| [`factoryio/`](factoryio/LEERPAD.md) | Leerpad in 13 niveaus: van I/O-lijst en transportband tot automatisch in- en uitslaan, HMI, bestel-app, storingen oefenen en RFID |
| [`docs/`](docs/) | [Doelarchitectuur v2](docs/ARCHITECTUUR_V2.md) en het [OPC UA-discoveryverslag](docs/opcua-discovery-2026-11-07.md) van de gesimuleerde PLC |

## Taakverdeling tussen de lagen

- **PLC** — realtime procesbesturing: sequenties, interlocks, sensoren, actuatoren, time-outs.
  Valideert iedere opdracht opnieuw.
- **HMI** — bediening en observatie: toont PLC-status en vraagt acties aan.
- **MES-bridge** — order- en materiaalstroom: orders, klanten, prioriteiten, gebruikers, logboek.
  Orders worden eerst in de database opgeslagen en daarna naar de PLC gestuurd (orderbuffer van
  20 orders met handshake voor nieuwe orders en annuleringen).

## Snel starten

### MES-bridge met de PLC-simulator (zonder PLC)

Vereist Python 3.10 of nieuwer.

```bash
cd mes-bridge
python -m venv venv
source venv/bin/activate              # Windows: venv\Scripts\activate
pip install -r requirements.txt

python plc_sim.py                     # simulator op opc.tcp://localhost:4840 (apart venster)
python server.py gebruiker --naam beheer --rol beheerder
python server.py start --plc opc.tcp://localhost:4840
```

Open daarna `http://127.0.0.1:8443` (Warehouse Control Center) of `http://127.0.0.1:8443/klant`
(Customer Portal). Zie [`mes-bridge/README.md`](mes-bridge/README.md) voor HTTPS, rollen, de API en
de beveiligingsmaatregelen.

### PLC en HMI in TIA Portal

Importeer de bronbestanden uit `tia-v20/plc/` in volgorde 01 → 05, roep `FC_Cyclus` aan in OB1 en
laad in PLCSIM. De volledige handleiding staat in [`tia-v20/README.md`](tia-v20/README.md).

### Verbinding met een (gesimuleerde) Siemens-PLC verkennen

Dubbelklik op `tools/opcua-toolkit/START.bat` (Windows). De toolkit leest alleen en schrijft nooit
naar de PLC; het vertrouwen van het clientcertificaat in TIA Portal blijft een handmatige stap.

## Testen

```bash
cd mes-bridge
python test_server.py
```

Test de hele keten — app → server → database → PLC-simulator — inclusief login, rollen,
CSRF, blokkeren na foute pogingen, orderhandshake en annuleren.

## Status en roadmap

Werkend: PLC-datamodel en kraansimulatie, HMI-ontwerp, MES-bridge met beveiliging en
klantportal, en een geslaagde beveiligde OPC UA-verbinding (`Basic256Sha256`,
`SignAndEncrypt`) met de gesimuleerde S7-1500.

Volgende stappen, uitgewerkt in [`docs/ARCHITECTUUR_V2.md`](docs/ARCHITECTUUR_V2.md):

- een versiebeheerd **OPC UA-contract** (tags, datatypes, schrijfrechten, handshake, time-outs);
- voorspelbaar gedrag bij uitval van netwerk of MES;
- het koppelen van de ontdekte PLC-nodes (`DB_Tracking` e.a.) aan de MES-bridge;
- uitbreiding van de teststrategie en acceptatiecriteria.

## Veiligheid

Dit is een simulatie- en leerproject. Standaard PLC-code is **geen veiligheidsfunctie**: een echte
installatie vereist een risicoanalyse, een safety-PLC of veiligheidsrelais, gecertificeerde
componenten en validatie volgens de geldende normen. Zet de MES-bridge nooit direct open naar
internet.
