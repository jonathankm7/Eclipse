# Eclipse

A 3D space flight and trading game that runs in the browser as a single HTML file.

Fly between nine star systems, five in the Eclipse galaxy and four in Vael, trade goods, dock at stations, rent and buy rooms, and run your own shipping company with crewed freighters. Run your company from anywhere with K: shop purchases go into your depots, freighters load from them and run queued routes, and refitted starship carriers move ships between yards. Buy a building for your headquarters and hire executives away from the megacorporations to run shipping, supply, exports, hiring, leases and security for you. In Regal, run for the Senate or, as a senator, for Emperor Elect; pay politicians to stand; and bring your own bills on taxes and the war. Watch the megacorporations' share prices and profits on the Regal Exchange, take their markets, and pass the Anti-Trust Act to break them up. Property values rise and fall with each city’s trade and at random. In Expectation, walk into hotel towers to rent or buy rooms, lease offices in the office towers, or buy a whole building as headquarters or to let. Press M for the galaxy map: a 3D map of all five systems that you can turn (drag), pan (right-drag) and zoom (wheel, or double-click a system to fly in). It, the calendar (L), holdings (B) and factions (Y) work in flight, in stations and on planet surfaces. Fly close to Thalassa, Strive, Rime, Regal, Korrin, Longing, Sable, Veyra, Pale or Expectation and press Enter to descend, then land and walk around in your spacesuit. Buy hand weapons at the stations to deal with the Kull on Strive.

Every exchange keeps a real count of each good: mines, farms, factories and shipyards owned by the factions produce and use goods every hour, haulers move stock between hubs, and prices follow the stock (see the Economy tab at any Coms Hub). Your company can build its own sites on planets: scout with the survey scanner (G, on foot or flying low), mark a spot that suits a mine (thirteen ores and minerals), water works, resin station, farm, logging camp, lumber mill or foundry, order it built, then ship the materials, prefab machinery and hired construction workers down by freighter, and haul the goods back to sell. In Expectation the Skyport tower on the streets is Zenith Skyport (street doors in, street lift down), and east of it is a shipyard district with the Amor Shipyards showroom, hull exchange, slipways and plots for company shipworks lines. In the Property tab you can rent or buy depots, business offices, chip factories and (in Expectation) shipworks lines that build licensed ship designs; berth counters sell private hangars. Growing past 20 employees takes an office and an accountant. Gas skimmers collect helium-3 over the gas giants.

Walk into the megacorporations’ own offices, talk their people into working for you before the president catches you, or book a meeting to haggle over business, security contracts and votes. Telluria is run by the Hegemony, but three megacorporations (Runga Kutta, Euclid-Creon and Dirac Sun) and the people’s movement Tel Civic pull the strings, while the Kull swarm raids shipping, mines and outposts (fly out and break the raids, and think twice before entering Char). The Kull also besiege stations: long battles that you and your warships can join, and a station that falls stays shut until it is retaken. At Fort Halden, above Helion, you can meet the fleet’s general, sell the fleet arms and warships, and join its campaign to clear Char once the Senate orders it. Your company can fight back with its own warships, soldiers, defense platforms and hired security, and can buy or sell insurance against the losses. Every faction keeps track of how it sees you (press Y). On Regal, in the Helion system, the Senate of Telluria meets in the Capitol: 84 politicians stand in weekly elections for 12 Senate seats and the Emperor Elect, and the Senate votes on taxes, tariffs, anti-trust, and the fleet’s orders, budget and squadrons. You can fund campaigns, vote, lobby, bribe, register your company as a party and run for office yourself. Between sessions the politicians go about their day: find them in their Capitol offices, walking the streets, or at home, where a visit counts for more. The megacorporations buy the Senate with their profits, and you can loosen their grip: tax them, take their markets, hire away their executives, attack their liners (their warships will come for you), or pass the Anti-Trust Act and break them up one vote at a time. You can buy Crownview House, a mansion with its own grounds, and host galas there. Push a company too far, or threaten the wrong senator, and an assassin comes for you: a knife, a fast sleek ship and very little warning. You have health on foot, armor to buy, an alarm, bodyguards and an escort ship, and you can post guards in the Senate and at the senators’ homes. Do enough shady business and a black envelope tells you where the black market is. You can also put on a disguise, get past the guards and kill a politician yourself (hold X beside them), then lose the hunt before anyone learns your face. And an Emperor Elect with the Senate in their pocket can suspend the elections, rule by decree under martial law and commandeer private armies, until the unrest brings them down. If the Senate votes to take your own army, you choose: surrender it, or refuse and fight a war with the Hegemony. Weeks are five days long (Dawnday, Tideday, Goldday, Duskday, Restday), and you need to sleep about once a week.

