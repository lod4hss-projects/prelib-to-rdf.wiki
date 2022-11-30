# Tâches annexes

## Modifications de la base de données

- prelib_paraitdans.annne_parution est un VARCHAR au lieu d'être un INT comme prelib_paraitdans.jour_parution et prelib_paraitdans.mois_parution

## Saisie dans PRELIB des PPN manquants

Au 25 janvier 2022, sur PRELIB, 1033 personnes sur 2467 (42%) ont été alignées avec IdRef (le PPN a été saisi). Par contre, 1979 (80%) ont été alignées avec Wikidata où les PPN ont parfois été saisis. Un script en Python a été écrit pour comparer les PPN des personnes saisis dans PRELIB et les PPN des notices équivalentes saisis dans Wikidata. 149 notices de personnes PRELIB alignées avec Wikidata (les notices PRELIB non-alignées avec Wikidata n'ont pas été traitées mais certaines d'entre elles n'ont certainement pas encore de PPN) n'ont soit pas de PPN, soit un PPN différent de celui saisi dans Wikidata (voir le résultat de la comparaison du script Python ci-dessous). Chaque proposition de Wikidata doit être étudiée car Wikidata n'est pas exempt d'erreurs.

```
≠ 050570722 (P269 sur Wikidata) vs. 223945242 (idref sur PRELIB) for PRELIB ID 378 
Retenu sur PRELIB le PPN Wikidata	  
≠ 18142679X (P269 sur Wikidata) vs. 129032395 (idref sur PRELIB) for PRELIB ID 379 
Les deux notices sont liées. Envoyé à IdRef une suggestion de fusion des notices mais demande jugée non pertinente
≠ 085917826 (P269 sur Wikidata) vs. 219815275 (idref sur PRELIB) for PRELIB ID 382	
Corrigé le PPN erroné sur Wikidata  
≠ 026826372 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 668	
Ajout sur PRELIB du PPN Wikidata  
≠ 081900988 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 670	
Ajout sur PRELIB du PPN Wikidata  
≠ 151302855 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 681	  
Ajout sur PRELIB du PPN Wikidata
≠ 084005858 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 686	
Ajout sur PRELIB du PPN Wikidata  
≠ 132787490 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 774	
Ajout sur PRELIB du PPN Wikidata  
≠ 026972468 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 803	
Ajout sur PRELIB du PPN Wikidata    
≠ 067051545 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 838	 
Ajout sur PRELIB du PPN Wikidata 
≠ 175337950 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 842	
Ajout sur PRELIB du PPN Wikidata   
≠ 026870452 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 885	 
Ajout sur PRELIB du PPN Wikidata   
≠ 120155826 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 1068	 
Jules Falher ou Le Falher, voir https://portailcrbc.univ-brest.fr/cgi-bin/koha/opac-detail.pl?biblionumber=20764
≠ 13638918X (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 1173	
Ajout sur PRELIB du PPN Wikidata  
≠ 032561830 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 1179	  
Ajout sur PRELIB du PPN Wikidata
≠ 028825276 (P269 sur Wikidata) vs. 026688964 (idref sur PRELIB) for PRELIB ID 1221	
Les deux notices sont liées. Retenu le PPN de Wikidata.  
≠ 17257255X (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 1272	  
≠ 197935052 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 1371	  
≠ 170965090 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 1392	  
≠ 133559432 (P269 sur Wikidata) vs. 125444095 (idref sur PRELIB) for PRELIB ID 1510	  
≠ 182448797 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 1778	  
≠ 167807609 (P269 sur Wikidata) vs. 142883328 (idref sur PRELIB) for PRELIB ID 1788	  
≠ 030388619 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 1803	  
≠ 026909545 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 1835	  
≠ 026971704 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 1851	  
≠ 027119394 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 1852	  
≠ 032583990 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2152	  
≠ 032699360 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 1946	  
≠ 026796759 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 1970	  
≠ 028304403 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 1978	  
≠ 027179990 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 1981	  
≠ 08192061X (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 1988	  
≠ 164334904 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2122	  
≠ 026761718 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 1996	  
≠ 027111210 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 1998	  
≠ 057136424 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2015	  
≠ 026919621 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2027	  
≠ 028488377 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2028	  
≠ 119157276 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2033	  
≠ 026999234 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2039	  
≠ 027024687 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2045	  
≠ 027198626 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2051	  
≠ 026874350 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2052	  
≠ 035341939 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2053	  
≠ 027077470 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2059	  
≠ 137974698 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2068	  
≠ 130595543 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2077	  
≠ 028803191 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2078	  
≠ 028521560 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2081	  
≠ 026779919 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2082	  
≠ 026875004 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2083	  
≠ 150493681 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2084	  
≠ 026698897 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2087	  
≠ 026963442 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2088	  
≠ 030062489 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2089	  
≠ 035464151 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2090	  
≠ 026736535 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2097	  
≠ 026830922 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2099	  
≠ 086905635 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2101	  
≠ 026860333 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2102	  
≠ 026978903 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2130	  
≠ 069061718 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2134	  
≠ 027010643 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2153	  
≠ 086454617 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2156	  
≠ 027054829 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2157	  
≠ 031351859 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2158	  
≠ 092637744 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2160	  
≠ 083254668 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2165	  
≠ 033645221 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2166	  
≠ 027048675 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2167	  
≠ 027140954 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2170	  
≠ 097871621 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2171	  
≠ 026857650 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2177	  
≠ 02678646X (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2178	  
≠ 027057763 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2179	  
≠ 026805855 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2199	  
≠ 026934787 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2200	  
≠ 029592445 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2202	  
≠ 095251367 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2203	  
≠ 055837115 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2215	  
≠ 027001679 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2217	  
≠ 067128211 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2218	  
≠ 026869810 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2219	  
≠ 099131811 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2220	  
≠ 033801932 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2225	  
≠ 033455279 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2233	  
≠ 148230687 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2243	  
≠ 112124844 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2270	  
≠ 05014300X (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2276	  
≠ 027101800 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2282	  
≠ 150904878 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2284	  
≠ 029597897 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2287	  
≠ 026919877 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2290	  
≠ 03018441X (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2293	  
≠ 033203008 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2297	  
≠ 031073778 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2298	  
≠ 035023554 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2299	  
≠ 050259520 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2300	  
≠ 050153714 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2302	  
≠ 099131811 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2303	  
≠ 026929376 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2304	  
≠ 050574914 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2305	  
≠ 030394732 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2307	  
≠ 085819565 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2308	  
≠ 02671602X (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2312	  
≠ 026977362 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2313	  
≠ 113619146 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2314	  
≠ 079962513 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2315	  
≠ 090436911 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2316	  
≠ 02958051X (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2329	  
≠ 033300941 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2331	  
≠ 026886359 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2332	  
≠ 029457564 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2334	  
≠ 033272719 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2336	  
≠ 179009966 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2337	  
≠ 057017441 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2348	  
≠ 030419433 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2353	  
≠ 027053210 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2358	  
≠ 069815453 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2363	  
≠ 027091929 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2364	  
≠ 032612117 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2369	  
≠ 027183742 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2378	  
≠ 027145468 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2379	  
≠ 026669854 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2380	  
≠ 086056956 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2381	  
≠ 027446506 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2382	  
≠ 10646888X (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2383	  
≠ 027397106 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2384	  
≠ 027151042 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2385	  
≠ 026691671 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2386	  
≠ 028479653 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2387	  
≠ 026825392 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2391	  
≠ 026800268 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2393	  
≠ 127365818 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2413	  
≠ 027094332 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2428	  
≠ 026960109 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2435	  
≠ 027104397 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2436	  
≠ 027156397 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2437	  
≠ 026794306 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2459	  
≠ 026901811 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2489	  
≠ 080512259 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2490	  
≠ 026884410 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2493	  
≠ 034626182 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2497	  
≠ 027080471 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2498	  
≠ 027151468 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2499	  
≠ 084137401 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2506	  
≠ 027005194 (P269 sur Wikidata) vs. 074573306 (idref sur PRELIB) for PRELIB ID 2537	  
≠ 2575 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2575	  
≠ 074165917 (P269 sur Wikidata) vs. None (idref sur PRELIB) for PRELIB ID 2584	  
Comparaison terminée : 149 différences détectées
```