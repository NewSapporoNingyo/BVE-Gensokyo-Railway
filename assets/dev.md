# Developer Guide
Currently being written (in progress)<br>
Note: Before attempting anything in this guide, please make sure you are sufficiently familiar with the various components related to BVE Trainsim.

## Planned Features for Current Version (Not Yet Implemented)
* Track cant (superelevation) scenery simulation
* Station staff character models at manned stations
* Architectural scenery (Myorenji Temple, Kourindou)

## Installing Development Route & Required Tools
### Installing Required Tools
1. Install BVE Trainsim. If you have already installed it, you can skip this step.
2. Right-click on the main screen of BVE Trainsim, select "Preferences", click "Advanced Settings", and check "Enable functions for development".
3. Install a text editor on your local computer. VS Code is recommended. [Download VS Code](https://code.visualstudio.com/)
4. After installing VS Code, search for "Bve5 Language Support" in the Extensions tab on the sidebar and install this extension. (If you are using another text editor, you may skip this step.)
5. Although BVE itself can be used to preview routes during map editing, reloading routes in BVE is slow and requires manual refreshing. To improve development efficiency, using QuickMapViewer to preview maps is strongly recommended. [Download QuickMapViewer](https://www.zbx1425.cn/nautilus/quickmap/index.html)
<br><br>Detailed instructions on using these tools will be explained below.

### Installing Development Route
1. Fork this repository, which creates an identical repository under your GitHub account.
2. Clone the repository to your local computer using Git or GitHub Desktop.
3. Perform development locally on your machine.
4. After completing your changes, commit and push them to your forked repository.

## Contributing to the GSR Project (Optional)
This is entirely voluntary; contributors are not required to submit their changes to the author.

1. Submit a Pull Request (PR) to merge your commits into the main repository.
2. Once merged, you become a contributor to the project, and your username will be displayed on the right side of the repository page.

## GSR Project File Structure & Function Explanation
The current file structure of the GSR project is as follows:
```
BVE-Gensokyo-Railway/
├─ .gitignore                         # Ignores external trains/plugin packages
├─ LICENSE                            # MIT License
├─ README.md                          # Project overview
├─ assets/                            # Documentation and presentation resources
│  ├─ README_zh_cn.md / README_jp.md / README_kr.md
│  ├─ player.md / player_zh_cn.md / player_jp.md
│  ├─ dev.md / dev_zh_cn.md / dev_jp.md
│  ├─ maps/                           # Current/planned system maps, loop line maps, posters
│  ├─ haisennryakuzu/                 # Route track layout schematic diagrams
│  ├─ markdown_pictures/              # Documentation icons, signals, gradients, speed limit signs
│  └─ old/
│     └─ maps/                        # Legacy maps
├─ resources/                         # Development & production materials
│  ├─ diagram.oud                     # OuDia legacy format timetable diagram
│  ├─ diagram.oud2                    # OuDiaSecond timetable diagram
│  ├─ teisha.txt                      # Stopping braking distance reference
│  ├─ tools/
│  │  ├─ bush.py                      # Script to generate vegetation Begin statements
│  │  └─ bushend.py                   # Script to generate vegetation End statements
│  ├─ maps/                           # Track layout drawio source files
│  ├─ pictures/                       # Project showcase and design graphics
│  └─ route design/                   # Route planning drawio & KMZ files
├─ GSR/                               # Main BVE route package
│  ├─ Timetables/                     # BVE Scenario entries
│  │  ├─ ++ 1-Gensokyo Loop Line Clockwise ++/
│  │  │  ├─ 101M-*.txt                # Rapid "Moriya" scenarios, multiple ATS/plugin variants
│  │  │  ├─ 121M-*.txt                # Local / One-man scenarios, full Loop Line loop
│  │  │  ├─ 127M-*.txt                # Local scenarios, Hakurei Shrine to Moriya Shrine
│  │  │  ├─ 15M-*.txt                 # L Limited Express "Ayunokaze" scenarios
│  │  │  └─ Rollsign/                 # Rollsign / scenario cover images
│  │  ├─ ++ 3-Kyuto Main Line for Gensokazana&Chireiden ++/
│  │  │  └─ 2021M-ATSsn_N&A&C.txt     # Kyuto Main Line experimental scenario
│  │  └─ ++ 99-Hakurei East Line for Shin-Koma ++/
│  │     ├─ D721.txt
│  │     └─ RE7_723.txt               # Hakurei East Line experimental scenarios
│  └─ Scenarios_GSR/                  # Route data body
│     ├─ 注意！Attention!.txt
│     ├─ Structures.txt               # Master index from structure key to 3D model paths
│     ├─ sound.txt                    # 2D sound index
│     ├─ sound3d.txt                  # 3D sound index
│     ├─ Signals.csv                  # Signal aspect definitions
│     ├─ map/
│     │  ├─ Config_Map*.txt           # Master train/plugin configurations, includes modules
│     │  ├─ Map101M.txt / Map121M.txt / Map127M.txt
│     │  ├─ Map15M.txt / Map2021M.txt / MapD721.txt
│     │  ├─ MapSettings/              # Mileage, curves, gradients, general settings
│     │  ├─ Main/
│     │  │  ├─ LoopLine/              # Loop Line main map scripts
│     │  │  │  └─ Tilt/               # Tilting train curve and speed limit scripts
│     │  │  └─ HakureiEastLine/       # Hakurei East Line experimental map scripts
│     │  ├─ StaList/                  # Station lists, timetables, stopping points
│     │  ├─ SignalMap/                # Signal include entries for ATS plugin variants
│     │  ├─ SoundMap/                 # Announcements and station audio triggers
│     │  ├─ MoveableObj/              # Passing trains, dynamic objects
│     │  └─ Other/                    # Characters, lights, and supplementary placement scripts
│     ├─ Signals/
│     │  ├─ ATS-P/                    # ATS-P signals, transponders, speed checks
│     │  └─ ATS-SN_Ps/                # ATS-SN / ATS-Ps signals, transponders, speed checks
│     ├─ sound/
│     │  ├─ station/                  # Station melodies and platform announcements
│     │  ├─ shanai/                   # In-train announcements, grouped by part/service
│     │  └─ GeneralStr_sounds/        # General structure sound effects
│     └─ Structures/
│        ├─ 1_GSR/                    # GSR custom structures: station signs, characters, signs
│        ├─ 2_Str_Trains/             # Static scenery train models
│        ├─ 3_GeneralStr/             # GeneralStr general asset package
│        ├─ 4_Other/                  # Various third-party asset packages
│        └─ 5_Temp/                   # Temporary assets
└─ trains/
   └─ jre127/                         # Built-in E127 series rolling stock data
      ├─ Vehicle_1M1T_0.txt           # Modern ATS/DetailManager vehicle entry
      ├─ Vehicle_1M1T_oldATS.txt      # Legacy ATS vehicle entry
      ├─ Parameters/                  # Train weight, brakes, doors, viewpoint parameters
      ├─ Notch/                       # Traction/braking performance curve CSVs
      ├─ MotorNoise/                  # Motor sound frequency/volume tables
      ├─ Panel/                       # Cab panel configuration and instrument textures
      ├─ Sound/                       # Running, brake, door, ATS sound effects
      └─ Ats/                         # ATS plugin DLLs, INIs, detailmodules.txt
```

## GSR Code & Engineering Guide
#### Curve Design
When the design speed of the route is lower than the speed limits in this table, please design curves according to the route's design speed. (You can calculate manually or use the calculation website: [曲線カント＆緩和曲線長計算](https://keisan.site/exec/user/1709523167))<br>
<br>Gauge 1067mm: (Maximum speed 120 km/h)<br>

| Radius (m) | Cant (m) | Transition (m) | Maximum Speed (km/h) |
| ---------- | -------- | -------------- | -------------------- |
| 200        | 0.065    | 40             | 45                   |
| 250        | 0.085    | 50             | 55                   |
| 300        | 0.100    | 60             | 65                   |
| 400        | 0.090    | 60             | 70                   |
| 500        | 0.080    | 60             | 75                   |
| 600        | 0.090    | 70             | 85                   |
| 800        | 0.085    | 80             | 95                   |
| 1000       | 0.085    | 80             | 105                  |
| 1200       | 0.085    | 90             | 110                  |
| 1600       | 0.075    | 90             | 120                  |
| 2000       | 0.060    | 70             | 120                  |

Gauge 1067mm: (High-performance tilting train, maximum speed 130 km/h)<br>

| Radius (m) | Cant (m)       | Transition (m) | Maximum Speed (km/h) |
| ---------- | -------------- | -------------- | -------------------- |
| 200        | 0.065 (+0)     | 40             | 45 (+0)              |
| 250        | 0.085 (+0)     | 50             | 55 (+0)              |
| 300        | 0.225 (+0.125) | 60             | 90 (+25)             |
| 400        | 0.190 (+0.1)   | 60             | 95 (+25)             |
| 500        | 0.185 (+0.1)   | 60             | 105 (+30)            |
| 600        | 0.200 (+0.110) | 70             | 120 (+35)            |
| 800        | 0.180 (+0.095) | 80             | 130 (+35)            |
| 1000       | 0.140 (+0.055) | 80             | 130 (+25)            |
| 1200       | 0.120 (+0.035) | 90             | 130 (+20)            |
| 1600       | 0.075          | 90             | 130                  |
| 2000       | 0.060          | 70             | 130                  |

Gauge 1435mm: (Maximum speed 240 km/h)<br>

| Radius (m) | Cant (m) | Transition (m) | Maximum Speed (km/h) |
| ---------- | -------- | -------------- | -------------------- |
| 400        | 0.060    | 60             | 50                   |
| 500        | 0.070    | 70             | 60                   |
| 600        | 0.085    | 80             | 70                   |
| 800        | 0.085    | 80             | 80                   |
| 1000       | 0.085    | 90             | 90                   |
| 1200       | 0.090    | 90             | 100                  |
| 1600       | 0.100    | 110            | 120                  |
| 2000       | 0.095    | 110            | 130                  |
| 3000       | 0.095    | 140            | 160                  |
| 4000       | 0.120    | 230            | 200                  |
| 6000       | 0.115    | 270            | 240                  |
| 8000       | 0.085    | 200            | 240                  |
| 10000      | 0.070    | 160            | 240                  |
| 15000      | 0.045    | 110            | 240                  |

## Existing Routes
### Route Overview
#### Loop Line（環状線）
```Technical Data
Track gauge: 1067 mm
Maximum speed: 120 km/h
Electrification: 1.5 kV DC overhead catenary
Signal systems:
  ATS-P  (South Loop: Hakurei Shrine – Moriya Shrine)
  ATS-Ps / ATS-SN (entire line)
```

This is the main route of Gensokyo Railway and its only circular line, connecting most major locations across Gensokyo.<br>
Departing from Hakurei Shrine, the route heads south through the Bamboo Forest of the Lost before curving north into the Human Village. This section is relatively flat with 3 bridges and no mountain tunnels; it runs elevated near Hakurei Shrine and enters an underground tunnel near Minami-Ningennosato.<br>
From Ningennosato Station, the route proceeds westward, emerging from the tunnel onto an elevated viaduct before Nishi-Ningennosato Station, and transitions to ground level after passing Nishi-Ningennosato. After passing Myorenji, it turns north through the Yokai Sea of Trees to reach Moriya Shrine Station at the foot of the mountain. This section has 2 bridges and 3 mountain tunnels.<br>
At Moriya Shrine Station, the route turns east along the north bank of Genbu Ravine, enters the Forest of Magic, extends along the south shore of the Mist Lake, passes the Scarlet Devil Mansion (Koumakan), and then turns south to return to Hakurei Shrine Station.<br>

### Station List
Loop Line:<br>
#### Hakurei Shrine → Human Village → Hakurei Shrine
| #         | Japanese Name | English Name        | Mileage | Staffed | Platform Length (Cars) | Max Speed (Local/Exp) | Tracks | Platform Type | Structure |
| --------- | ------------- | ------------------- | ------- | ------- | ---------------------- | --------------------- | ------ | ------------- | --------- |
| GO 01     | 博麗神社      | Hakurei Shrine      | 0       | Yes     | 9                      | 110(120)              | Double | 2 Island, 4 Tracks | Elevated  |
| GO 02     | 南博麗        | Minami-Hakurei      | 5.10    | No      | 7                      |                       | Double | 2 Side, 2 Tracks   | Ground    |
| GO 03     | 永遠亭        | Eientei             | 10.82   | No      | 6                      |                       | Double | 1 Island, 2 Tracks | Ground    |
| GO 04     | 竹林          | Chikurin            | 13.90   | No      | 5                      |                       | Double | 2 Side, 2 Tracks   | Ground    |
| GO 05     | 南人間の里    | Minami-Ningennosato | 21.04   | Yes     | 7                      |                       | Double | 2 Side, 2 Tracks   | Underground |
| GO 06     | 人間の里      | Ningennosato        | 22.40   | Yes     | 7                      |                       | Double | 4 Island, 8 Tracks | Underground |
| GO 07     | 西人間の里    | Nishi-Ningennosato  | 24.430  | Yes     | 6                      |                       | Double | 1 Island + 2 Side, 4 Tracks | Elevated |
| GO 08     | 命蓮寺        | Myorenji            | 28.99   | Yes     | 8                      |                       | Double | 2 Tier, 2 Side, 2 Tracks | Elevated + Ground |
| GO 09     | 北命蓮寺      | Kita-Myorenji       | 30.29   | No      | 5                      |                       | Double | 2 Side, 2 Tracks   | Ground    |
| GO 10     | 妖怪の樹海    | Youkainojyukai      | 34.97   | No      | 5                      |                       | Double | 2 Side, 2 Tracks   | Ground    |
| GO 11     | 草田          | Kusada              | 37.55   | No      | 4                      |                       | Double | 2 Side, 2 Tracks   | Ground    |
| GO 12     | 守矢神社      | Moriya Shrine       | 39.43   | Yes     | 8                      |                       | Single | 2 Island, 3 Tracks | Ground    |
| N 13      | 風神の湖      | Fuujinnoko          | 41.29   | No      | 3                      |                       | Single | 1 Side, 1 Track    | Ground    |
| 14        | 東守矢（信）  | East Moriya (Sig)   | 42.78   | -       |                        |                       | Single | 0 Platform, 2 Tracks | Ground  |
| N 15      | 玄武の沢      | Genbunosawa         | 48.21   | No      | 4                      |                       | Single | 1 Side, 1 Track    | Ground    |
| N 16      | 香霖堂前      | Korindomae          | 53.09   | Yes     | 10                     |                       | Single | 2 Side, 2 Tracks   | Ground    |
| N 17      | 魔法の森      | Mahonomori          | 55.17   | No      | 4                      |                       | Single | 1 Side, 1 Track    | Ground    |
| N 18      | 霧の湖        | Kirinoko            | 57.30   | No      | 3                      |                       | Single | 1 Side, 1 Track    | Ground    |
| N 19      | 紅魔館        | Komakan             | 58.56   | Yes     | 12                     |                       | Single | 2 Side, 3 Tracks   | Ground    |
| N 20      | 上霧の湖      | Kami-Kirinoko       | 60.71   | No      | 4                      |                       | Single | 1 Side, 1 Track    | Ground    |
| N 21      | 北博麗        | Kita-Hakurei        | 61.94   | No      | 4                      |                       | Single | 1 Side, 1 Track    | Elevated  |
| GO 01(22) | 博麗神社      | Hakurei Shrine      | 63.33   | Yes     | 9                      |                       | Double | 2 Island, 4 Tracks | Elevated  |

## Future Route Planning
### Complete Network Map
<p align="center">
    <img src="maps/Gensokyo_System_Map.png" alt="routemap";>
</p>
<br>

### Route Overview
#### Hakurei Moriya Line（博麗守矢ライン）
```Technical Data
Track gauge: 1067 mm
Maximum speed: 145 km/h
Electrification: 1.5 kV DC overhead catenary
Signal systems: ATS-P (entire line) or ATS-SN (entire line)
```
A high-speed line connecting Hakurei Shrine Station and Ningennosato Station. The entire line consists of elevated viaducts and underground tunnels.

#### Koto Line（湖東線）
```Technical Data
Track gauge: 1067 mm
Maximum speed: 95 km/h
Electrification: 20 kV AC 50 Hz (entire line) / 1.5 kV DC overhead catenary (siding to Koumakan Platform 1)
Signal systems: ATS-SN (entire line)
```
A single-track line extending from Koumakan Station along the eastern shore of the Mist Lake to Muenzuka.

#### Yokainoyama Line（妖怪山線）
Departing from Muenzuka Station, the line curves northwest at Shin-Muenzuka Signal Station. Constructed to high standards, the section between Shin-Muenzuka and Yakumotei features dual-gauge track (1067 mm + 1435 mm), enabling future operations of Shinkansen EMUs and international trains. After passing the highest point near Aya Station, it turns northeast to reach Yakumotei Station. Bridges and tunnels are prevalent throughout the entire line, including the 12 km Yokai Mountain Tunnel between Yamamae-Shimoda and Aya.

#### Yuumei-kekkai Line（幽明结界線）
Beginning at Yakumotei Station, the line is constructed to local line standards up to Kita-Usami Signal Station, beyond which it transitions to high-speed (Mini-Shinkansen) standards. Bridges and tunnels are numerous. Between Hamakawa-Yuubetsu and Kitahoro lies the 61 km Yuumei Tunnel; at the deepest part of the tunnel, a boundary gap (sukima) is established through which trains traverse the boundary between the Netherworld and the mortal world before continuing to Yuumei Station.

#### Meikai Line（冥界線）
A lower-standard branch line running from Yuumei to Saigyou Ayakashi Station, terminating inside Hakugyokurou.

#### Hakurei East Line（博麗東線）
A standard-gauge line connecting Shin-Koma Station to Hakurei Shrine East Station, capable of running Shinkansen EMUs and international rolling stock. Hakurei Shrine East Station is specifically designed for locomotive-hauled train operations. The line is styled after Chinese railways while remaining compatible with other trains.

#### Mist Lake Line / Nebelseebahn（霧の湖線）
Originating from the new underground Ningennosato Central Station, running along the shore of Mist Lake to Shin-Koma Station where it merges with the Yokai Mountain standard-gauge experimental line. Capable of operating Shinkansen and international trains, with an aesthetic inspired by European (predominantly German DB) railways.

#### SFS Nebelsee - Youkaiberg（霧の湖・妖怪山高速線）
```Technical Data
Track gauge: 1435 mm
Maximum speed: 165 km/h (Shin-Koma – Shin-Muenzuka Sig), 250 km/h (Shin-Muenzuka Sig – Yamamae-Shimoda), 200 km/h (Yamamae-Shimoda – Minami-Yakumo), 120 km/h (Minami-Yakumo – Yakumotei)
Electrification: Multi-system AC 25 kV 50 Hz / 20 kV 50 Hz / 15 kV 16.7 Hz overhead catenary (section-switchable)
Signal systems: ATC (entire line), PZB (entire line), LZB (Shin-Muenzuka Sig – Minami-Yakumo)
```
The central hub of the standard-gauge network is Shin-Koma Station, situated between two large mountains behind the Scarlet Devil Mansion (Koumakan), with tunnels situated closely at both ends of the platforms and a direct view of Koumakan from the platforms. Departing from Shin-Koma, it joins the narrow-gauge route near Shin-Muenzuka Station to enter the dual-gauge shared section on the Yokainoyama Line. The maximum permissible speed is 250 km/h, though actual maximum operating speeds vary by train model. Standard-gauge trains stop only at selected stations on the Yokainoyama Line. Past Yamamae-Shimoda Station, the line becomes single-track and enters the Yokai Mountain Tunnel before continuing through the mountains to Yakumotei Station. The route supports Shinkansen and international rolling stock.

#### Kyuto Main Line（旧都本線）
```Technical Data
Track gauge: 1067 mm
Maximum speed: 95 km/h (Moriya Shrine – cavern spiral tunnel portal), 130 km/h (spiral tunnel section), 85 km/h (cavern sidewall section), 65 km/h (Shindo Sig – Mizubashi), 100 km/h (Mizubashi – Chireiden)
Electrification: 1.5 kV DC overhead catenary
Signal systems: ATS-SN (entire line)
```
Diverging from the Loop Line at Moriya Shrine Station, the line heads north past Lake Fuujin and enters the Fantastic Blowhole (Gensokazana). It initially travels through natural caverns, then enters an excavated spiral tunnel between Kurodani and Shimoninsato spiraling deep underground. Exiting the tunnel, it reaches the upper vault of the massive underground cavern containing the Former Capital (Kyuto). Following a "suspended" alignment, it descends along the cavern sidewall in an N-shaped switchback ramp gradually nearing ground level. Near the floor of the cavern, it passes through an excavated tunnel to Shindo Signal Station, traverses a natural cavern section to Mizubashi Station, and crosses a bridge into the Former Capital. Within the Former Capital, it runs alongside streets and river ravines before terminating at Chireiden (Palace of Earth Spirits) Station.<br>
Between Gensokazana and Mizubashi, only limited express services operate.

### Route Design
#### Loop Line・Koto Line・Hakurei Moriya Line
<p align="center">
    <img src="haisennryakuzu/route_design_Loop-Koto-HMLine.png" alt="routemap";>
</p>
<br>

#### Kyuto Main Line
<p align="center">
    <img src="haisennryakuzu/route_design_KyutoMainLIne.png" alt="routemap";>
</p>
<br>

#### Yokainoyama Line・Mist Lake Line・Hakurei East Line・Yokai Mountain Standard Gauge Experimental Line
<p align="center">
    <img src="haisennryakuzu/route_design_NHB-Yakumotei.jpg" alt="routemap";>
</p>
<br>

#### Yuumei-kekkai Line・Meikai Line
<p align="center">
    <img src="haisennryakuzu/route_design_Yakumotei-Saigyoayakashi.png" alt="routemap";>
</p>
<br>

### Station Lists
Hakurei Moriya Line:<br>
#### Hakurei Shrine → Human Village
| #     | Japanese Name  | English Name        | Mileage | Staffed | Platform Length (Cars) | Max Speed | Tracks | Platform Type | Structure |
| ----- | -------------- | ------------------- | ------- | ------- | ---------------------- | --------- | ------ | ------------- | --------- |
| GO 01 | 博麗神社       | Hakurei Shrine      | 0       | Yes     |                        | 145       | Single | 2 Island, 4 Tracks | Elevated |
| H 02  | 獣道           | Kemonomichi         |         | No      |                        |           |        | 2 Side, 3 Tracks   | Elevated |
| H 03  | きりさめ新都心 | Kirisame-Shintoshin |         | Yes     |                        | 90        | Double | 1 Island, 2 Tracks | Underground |
| GO 06 | 人間の里       | Ningennosato        |         | Yes     |                        |           |        | 4 Island, 8 Tracks | Underground |

Kyuto Main Line:<br>
#### Moriya Shrine → Chireiden
Note: Due to limited geographical information, some station names are original fictional creations.<br>

| #          | Station Name | Express Stop | Mileage | Travel Time (Local) | Depth (Gensokazana=0m) | Max Speed | Tracks | Platform Type | Structure |
| ---------- | ------------ | ------------ | ------- | ------------------- | ---------------------- | --------- | ------ | ------------- | --------- |
| GO 12      | 守矢神社     | ○            |         |                     |                        | 105       | Single | 2 Island, 3 Tracks | Ground    |
| C 13       | 湖浜八坂     | ↓            |         |                     |                        |           |        | 1 Side, 1 Track    | Ground    |
| C 14       | 幻想風穴     | ○            |         |                     | 0                      | 95        |        | 2 Side + 1 Side, 3 Tracks | Ground |
| 15         | 黒谷（信）   | ↓            |         |                     | -203                   |           |        | 0 Platform, 2 Tracks | In cavern |
| 16         | 500m定点     | ↓            |         |                     | -500                   |           |        | 0 Platform, 1 Track | In cavern (tunnel) |
| 17         | 下人里（信） | ↓            |         |                     | -738                   |           |        | 0 Platform, 2 Tracks | In cavern (tunnel) |
| 18         | 1500m定点    | ↓            |         |                     | -1500                  |           |        | 0 Platform, 1 Track | In cavern (tunnel) |
| 19         | うつほ定点   | ↓            |         |                     | -2372                  |           |        | 0 Platform, 1 Track | In cavern |
| 20         | 上旧都定点   | ↓            |         |                     | -2705                  |           |        | 0 Platform, 1 Track | In cavern |
| 21         | 深道（信）   | ↓            |         |                     | -2908                  |           |        | 0 Platform, 2 Tracks | In cavern |
| C 22/CK 21 | 水橋         | ○            |         |                     | -2946                  |           |        | 2 Side + 1 Island, 4 Tracks | Ground (cavern) |
| CK 20      | 地霊上水     | ↓            |         |                     | -2951                  |           |        | 1 Side, 1 Track    | Ground (cavern) |
| CK 19      | 境ノ沢       | ↓            |         |                     | -2953                  |           |        | 1 Side, 1 Track    | Ground (cavern) |
| CK 18      | 泉下         | ↓            |         |                     | -2950                  |           |        | 1 Side, 1 Track    | Ground (cavern) |
| CK 17      | 冥関         | ↓            |         |                     | -2957                  |           |        | 1 Side, 1 Track    | Ground (cavern) |
| CK 16      | 大江小路     | ↓            |         |                     | -2961                  |           |        | 1 Side, 1 Track    | Ground (cavern) |
| CK 15      | 湯道口       | ↓            |         |                     | -2965                  |           |        | 1 Side, 1 Track    | Ground (cavern) |
| CK 14      | 星熊温泉     | ○            |         |                     | -2968                  |           |        | 2 Side, 4 Tracks   | Ground (cavern) |
| CK 13      | 星熊本町     | ↓            |         |                     | -2966                  |           |        | 2 Side, 2 Tracks   | Ground (cavern) |
| CK 12      | 鬼窪         | ↓            |         |                     | -2969                  |           |        | 2 Side, 2 Tracks   | Ground (cavern) |
| CK 11      | サトリ       | ↓            |         |                     | -2971                  |           |        | 2 Side, 2 Tracks   | Ground (cavern) |
| CK 10      | 鬼灯町       | ↓            |         |                     | -2973                  |           |        | 2 Side, 2 Tracks   | Ground (cavern) |
| CK 09      | 東旧都       | ↓            |         |                     | -2980                  |           |        | 2 Island, 2 Tracks | Ground (cavern) |
| CK 08      | 旧都         | ○            |         |                     | -2974                  |           |        | 2 Island, 4 Tracks | Ground (cavern) |
| CK 07      | 盃町         | ↓            |         |                     | -2981                  |           |        | 2 Island, 2 Tracks | Ground (cavern) |
| CK 06      | 下旧都       | ↓            |         |                     | -2979                  |           |        | 2 Side, 4 Tracks   | Ground (cavern) |
| CK 05      | 濁淵         | ↓            |         |                     | -2987                  |           |        | 2 Side, 3 Tracks   | Ground (cavern) |
| CK 04      | 湯ノ淵       | ↓            |         |                     | -2989                  |           |        | 2 Side, 2 Tracks   | Ground (cavern) |
| CK 03      | 烏宮         | ↓            |         |                     | -2991                  |           |        | 2 Side, 3 Tracks   | Ground (cavern) |
| CK 02      | 霊烏落合     | ↓            |         |                     | -2996                  |           |        | 2 Side, 2 Tracks   | Ground (cavern) |
| CK 01      | 上古明地     | ↓            |         |                     | -3001                  |           |        | 2 Side, 2 Tracks   | Ground (cavern) |
| CK 00      | 地霊殿       | ○            |         |                     | -3017                  |           |        | 2 Island, 4 Tracks | Ground (cavern) |

Koto・Yokainoyama・Yuumei-kekkai・Meikai Lines:<br>
#### Koumakan → Saigyou Ayakashi
Koumakan -- ⚡ DC 1500V <-> ⚡ AC 20kV -- Voile<br>
Note: Due to limited geographical information, some station names are original fictional creations.<br>

##### Koto Line
| #    | Station Name | Express Stop | Mileage | Travel Time (Local) | Travel Time (Rapid) | Max Speed | Tracks | Platform Type | Structure |
| ---- | ------------ | ------------ | ------- | ------------------- | ------------------- | --------- | ------ | ------------- | --------- |
| N 19 | 紅魔館       | ○            | 0       | 0                   |                     | 95        | Single | 2 Side, 3 Tracks   | Ground    |
| M 20 | ヴワル       | ↓            |         |                     |                     |           |        | 1 Side, 2 Tracks   | Ground    |
| M 21 | 霧の湖浜     | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| M 22 | 再思の道     | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| M 23 | 无缘冢       | ○            |         |                     |                     |           |        | 2 Island, 4 Tracks | Ground    |

##### Yokainoyama Line
| #    | Station Name   | Express Stop | Mileage | Travel Time (Local) | Travel Time (Rapid) | Max Speed | Tracks | Platform Type | Structure |
| ---- | -------------- | ------------ | ------- | ------------------- | ------------------- | --------- | ------ | ------------- | --------- |
| M 23 | 无缘冢         | ○            |         |                     |                     |           |        | 2 Island, 4 Tracks | Ground    |
| Y 24 | 山前大川       | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| 25   | 新无缘冢（信） | ↓            |         |                     |                     | 160       | Double | 0 Platform, 3 Tracks | Ground  |
| Y 26 | 八坂           | ↓            |         |                     |                     |           |        | 2 Side, 2 Tracks   | Ground    |
| Y 27 | 河城           | ○            |         |                     |                     |           |        | 2 Island, 4 Tracks | Ground    |
| Y 28 | 北河城         | ↓            |         |                     |                     |           |        | 1 Island, 2 Tracks | Ground    |
| Y 29 | 中寧           | ↓            |         |                     |                     |           |        | 2 Island, 2 Tracks | Ground    |
| Y 30 | 山前下田       | ↓            |         |                     |                     |           | Single | 2 Side, 2 Tracks   | Ground    |
| Y 31 | 東文           | ↓            |         |                     |                     |           |        | 2 Side, 2 Tracks   | In tunnel |
| Y 32 | 文             | ○            |         |                     |                     |           |        | 2 Side, 2 Tracks   | Ground    |
| Y 33 | 二ノ森         | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| Y 34 | 雨滝           | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| Y 35 | 静葉           | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| Y 36 | もみじ山       | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| Y 37 | 紫ヶ岡         | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| Y 38 | 日橋           | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| Y 39 | 南八雲         | ↓            |         |                     |                     |           |        | 2 Side, 2 Tracks   | Ground    |
| Y 40 | 八雲邸         | ○            |         |                     |                     | 95        | Single | 2 Side, 3 Tracks   | Ground    |

##### Yuumei-kekkai Line
| #    | Station Name   | Express Stop | Mileage | Travel Time (Local) | Travel Time (Rapid) | Max Speed | Tracks | Platform Type | Structure |
| ---- | -------------- | ------------ | ------- | ------------------- | ------------------- | --------- | ------ | ------------- | --------- |
| Y 40 | 八雲邸         | ○            |         |                     |                     | 95        | Single | 2 Side, 3 Tracks   | Ground    |
| U 41 | 山後大野       | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| U 42 | 堀川           | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| U 43 | 山後池沼       | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| U 44 | 八雲白岡       | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| U 45 | 東風谷         | ↓            |         |                     |                     |           |        | 1 Island, 2 Tracks | Ground    |
| U 46 | 風谷           | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| U 47 | 山見           | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| U 48 | 山後中川       | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| 49   | 平岡（信）     | ↓            |         |                     |                     |           |        | 0 Platform, 2 Tracks | Ground  |
| U 50 | 恵川           | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| U 51 | 小野塚         | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| U 52 | 飯岡           | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| U 53 | 宇佐見         | ↓            |         |                     |                     |           |        | 2 Side, 2 Tracks   | Ground    |
| 54   | 北宇佐見（信） | ↓            |         |                     |                     | 140       | Double | 0 Platform, 2 Tracks | Ground  |
| U 55 | メリー湿原     | ↓            |         |                     |                     |           |        | 2 Side, 2 Tracks   | Ground    |
| U 56 | 冥界口         | ○            |         |                     |                     |           |        | 2 Island, 4 Tracks | Ground    |
| U 57 | 浜川幽別       | ↓            |         |                     |                     |           |        | 2 Side, 2 Tracks   | Ground    |
| 58   | 三途定点       | ↓            |         |                     |                     |           |        | 2 Side, 2 Tracks   | In tunnel |
| 59   | 彼岸定点       | ↓            |         |                     |                     |           |        | 2 Side, 2 Tracks   | In tunnel |
| U 60 | 北幌           | ↓            |         |                     |                     |           |        | 2 Side, 2 Tracks   | Ground    |
| U 61 | 幽明           | ○            |         |                     |                     | 85        | Single | 2 Side, 2 Tracks   | Ground    |

##### Meikai Line
| #    | Station Name | Express Stop | Mileage | Travel Time (Local) | Travel Time (Rapid) | Max Speed | Tracks | Platform Type | Structure |
| ---- | ------------ | ------------ | ------- | ------------------- | ------------------- | --------- | ------ | ------------- | --------- |
| U 61 | 幽明         | ○            |         |                     |                     | 85        | Single | 2 Side, 2 Tracks   | Ground    |
| S 62 | 幽明西三条   | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| S 63 | 新幽明       | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| S 64 | 永江         | ↓            |         |                     |                     |           |        | 1 Island, 2 Tracks | Ground    |
| S 65 | 桜狩         | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| S 66 | 東メルラン   | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| S 67 | メルラン     | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| S 68 | 幽明池田     | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| S 69 | 幽明白滝     | ↓            |         |                     |                     |           |        | 1 Island, 2 Tracks | Ground    |
| S 70 | 冥界上川     | ↓            |         |                     |                     |           |        | 2 Side, 2 Tracks   | Ground    |
| S 71 | 冥界中里     | ↓            |         |                     |                     |           |        | 2 Side, 2 Tracks   | Ground    |
| S 72 | 北中里       | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| S 73 | 太田         | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| S 74 | 空川         | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| S 75 | 白玉階段     | ↓            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |
| S 76 | 白玉楼       | ○            |         |                     |                     |           |        | 2 Side, 2 Tracks   | Ground    |
| S 77 | 西行妖       | ○            |         |                     |                     |           |        | 1 Side, 1 Track    | Ground    |

Hakurei East Line・Mist Lake - Yokai Mountain High-Speed Line (SFS)<br>
#### Hakurei Shrine East → Shin-Koma
##### Hakurei East Line
| #   | Station Name | Express Stop | Mileage | Travel Time (Local) | Travel Time (Rapid) | Max Speed | Tracks | Platform Type | Structure |
| --- | ------------ | ------------ | ------- | ------------------- | ------------------- | --------- | ------ | ------------- | --------- |
|     | 博麗神社東   | ○            |         |                     |                     | 120       | Double | Special Type  | Ground    |
|     | 新紅魔       | ○            |         |                     |                     | 165       | Double | 2 Island, 4 Tracks | Elevated |

#### Ningennosato Central → Yakumotei
##### Mist Lake - Yokai Mountain High-Speed Line (SFS Menschendorf-Youkaiberg)
| #    | Station Name       | Express Stop | Mileage | Travel Time (Local) | Travel Time (Rapid) | Max Speed | Tracks | Platform Type | Structure |
| ---- | ------------------ | ------------ | ------- | ------------------- | ------------------- | --------- | ------ | ----------------- | --------- |
|      | 人里中央           | ○            |         |                     |                     | 90        | Double | Special Type      | Underground |
|      | 稗田               | ↓            |         |                     |                     | 140       |        | 2 Side, 2 Tracks  | Underground |
|      | 魔法の森           | ○            |         |                     |                     |           |        | 2 Island, 2 Tracks | Ground   |
|      | 紅魔館             | ○            |         |                     |                     |           |        | 2 Side, 2 Tracks  | Elevated  |
|      | 新紅魔             | ○            |         |                     |                     | 165       | Double | 2 Island, 4 Tracks | Elevated |
|      | 新无缘冢（分岐点） | ↓            |         |                     |                     | 240       | Double | 0 Platform, 2 Tracks | Ground / Bridge |
| Y 27 | 河城               | ○            |         |                     |                     |           |        | 2 Island, 2 Tracks | Ground   |
| Y 32 | 文                 | ○            |         |                     |                     |           |        | 2 Island, 2 Tracks + Passing Tracks | Ground |
| Y 36 | もみじ山           | ↓            |         |                     |                     |           |        | 1 Side, 1 Track + Passing Track | Ground |
| Y 40 | 八雲邸             | ○            |         |                     |                     |           | Single | 3 Side, 4 Tracks  | Ground    |

### Train Schedules
#### Loop Line
| Station      | Local 103M | Local 101M | L-Exp Ayunokaze 15M | Local 105M | Rapid Moriya 107M | Extra Exp 9001 |
| ------------ | ---------- | ---------- | ------------------- | ---------- | ----------------- | -------------- |
| 博麗神社     | 0851       | 0721       | 0930                | 0940       | 1002              | 1050           |
| 南博麗       | 0855       | 0725       | ↓                   | 0945       | ↓                 | ↓              |
| 永遠亭       | 0900       | 0730       | 0938                | 0950       | 1010              | ↓              |
| 竹林         | 0903       | 0733       | ↓                   | 0953       | ↓                 | ↓              |
| 南人間の里   | 0910       | 0740       | ↓                   | 1000       | ↓                 | ↓              |
| 人間の里     | 0912       | 0742       | 0947                | 1004       | 1022              | 1112           |
| 西人間の里   | =          | =          | ↓                   | 1007       | 1025              | ↓              |
| 命蓮寺       |            |            | 0953                | 1012       | 1029              | ↓              |
| 北命蓮寺     |            |            | ↓                   | 1015       | ↓                 | ↓              |
| 妖怪の樹海   |            |            | ↓                   | 1020       | ↓                 | ↓              |
| 草田         |            |            | ↓                   | 1023       | ↓                 | ↓              |
| 守矢神社     |            |            | 1001                | 1026       | 1038              | 1128           |
| 風神の湖     |            |            | ↓                   | =          | =                 | =              |
| 東守矢       |            |            | ↓                   |            |                   |                |
| 玄武の沢     |            |            | ↓                   |            |                   |                |
| 香霖堂前     |            |            |                     |            |                   |                |
| 魔法の森     |            |            |                     |            |                   |                |
| 霧の湖       |            |            | ↓                   |            |                   |                |
| 紅魔館       |            |            |                     |            |                   |                |
| 上霧の湖     |            |            | ↓                   |            |                   |                |
| 北博麗       |            |            | ↓                   |            |                   |                |
| 博麗神社     |            |            |                     |            |                   |                |

## Rolling Stock
Except for the E127 series, other trains will gradually no longer be recommended. In addition, scenarios corresponding to different signaling systems are provided so players can select suitable trains.

### Express Trains (Planned)
#### L Limited Express "Ayunokaze"
Rolling stock: JNR 381 series (6-car formation)<br>
Operating speed: 120 km/h (Signal limit: 125 km/h)<br>
Stops: Ningennosato --- Myorenji --- Moriya Shrine --- Korindomae --- Koumakan --- Hakurei Shrine --- Eientei --- Ningennosato (within Loop Line)<br>

#### Moonlight Kouma
Rolling stock: JNR 381 series (6-car formation)<br>
Maximum operating speed: 120 km/h (Signal limit: 125 km/h)<br>
Stops: Koumakan --- Hakurei Shrine --- Ningennosato --- Moriya Shrine --- Korindomae --- Koumakan<br>

#### Limited Express "Ayakashi"
Rolling stock: JNR 485 series (4-car formation)<br>
Maximum operating speed: 140 km/h (Signal limit: 145 km/h)<br>
Stops: Ningennosato --- Moriya Shrine --- Koumakan --- Muenzuka --- Kawashiro --- Aya --- Yakumotei --- Meikaiguchi --- Yuumei --- Hakugyokurou --- Saigyou Ayakashi<br>

#### Sleeper Limited Express "Inaba"
Rolling stock: JNR 24 series sleeping cars + EF81 electric locomotive (10-car formation)<br>
Maximum operating speed: 110 km/h<br>
Stops: Eientei --- Ningennosato --- Moriya Shrine --- Koumakan --- Muenzuka --- Kawashiro --- Aya --- Yakumotei --- Meikaiguchi --- Yuumei --- Hakugyokurou --- Saigyou Ayakashi<br>

#### Express "Kirisame"
Rolling stock: JR 681 series (9-car formation)<br>
Maximum operating speed: 160 km/h<br>
Stops: Hakurei Shrine --- Ningennosato --- Myorenji --- Moriya Shrine (via Hakurei Moriya Line)<br>

#### High-Speed Express "Murasaki"
Rolling stock: 200 Series Shinkansen / CRH1A<br>
Maximum operating speed: 240 km/h<br>
Stops: Hakurei Shrine East --- Shin-Koma --- Kawashiro --- Aya --- Yakumotei<br>

#### YSE (Yokai Mountain Super Express)
Rolling stock: 200 Series Shinkansen / Baureihe 402 (ICE 2)<br>
Maximum operating speed: 250 km/h<br>
Stops: Ningennosato Central --- Koumakan --- Shin-Koma --- Kawashiro --- Aya --- Momijiyama --- Yakumotei<br>

#### Limited Express "Utsuho"
Rolling stock: JR 681 series (9-car formation)<br>
Maximum operating speed: 120 km/h<br>
Stops: Ningennosato --- Moriya Shrine --- Gensokazana --- Mizubashi --- Kyuto --- Chireiden<br>

### Train Numbering Rules
#### Without through-operation:
100 ~ 199: Loop Line<br>
200 ~ 299: Koto Line<br>
300 ~ 399: Yokainoyama Line, Yuumei-kekkai Line, Meikai Line<br>
400 ~ 499: Kyuto Main Line<br>
500 ~ 599: Hakurei Moriya Line<br>
600 ~ 699: Mist Lake Line, Yokainoyama Line (Standard Gauge)<br>
700 ~ 799: All trains via Hakurei East Line, regardless of through-operation<br>

#### With through-operation:
1000 ~ 1999: Koto Line --- through to Yokainoyama Line / Netherworld (except Express/Limited Express)<br>
2000 ~ 2999: Loop Line --- through to Kyuto Main Line (except Express/Limited Express)<br>
3000 ~ 3999: Loop Line --- via Hakurei Moriya Line<br>

##### Tens digit rules (non-express trains):
01 ~ 20: Rapid trains<br>
21 ~ 99: Local trains<br>

#### Express trains:
1, 2: Sleeper Limited Express "Inaba"<br>
3, 4: Limited Express "Ayakashi"<br>
5 ~ 10: Limited Express "Utsuho"<br>
11 ~ 29: Loop Line Limited Express / Express<br>
31 ~ 99: Express services via Koto Line, Yokainoyama Line, Yuumei-kekkai Line, Meikai Line (excluding Inaba and Ayakashi)<br>

#### Others:
9000 ~ 9999: Extra / chartered trains<br>

#### Notation & Symbols
##### Suffix:
M: Electric Multiple Unit (EMU)<br>
Re / None: Locomotive-hauled passenger coaches<br>

##### Prefix:
YSE: Yokaizan Super Express (Shinkansen EMU or German DB high-speed EMU)<br>
D: High-speed EMU (Shinkansen EMU or Chinese CRH high-speed EMU)<br>
S: Suburban / Commuter EMU<br>

### On-Train Announcement Languages
(Numbers indicate the playback order of each language in train announcements)

| Train Category | Japanese | English | Chinese | Korean | German |
| -------------- | -------- | ------- | ------- | ------ | ------ |
| Loop Line Local / Rapid | ○ (1) | ○ (2) | ○ (3) | | |
| Loop Line Local (One-man) | ○ (1) | ○ (2) | | | |
| Koto & Yokainoyama Line Local / Rapid | ○ (1) | ○ (2) | | | |
| Yuumei-kekkai & Meikai Line Local | ○ | | | | |
| Kyuto Main Line Local | ○ | | | | |
| Regular Express / Limited Express | ○ (1) | ○ (2) | ○ (3) | ○ (4) | |
| YSE | ○ (2) | ○ (3) | ○ (4) | ○ (5) | ○ (1) |
| D-Train | ○ (3) | ○ (2) | ○ (1) | | |
| S-Train | ○ (1) | ○ (3) | ○ (4) | | ○ (2) |
| Extra / Chartered Train | ○ | | | | |

### Station Departure Melodies
| Station | Occasion | Original Song Name | Source |
| ------- | -------- | ------------------ | ------ |
| Hakurei Shrine | Pre-announcement chime | 芥川龍之介の河童～Candid Friend | [nicocommons](https://commons.nicovideo.jp/users/upload/157209?page=2) |
| Hakurei Shrine | Local departure | 少女綺想曲 ～ Dream Battle | [nicocommons](https://commons.nicovideo.jp/users/upload/157209?page=2) |
| Hakurei Shrine | Rapid departure | 少女綺想曲 | Project Contributor |
| Hakurei Shrine | Limited Express departure | あゆのかぜ (Long ver) | Project Author |
| Minami-Hakurei | All departures | 神々が恋した幻想郷 | [nicocommons](https://commons.nicovideo.jp/users/upload/157209?page=2) |
| Eientei | All departures | シンデレラケージ ～ Kagome-Kagome | [nicocommons](https://commons.nicovideo.jp/users/upload/157209?page=2) |
| Chikurin | All departures | 月まで届け、不死の煙 | [nicocommons](https://commons.nicovideo.jp/users/upload/157209?page=2) |
| Minami-Ningennosato | All departures | 魔女達の舞踏会 | [nicocommons](https://commons.nicovideo.jp/users/upload/157209?page=2) |
| Ningennosato | Pre-announcement (Clockwise) | 遠野幻想物語 | Project Author |
| Ningennosato | Pre-announcement (Counter-clockwise) | 神社から見える月 | Project Author |
| Ningennosato | Local departure | 永遠の巫女 | [nicocommons](https://commons.nicovideo.jp/users/upload/157209?page=2) |
| Ningennosato | Rapid departure | Track name unknown | Project Contributor |
| Ningennosato | Limited Express departure | あゆのかぜ (Short ver) | Project Author |
| Nishi-Ningennosato | All departures | 緋想天 | [nicocommons](https://commons.nicovideo.jp/users/upload/157209?page=2) |
| Myorenji | All departures | 万年置き傘にご注意を | [nicocommons](https://commons.nicovideo.jp/users/upload/157209?page=2) |
| Kita-Myorenji | All departures | 幽霊客船の時空を越えた旅 | [nicocommons](https://commons.nicovideo.jp/users/upload/157209?page=2) |
| Yokai Sea of Trees | All departures | 運命のダークサイド | [nicocommons](https://commons.nicovideo.jp/users/upload/157209?page=2) |
| Kusada | All departures | 少女が見た日本の原風景 | [nicocommons](https://commons.nicovideo.jp/users/upload/157209?page=2) |
| Moriya Shrine | Limited Express departure | あゆのかぜ (Short ver) | Project Author |
| Moriya Shrine | Local departure | ネイティブフェイス | [nicocommons](https://commons.nicovideo.jp/users/upload/157209?page=2) |
| Korindomae | All departures | 恋色マスタースパーク | [nicocommons](https://commons.nicovideo.jp/users/upload/157209?page=2) |
| Forest of Magic | All departures | the Grimoire of Alice | [nicocommons](https://commons.nicovideo.jp/users/upload/157209?page=2) |
| Mist Lake | All departures | おてんば恋娘 | [nicocommons](https://commons.nicovideo.jp/users/upload/157209?page=2) |
| Koumakan | Limited Express departure | あゆのかぜ (Short ver) | Project Author |
| Koumakan | Local departure | 明治十七年の上海アリス | [nicocommons](https://commons.nicovideo.jp/users/upload/157209?page=2) |
| Kami-Kirinoko | All departures | おてんば恋娘 | [nicocommons](https://commons.nicovideo.jp/users/upload/157209?page=2) |
| Kita-Hakurei | All departures | 仰空 | [nicocommons](https://commons.nicovideo.jp/users/upload/157209?page=2) |

`Note: Fuujinnoko and Genbunosawa stations have no departure melodies.`

## Project History & Version Roadmap
- 2023-6-9: Repository created
- 2023-6-20: Release v0.2 preview, started promotion on video websites
- 2023-6-30: Release v0.3 preview
- 2023-7-20: Release v0.4 preview
- 2023-7-23: Release v0.5 preview, basic structures (Hakurei Shrine – Ningennosato) completed
- 2023-7-28: Release v0.6 preview
- 2023-7-30: Release v0.7 preview
- 2023-8-4: Release v0.8 preview
- 2023-8-5: Release v0.9 preview
- [x] **2023-8-10: Release v1.0 (Loop Line: Hakurei Shrine – Ningennosato)**
- 2023-9-13: Release v1.1 preview
- 2023-10-10: Release v1.2 preview
- 2023-10-26: Release v1.3 preview
- 2023-11-1: Release v1.4 preview
- 2023-11-3: Release v1.5 preview
- 2023-11-8: Release v1.6 preview
- 2023-11-10: Release v1.7 preview
- 2023-11-22: Release v1.8 preview
- 2023-11-27: Release v1.9 preview
- [x] **2023-12-1: Release v2.0 (Loop Line: Ningennosato – Moriya Shrine)**
- [X] **2024-3-16: Release v2.0.1 (Loop Line: Ningennosato – Moriya Shrine)**
- 2024-3-31: Development paused
- [x] **2024-11-17: Release v2.0.2 (Loop Line: Ningennosato – Moriya Shrine)**
- 2025-6-9: Resume development
- [X] **2025-12-31: Release v3.0 (Loop Line complete loop)**
- [ ] ?-?-?: Release v4.0 (Kyuto Main Line)
- [ ] ?-?-?: Release v5.0 (Koto Line)
- [ ] ?-?-?: Release v6.0 (Yokainoyama Line narrow/standard gauge high-speed line, Hakurei East Line)
- [ ] ?-?-?: Release v7.0 (Yuumei-kekkai Line)
- [ ] ?-?-?: Release v8.0 (Meikai Line)
- [ ] ?-?-?: Release v9.0 (Hakurei Moriya Line)
- [ ] ?-?-?: Release v10.0 (Full railway network complete form, final project version, permanent end of development)
