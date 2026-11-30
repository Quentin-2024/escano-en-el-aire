# Resultados del 29-N por provincia y Galicia (prensa del 30-nov-2026) frente al modelo y los sondeos

**Estado:** PROVISIONAL. Fuente: infografías de La Región (30-nov, citan Ministerio del Interior; escrutinio 75,8-100 %) y tablas municipales de La Voz de Galicia (99,9 %) y La Región, aportadas como fotos por el usuario. Madrid y Canarias cotejadas con Demócrata y RTVC (100 %). Las sumas provinciales cuadran con el total oficial (PP 132, PSOE 116, Vox 52, FA 10, Compromís 3, regionalistas 33, Adelante Andalucía 4). Provincias con escrutinio < 95 %: Baleares 89,3, Melilla 92,6, Ceuta 93,7, Málaga 93,8, Almería 96,6 (resto sobre 95), Cádiz 95,0, Tenerife 75,8 (RTVC 100 % confirma 3/2/1/1).
Archivos en el repositorio: `tools/resultados_29n/provincias_real.csv`, `galicia_provincias.csv`, `galicia_ciudades.csv`. Publicado: /autocritica.html.

## Definiciones
sumar = Frente Amplio + Compromís (como el panel, que incluía Compromís en Sumar). Regionalistas = ERC, Junts, Bildu, PNV, BNG, CCa y UPN-PP (Navarra: UPN-PP 2 + Bildu 1 = 3). Adelante Andalucía (4) no está modelada.

## Resultado del modelo (central v3, snapshot 23-nov) en 52 provincias
- Casillas exactas (260): central 202, anterior 199, base 204, repetir 2023 192. Error absoluto total: central 62, prev 66, base 58, 2023 74.
- Dentro de horquilla: 234/260. Provincias exactas en todo: 24/52; error ≤ 2 escaños: 50/52.
- Vox sobrestimado en 13 provincias, infraestimado en 0 (+15). PP: 8 de más y 8 de menos (neto 0). PSOE: 10 de menos, 5 de más (neto −4). Sumar+Compromís neto −6.
- Mayores fallos: Madrid (6: Vox +3, FA −2, PP −1) y Barcelona (6: PSOE +2). Melilla pasa al PSOE.
- `vuelco_pts`: las 10 provincias más «en el aire» tuvieron error medio 1,8 (resto 1,05); mitad baja 1,69 frente a 0,69.
- Central mejor que repetir 2023 en 14 provincias, igual en 29, peor en 9.

## Galicia (La Voz, 99,9 %)
| Provincia | PP | PSOE | BNG | Vox | Escaños PP/PSOE/BNG/Vox | Sondaxe 23-nov (escaños) | Modelo |
|---|---|---|---|---|---|---|---|
| A Coruña | 41,6 | 27,5 | 18,5 | 8,2 | 4/2/2/0 | 4/3/1/0 | 5/2/1/0 |
| Lugo | 49,9 | 29,8 | 11,8 | 5,6 | 3/1/0/0 | 3/1/0/0 | 3/1/0/0 |
| Ourense | 50,3 | 29,4 | 11,6 | 5,8 | 3/1/0/0 | 3/1/0/0 | 3/1/0/0 |
| Pontevedra | 39,1 | 31,8 | 17,1 | 6,9 | 3/3/1/0 | 3/3/1/0 | 4/2/1/0 |
| Galicia | 42,6 | 29,5 | 16,4 | 7,1 | 13/7/3/0 | 13/8/2/0 | 15/6/2/0 |
Sondaxe (voto Galicia 41,2/28,6/15,5/7,3): errores PP −1,4, PSOE −0,9, BNG −0,9, Vox +0,2. En Ourense el voto falló mucho (PP −5,1, PSOE −6,4, Vox +5,3) pero los escaños fueron exactos. Abstención gallega 20,39 %.
Ciudades (PP/PSdeG/BNG/Vox %): Vigo 33,1/36,8/18,5/5,9; A Coruña 39,4/29,0/19,8/7,3; Ourense 44,9/33,5/13,0/5,0; Lugo 48,4/30,7/12,7/4,9; Santiago 40,9/26,0/23,2/5,5; Pontevedra 40,0/31,5/16,6/6,8; Ferrol 37,2/33,0/16,0/8,5; Redondela 31,8/37,2/19,2/6,2.
Aviso: en las tablas municipales de La Región algunas filas tienen el nombre desplazado una fila; usar las de La Voz.

