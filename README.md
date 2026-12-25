# Vuelo de estudio

Temporizador de estudio con forma de vuelo. Eliges destino y duración, te sale la tarjeta de embarque, esperas en la terminal con megafonía y estudias mientras el avión vuela. Las pausas son los tramos del vuelo.

**Plaza Airlines** es una aerolínea ficticia. Los vuelos salen siempre desde aeropuertos españoles.

## Cómo usarlo

Abre `index.html` en el navegador o la página de GitHub Pages del repositorio. Todo funciona en el propio navegador y guarda los datos en el almacenamiento local (`localStorage`). No hay servidor ni cuentas.

La megafonía habla en el idioma del aeropuerto de salida y siempre también en inglés:

| Salida | Idioma |
|---|---|
| Barcelona, Girona | catalán |
| Valencia, Alicante | valenciano |
| Palma, Ibiza, Menorca | mallorquín |
| Bilbao | euskera |
| Santiago, Vigo | gallego |
| Resto | castellano |

## Archivos

- `index.html`: la aplicación completa.
- `voz_*.mp3` y `voz_*.json`: frases de megafonía de cada idioma. Cada `.json` indica en qué bytes del `.mp3` está cada frase, así la página solo decodifica lo que va a sonar.
- `tierra_dia.jpg`, `tierra_noche.jpg`, `nubes.jpg`, `agua.png`: texturas del mapa del vuelo.

## Créditos

- Mapas: NASA Blue Marble y Black Marble.
- Castellano: Piper, voces miro (CC BY-NC-SA 4.0) y sharvard.
- Inglés: Kokoro (Apache 2.0).
- Catalán, valenciano y mallorquín: Matxa TTS del Projecte AINA (Barcelona Supercomputing Center), GPL 3.0, uso no comercial.
- Euskera: voces Antton y Maider de itzune, con datos de HiTZ (Apache 2.0, CC BY 4.0).
- Gallego: Celtia y Brais del Proxecto Nós, Universidade de Santiago de Compostela (Apache 2.0).
- Coreano (vuelos a Pionyang): SNAP Piper Korean de softguy777 en Hugging Face (Apache 2.0).
- Nubes, montañas, árboles, campos y casa de `arte/`: generados con LCM Dreamshaper v7 (licencia MIT) y retocados. El avión, el ala, los vehículos, la terminal y la torre son dibujos propios.

Uso personal, sin fines comerciales.

- Mapas: datos vectoriales de Natural Earth (dominio público).
