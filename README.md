# Somalia — OpenStreetMap places and cities

The named places and the cities of **Somalia** (SO), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 26,440 places in 2 part(s) of this repository
- 10,068 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 65 transport stops and 0 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **36 cities**, **138 towns** and 9,894 smaller settlements, 10,068 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Afgooye أفجوي | city | 2.1460 | 45.1190 |
| Baardheere بااردىرآ | city | 2.3372 | 42.2849 |
| Balanbale بالانبالي | city | 5.7669 | 45.7660 |
| Baligubadle ባሊጉባድል بليغوبادلة | city | 9.0010 | 44.0001 |
| Baydhabo بيدوا | city | 3.1199 | 43.6445 |
| Beled Hawa بولاهاوا | city | 3.9276 | 41.8742 |
| Beledweyne بلد وين | city | 4.7368 | 45.2039 |
| Berbera بربرة | city | 10.4386 | 45.0134 |
| Boosaaso بوصاصو | city | 11.2785 | 49.1799 |
| Bu'aale بوأل | city | 1.2517 | 42.5761 |
| Burco برعو | city | 9.5277 | 45.5380 |
| Buurdhuubo بور ذوبو | city | 3.1690 | 42.4952 |
| Buurhakaba بورحكب | city | 2.7948 | 44.0784 |
| Caabudwaaq عابدؤاغ | city | 6.2462 | 46.2251 |
| Caynabo عينبة | city | 8.9552 | 46.4096 |
| Ceelwaaq عيل واق | city | 2.7925 | 41.0133 |
| Ceerigaabo عيرجابو | city | 10.6181 | 47.3700 |
| Daru-Salaam City | city | 2.1339 | 45.3203 |
| Dhabad ضابط | city | 6.4343 | 46.4604 |
| Doolow دولو | city | 4.1636 | 42.0764 |
| Gaalkacyo جالكعيو | city | 6.7697 | 47.4308 |
| Garbahaarey جربهاري | city | 3.3280 | 42.2199 |
| Garoowe غاروي | city | 8.4061 | 48.4832 |
| Hargeysa هرجيسا | city | 9.5617 | 44.0618 |
| Jamaame جمامة | city | 0.0722 | 42.7506 |
| Jilib جيليب | city | 0.4941 | 42.7758 |
| Jowhar جوهر | city | 2.7797 | 45.5042 |
| Kismaayo كيسمايو | city | -0.3602 | 42.5409 |
| Luuq لوق | city | 3.8005 | 42.5446 |
| Marka مركا | city | 1.7148 | 44.7699 |
| Muqdisho مقديشو | city | 2.0349 | 45.3419 |
| Oog أوغ | city | 8.9351 | 46.6206 |
| Qardho قرضو | city | 9.5070 | 49.0872 |
| Qoryooley قوريولي | city | 1.7897 | 44.5306 |
| Xudur حودور | city | 4.1237 | 43.8916 |
| بوراما Borama | city | 9.9387 | 43.1841 |
| Aawdiinle | town | 3.1715 | 43.4107 |
| Adan Yabaal | town | 3.7784 | 46.2464 |
| Afar Irdood | town | 6.9941 | 47.3752 |
| Afgoi | town | 1.9836 | 44.9881 |
| Afmadow افمادوو | town | 0.5148 | 42.0730 |
| Agabar أغابار | town | 9.9249 | 43.9189 |
| Arabsiyo عربسيو | town | 9.6815 | 43.7641 |
| Aw Dheegle | town | 1.9770 | 44.8310 |
| Baagq | town | 6.4429 | 46.8324 |
| Bacaadweyn | town | 7.1933 | 47.5260 |
| Badhaadhe بدهاذ | town | -1.0332 | 41.4963 |
| Badhan برن | town | 10.7154 | 48.3351 |
| Balcad بلعد | town | 2.3593 | 45.3879 |
| Bali Cumar | town | 8.7934 | 46.5304 |
| BALLIGA MAXAMED NUUR | town | 9.3194 | 44.8587 |
| Bangeeni | town | 0.0404 | 42.7303 |
| Bangele | town | 6.0815 | 46.3132 |
| Baraawe مدينة ﺑﺮﺍﻭة | town | 1.1128 | 44.0310 |
| Bargaal برغال | town | 11.2868 | 51.0780 |
| Berdale | town | 3.2150 | 43.1983 |
| Booco | town | 4.3310 | 45.3936 |
| Bulo Burto بولو بورتي | town | 3.8519 | 45.5651 |
| Buq Koosaar | town | 4.5113 | 44.8177 |
| Buqda بق اقبلي | town | 4.0578 | 45.2557 |
| Buraa | town | 3.1696 | 42.1408 |
| Burtinle | town | 7.6416 | 47.8310 |
| Buuhoodle بووهودل ቦሆትለ | town | 8.2322 | 46.3256 |
| Buulo | town | 4.1515 | 44.1828 |
| Buulo Mareer | town | 1.6307 | 44.5220 |
| Buulo-Jadiid | town | 3.2546 | 43.4294 |
| Buur Dhuxunle | town | 4.0540 | 43.2427 |
| Buurey | town | 3.3158 | 43.4694 |
| Cadaado | town | 6.1387 | 46.6261 |
| Cadale عضلة | town | 2.7616 | 46.3220 |
| Cag iyo Dhabar Dalool | town | 9.8684 | 47.1449 |
| Ceel Afweyn عيل أفوين | town | 9.9280 | 47.2153 |
| Ceel Barde | town | 4.8282 | 43.6599 |
| Ceel Boon | town | 3.7284 | 42.9101 |
| Ceel Buur | town | 4.6815 | 46.6234 |
| Ceel Daahir | town | 10.6263 | 49.0485 |
| Ceel Dheer | town | 3.8491 | 47.1803 |
| Ceel-Baraf | town | 3.2078 | 45.7598 |
| Cows Qurun | town | 2.2102 | 41.1507 |
| Dabaqabad | town | 8.6927 | 45.8158 |
| Dalsan | town | 6.2706 | 46.3237 |
| Dara Salaam دار السلام | town | 1.9228 | 44.7861 |
| Dhamaso | town | 3.1532 | 41.3357 |
| Dhobley | town | 0.4105 | 41.0104 |
| Dhoqoshay | town | 8.5112 | 45.7182 |
| Dhuusamareeb دوسمريب | town | 5.5356 | 46.3831 |
| Diinsoor | town | 2.4074 | 42.9766 |
| Duduble | town | 3.1483 | 45.5333 |
| El Adde | town | 3.0359 | 41.8674 |
| Faafaxdhuun | town | 2.2058 | 41.6254 |
| Farsooley | town | 2.0844 | 44.5451 |
| Ferfer | town | 5.0850 | 45.1327 |
| Gadobjiran | town | 7.5122 | 49.4140 |
| Gaduud | town | -0.0741 | 42.5719 |
| Gal-barwaaqo | town | 6.1278 | 47.6786 |
| Galdogob | town | 7.0332 | 47.0190 |
| Gambole | town | 3.0843 | 45.1810 |
| Gar Adag | town | 9.4870 | 46.8661 |
| Garas Wiine | town | 4.2625 | 43.4826 |
| Gebiley غبيلي | town | 9.7057 | 43.6251 |
| Geedweyne | town | 4.0302 | 42.2942 |
| Geriley | town | 1.7007 | 41.0239 |
| Gol-Weyn | town | 1.6583 | 44.5804 |
| Goobato | town | 4.0252 | 43.1632 |
| Guri-Ceel جوري عيل | town | 5.3084 | 45.8797 |
| Hadaaftimo | town | 10.7644 | 48.1067 |
| Halgan | town | 4.2111 | 45.5604 |
| Harardhere | town | 4.6545 | 47.8572 |
| Hobyo | town | 5.3495 | 48.5264 |
| Hoosingo هوسئنجو | town | -0.1738 | 41.2701 |
| Hurdiyo هرديو | town | 10.5633 | 51.1339 |
| Hurdiyo هرديو | town | 10.5635 | 51.1335 |
| Iskushuban | town | 10.2828 | 50.2307 |
| Jalalaqsi | town | 3.3872 | 45.5936 |
| Janaale | town | 1.8082 | 44.6957 |
| Jariiban | town | 7.2128 | 48.8499 |
| Kalabeydh كلبيض | town | 9.6798 | 43.4782 |
| Kurtunwaarey | town | 1.6105 | 44.3324 |
| Laascaanood لاس عانود | town | 8.4743 | 47.3552 |
| Laasqoray لاسقرى | town | 11.1603 | 48.1949 |
| Labagale | town | 6.2332 | 46.4437 |
| Lughaya لوغايا | town | 10.6855 | 43.9433 |
| Mahadaay | town | 2.9737 | 45.5350 |
| Mandera | town | 3.9364 | 41.8580 |
| Matabaan متبان | town | 5.2003 | 45.5255 |
| Maxaas | town | 4.3910 | 46.0889 |
| Maydh ميط | town | 11.0042 | 47.1097 |
| Mcheruale | town | 0.2497 | 42.7797 |
| Meykaarebay | town | 3.4484 | 42.2687 |
| Miir-Taqwo | town | 3.1060 | 45.8524 |
| Moqokori | town | 4.0617 | 46.1344 |
| Mubaarak مبارك | town | 1.9173 | 44.7732 |
| Mudul-Braawe | town | 1.1473 | 44.0038 |
| Mukayle | town | 3.8190 | 45.2223 |
| Qandala كاندالة | town | 11.4719 | 49.8734 |
| Qansax Dheere | town | 2.8712 | 43.0043 |
| Qorilugud | town | 8.5538 | 46.2274 |
| Qoryale | town | 9.0724 | 45.9684 |
| Qoryale قرياله | town | 9.0706 | 45.9693 |
| Qudbiga | town | 8.9300 | 46.1638 |
| Qudbiga | town | 8.9300 | 46.1635 |
| Rab Dhuure | town | 4.3453 | 43.1635 |
| Reys Qode | town | 3.3636 | 42.3512 |
| Saakow سااكوو | town | 1.6404 | 42.4530 |
| Saaxo | town | 6.7729 | 46.7969 |
| Sablaale | town | 1.2494 | 43.8045 |
| Samaysa Dheer | town | 9.8626 | 49.0903 |
| Sarmaan-Dheer | town | 3.2824 | 43.3535 |
| Saylac زيلع | town | 11.3535 | 43.4747 |
| Shalaambood | town | 1.7065 | 44.6946 |
| Sheikh شيخ | town | 9.9319 | 45.1924 |
| Taleex تلأ ح | town | 9.1461 | 48.4219 |
| Tayeeglow | town | 4.0138 | 44.5121 |
| Tulo Barwaqo | town | 3.5019 | 42.1547 |
| Uffurow | town | 2.7622 | 42.8868 |
| Waaciye | town | 10.0120 | 49.0432 |
| Waajid وااجيد | town | 3.8093 | 43.2471 |
| Waberi | town | 4.5530 | 43.0454 |
| Wabxo | town | 4.5135 | 46.2841 |
| Wadaamagoo | town | 8.9245 | 46.2675 |
| Wajaale وجاله | town | 9.6008 | 43.3363 |
| Wanlaweyn ونلوين | town | 2.6193 | 44.8936 |
| Warshiikh وأرشيخ | town | 2.2983 | 45.7985 |
| Xaafuun حافون‎ | town | 10.4167 | 51.2756 |
| Xarfo | town | 7.3492 | 47.6215 |
| Xeraale | town | 6.0221 | 45.9620 |
| Xidda | town | 9.9561 | 49.0538 |
| Xiis حيس | town | 10.8963 | 46.9193 |
| Xin galool | town | 9.7528 | 48.3083 |
| Xudun | town | 9.1548 | 47.4783 |
| Yeed | town | 4.5384 | 43.0250 |
| Yiroowe | town | 9.4338 | 45.6748 |
| باكي Baki | town | 10.0073 | 43.3633 |
| عودوين Oodweyne | town | 9.4070 | 45.0636 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