## Pendiente
Transcribir los 300+ municipios gallegos si se quiere análisis municipal completo; cotejar con ficheros definitivos de Interior.

## Datos provinciales (52)
```csv
provincia,pp,psoe,vox,fa,compromis,regionalistas,adelante_andalucia,escrutado_pct,nota
Madrid,17,10,6,5,0,0,0,100.0,Demócrata 03:12 (100 %); La Región 97.7 %
Asturias,3,3,1,0,0,0,0,98.5,
Araba/Álava,1,2,0,0,0,1,0,99.7,Bildu 1
Bizkaia,1,3,0,0,0,4,0,99.8,Bildu 2 + PNV 2
Gipuzkoa,0,2,0,0,0,4,0,99.8,Bildu 3 + PNV 1
Almería,2,2,2,0,0,0,0,96.6,
Cádiz,3,2,2,0,0,0,1,95.0,
Córdoba,3,2,1,0,0,0,0,98.4,
Granada,3,2,2,0,0,0,0,96.6,
Huelva,2,2,1,0,0,0,0,95.9,
Jaén,2,2,1,0,0,0,0,98.4,
Málaga,4,3,3,0,0,0,1,93.8,
Sevilla,4,4,2,0,0,0,2,96.0,
Ceuta,1,0,0,0,0,0,0,93.7,
Melilla,0,1,0,0,0,0,0,92.6,PSOE 49.4 % frente a PP 38.7 %
La Rioja,2,2,0,0,0,0,0,99.7,
Albacete,2,1,1,0,0,0,0,98.9,
Ciudad Real,2,2,1,0,0,0,0,99.6,
Cuenca,1,1,1,0,0,0,0,96.5,
Guadalajara,1,1,1,0,0,0,0,99.7,
Toledo,3,2,1,0,0,0,0,97.4,
A Coruña,4,2,0,0,0,2,0,100.0,BNG 2
Lugo,3,1,0,0,0,0,0,99.54,
Ourense,3,1,0,0,0,0,0,100.0,
Pontevedra,3,3,0,0,0,1,0,99.46,BNG 1
Ávila,2,1,0,0,0,0,0,99.4,
Burgos,2,2,0,0,0,0,0,98.2,
León,2,2,0,0,0,0,0,94.6,
Palencia,2,1,0,0,0,0,0,100.0,
Salamanca,2,1,1,0,0,0,0,97.2,
Segovia,2,1,0,0,0,0,0,97.5,
Soria,1,1,0,0,0,0,0,96.3,
Valladolid,2,2,1,0,0,0,0,99.7,
Zamora,2,1,0,0,0,0,0,99.0,
Huesca,2,1,0,0,0,0,0,96.2,
Teruel,1,1,1,0,0,0,0,99.4,
Zaragoza,3,2,1,1,0,0,0,99.8,
Baleares,3,2,2,1,0,0,0,89.3,FA = Aramés
Las Palmas,2,3,2,0,0,1,0,97.1,CCa 1
Santa Cruz de Tenerife,2,3,1,0,0,1,0,75.8,CCa 1; RTVC 100 % confirma 3/2/1/1
Cantabria,2,2,1,0,0,0,0,99.3,
Barcelona,6,10,3,3,0,10,0,97.7,ERC 7 + Junts 3
Girona,1,2,1,0,0,2,0,97.6,ERC 1 + Junts 1
Lleida,1,1,0,0,0,2,0,97.2,ERC 1 + Junts 1
Tarragona,1,2,1,0,0,2,0,97.9,ERC 2
Badajoz,2,2,1,0,0,0,0,98.4,
Cáceres,2,2,0,0,0,0,0,98.4,
Murcia,4,3,3,0,0,0,0,98.7,
Navarra,0,2,0,0,0,3,0,98.1,UPN-PP 2 (contado como regionalista) + Bildu 1
Alicante,5,3,3,0,1,0,0,99.4,
Castellón,2,2,1,0,0,0,0,99.7,
Valencia,6,5,3,0,2,0,0,98.2,
```