Build your own space station in deep space: buy a charter, choose a place, send freighters with materials, and watch it rise piece by piece from a keel to turning rings (Space station tab in any Coms Hub). Then dock, walk aboard, and fit it out with farms, factories, homes, trade docks and a command deck that need power and people to run. As Emperor under martial law you can disband a megacorporation for good.

The design outline for factions, the economy and politics, with the list of features still to come, is in [docs/Eclipse Politico Economy.md](docs/Eclipse%20Politico%20Economy.md).

## Play

Open `index.html` in a browser. It loads three.js (r128) from cdnjs, so it needs an internet connection. Progress is saved in the browser's localStorage.

`names.html` is a reference page listing the game's places, ships and characters.

## Credits

The Shredder creature is adapted (recoloured, re-encoded and animated) from ["Hiveknight" by zaphiron](https://sketchfab.com/3d-models/none-891bd8d654aa4b26841a41ff02beca9a), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Textures, terrain and ships

Everything below was resized, re-baked or recoloured for the game. Sketchfab items are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

### `assets/city.js`
- Expectation: tower facades rendered from "Tri-Planar City" by d880 · CC BY 4.0 · https://sketchfab.com/3d-models/tri-planar-city-6c11167cdec04e8a9ea1bb9a7d19d0a9
- city map from "Procedural Cityscape" by re1monsen · CC BY 4.0 · https://sketchfab.com/3d-models/procedural-cityscape-128adb7554f44a68bc02497b3830651a

### `assets/common.js`
- Ground detail for Eclipse, resampled from:
- "Moon Terrain" by abhayexe · CC BY 4.0 · https://sketchfab.com/3d-models/moon-terrain-379fb87fe8b6412c881b9b2f8dc8a8f7
- "forest ground 600k raw scan" by 3dhdscan · CC BY 4.0 · https://sketchfab.com/3d-models/forest-ground-600k-raw-scan-6458e0f109ac4a5da88eeb9869dc1e09

### `assets/korrin.js`
- Korrin, resampled from "Martian Terrain" by Kubocarte · CC BY 4.0 · https://sketchfab.com/3d-models/martian-terrain-283f84f89cb24045ab30ed9f9393aa5c

### `assets/longing.js`
- Longing, resampled from "Foreign Canyon - Terrain" by artfromheath · CC BY 4.0 · https://sketchfab.com/3d-models/foreign-canyon-terrain-6fb8d28d4ad943e2bf2ea5b4f0c1e2c3

### `assets/rime.js`
- Rime, resampled from "Snowy Mountain - Terrain" by artfromheath · CC BY 4.0 · https://sketchfab.com/3d-models/snowy-mountain-terrain-9fa3c56fd32746bcb0e06cd2c4229ca0
- and "Rock terrain with melting snow" by Lassi Kaukonen · CC BY 4.0 · https://sketchfab.com/3d-models/rock-terrain-with-melting-snow-b45847ec8b5943f4b93c96a405887c9e

### `assets/sable.js`
- Sable, resampled and recoloured from "Wet/Humid Desert" by artfromheath · CC BY 4.0 · https://sketchfab.com/3d-models/wethumid-desert-terrain-9009ca8b79c54e1999f08c6d9aa1bb6b

### `assets/ships.js`
- Ship hulls for Eclipse, from the Ultimate Spaceships pack by Quaternius (quaternius.com) · CC0 1.0, public domain
- https://opengameart.org/content/lowpoly-spaceships-pack · repacked for the game

### `assets/station.js`
- Station panels for Eclipse, rendered or resized from these models:
- "Sci-Fi Hallway" by mshtk · CC BY 4.0 · https://sketchfab.com/3d-models/sci-fi-hallway-e48fcb41246849a49b51c4246885b16e
- "Space Station Modular Assets" by Josh (JoshSoutter) · CC BY 4.0 · https://sketchfab.com/3d-models/space-station-modular-assets-student-work-538f1b2403da4074ad7424f29974bae3
- "Sci-fi Hallway Tube" by SlyEye · CC BY 4.0 · https://sketchfab.com/3d-models/sci-fi-hallway-tube-6987b3d35d2441e4b83ed9f87fbb74ff
- "spaceship corridor/hallway" by zaki razzaque · CC BY 4.0 · https://sketchfab.com/3d-models/spaceship-corridorhallway-26ea6b3ba92040abacea584c61ab69d1

### `assets/suit.js`
- The player's spacesuit and the hand weapons, all by Quaternius (quaternius.com) · CC0 1.0, public domain
- Spacesuit ("Astronaut") https://poly.pizza/m/3hC2i0CTuO
- Weapons https://poly.pizza/m/uw4B33Mm0d · https://poly.pizza/m/NHYaHnTNIM · https://poly.pizza/m/j40c8VDdAQ · https://poly.pizza/m/JqdHbURERk · https://poly.pizza/m/TuHM3CURcC · https://poly.pizza/m/VU7QiZYae0 · https://poly.pizza/m/r10Gkf9yDs

### `assets/warships.js`
- Warships, the defense platform, the security gunship and the ships of the Grand Tellurian Fleet (repainted), simplified and repacked:
- Javelin: "Space ship 1" by antoniojmonteiro · CC BY 4.0 · https://sketchfab.com/3d-models/space-ship-1-7b29332a93db4787a85a1fb48074501e
- Falchion: "space ship" by wildcake · CC BY 4.0 · https://sketchfab.com/3d-models/space-ship-91aad43c4a7449278d10c362aeac1c12
- Partisan: "Spaceship" by Darren McNerney 3D · CC BY 4.0 · https://sketchfab.com/3d-models/spaceship-70e786969e70447c86bc4168df8ccbcd
- Bailiff: "Rusty Diplomatic Spaceship" by Léonard_Doye / Leoskateman · CC BY 4.0 · https://sketchfab.com/3d-models/rusty-diplomatic-spaceship-5ac54c8dfab84c98afcde8880126283b
- Rampart: "SpaceShip AV-007" by Muffin_one · CC BY 4.0 · https://sketchfab.com/3d-models/spaceship-av-007-1cd9c6349e714d5ead082177dc9e1250
- Resolute: "Colony Tactical Ship" by R-LAB · CC BY 4.0 · https://sketchfab.com/3d-models/colony-tactical-ship-050dae751a404f3087aac9241958e2b1
- Sentinel: "Captain X Ship - SOMCU" by Jacob Quintana, [STICK O’ MEDIA Entertainment](https://www.youtube.com/@STICKOMEDIA/featured) · CC BY 4.0 · https://sketchfab.com/3d-models/captain-x-ship-somcu-1d197294bcd748b2b9d3f2bb8b5fd901

### `assets/haulers.js`
- Freighters, simplified and repacked:
- Drover: "SPACESHIP - CARGO" by Kerem Kavalci · CC BY 4.0 · https://sketchfab.com/3d-models/spaceship-cargo-e9faa887c3684271b67be00649e11dcf
- Carrack: "Cargo Spaceship" by blaice · CC BY 4.0 · https://sketchfab.com/3d-models/cargo-spaceship-a53147cc2da943e7ae07f1e0b0a31518
- Leviathan: "Spaceship Nx-01" by Muffin_one · CC BY 4.0 · https://sketchfab.com/3d-models/spaceship-nx-01-d2bc79baf0864aadab9c2e60473b69ae

### `assets/troops.js`
- Soldiers, simplified and repacked, all by Jungle Jim (jungle_jim) · CC BY 4.0:
- "Stylized Sci- Fi Soldier (animated)" https://sketchfab.com/3d-models/stylized-sci-fi-soldier-animated-9e19e517429c4077b800273890186456
- "Rodin Sci-fi Trooper JJ-01 with Gun (animated)" https://sketchfab.com/3d-models/rodin-sci-fi-trooper-jj-01-with-gun-animated-043f4dec01dc4f41a193d83df2ac516b
- "Stylized Sci-Fi Officer with Gun (Animated)" https://sketchfab.com/3d-models/stylized-sci-fi-officer-with-gun-animated-ea2b996c62024746adb892b2faf08223

### `assets/regal.js`
- Your astronaut, simplified and re-rigged from "Tripo Astronaut" by Jungle Jim (jungle_jim) · CC BY 4.0 · https://sketchfab.com/3d-models/none-bf065335fc194bfeac12439b804f6135
- The assassins, simplified, re-rigged and given a red visor and a knife, from "Saboteur Ninja Animated" by klava88 · CC BY 4.0 · https://sketchfab.com/3d-models/none-3cbc15c178f943a1b4511b973f27a033
- Senate and throne chairs in the Capitol, simplified and recoloured from "Sci-fi Chairs x4" by Jungle Jim (jungle_jim) · CC BY 4.0 · https://sketchfab.com/models/f643bd323b6841028e7f99c180f4b7cb

### `assets/strive.js`
- Strive, resampled from "Brimstone Valley - Terrain" by artfromheath · CC BY 4.0 · https://sketchfab.com/3d-models/brimstone-valley-terrain-83ef99152ed64c5eaee56922661c08f2

