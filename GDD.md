# GDD Bandúa


## Introdución  
  
Bandúa é un xogo de plataformas en 2D, con estética retro  
  
   
## Background  
  
Bandua foi un dos principais deuses dos galaicos e lusitanos, considerado o deus da guerra.  
Estes deuses caracterízanse por usar a "maxia dos lazos", pola cal ataba os seus inimigos ou vinculaban maxicamente os seus seguidores.  

   
## Descrición  
  
Poñerémonos na pel de Bandúa, a deusa da guerra, durante a súa viaxe en busca dos lazos sagrados que lle foron roubados. Avanza a través dos distintos niveles antes de que sexa tarde.  
  
   
## Características clave  
  
- Poñerémonos na pel de Bandúa, a deusa da guerra, durante a súa viaxe en busca dos lazos sagrados que lle foron roubados  
- paseado na rapidede de chegar a meta  
- Xogo con estetica retro  
  

## Xénero
- Plataformas en 2D  
  
   
## Apartado audiovisual  

### Concepto e influencias

Pretendeuse, dende a concepción do xogo, que mantivese unha estética _retro_, do estilo de xogos _metroidvania_, polo que a decisión máis clara foi a de **utilizar _assets_ do estilo _pixel art_ tanto para o entorno como para as personaxes**. 
Por outra banda, pretendeuse tamén, debido á temática, manter unha **ambientación escura e natural**, polo que se utilizou unha paleta cuxo **tono primario é o verde escuro, e o tono de contraste é o seu complementario, o rosa**, para elementos de menú e énfase.

![Paleta de cores](https://we.riseup.net/assets/866918/AdobeColor-color+theme+Captura+de+pantalla+de+2023-03-28+22-25-15.jpeg)

### Elementos gráficos
#### Fondo e escenario
Para o escenario e o fondo de xogo utilízase o paquete de _assets_ creado por _v3x3d_, [_Deep Night_](https://v3x3d.itch.io/deep-night), que se alinea perfectamente cos requerimentos mencionados no anterior apartado. Impleméntase do seguinte xeito: 
- Créase un _tileset_ composto por estes gráficos para facer o escenario xogable e os elementos de fondo de primeiro plano e _foreground_. O escenario vaise ampliando progresivamente según os requerimentos de nivel.
- Por outra banda, créase tamén, a través do _tileset_ mencionado anteriormente, un fondo de noite estrelada, por capas, ao que se lle implementa un sistema _parallax_ e de avance infinito para que se poida utilizar ao longo de todo o percorrido.
- En canto á iluminación, mantése unha luz lixeiramente baixa e márcanse puntos de iluminación (coincidentes co punto de _checkpoint_) regulares para mellorar a ambientación, así como outro punto de iluminación final para marcar o _tótem_ que define a meta.

#### Personaxes

Mantendo a estética escura previamente mencionada, acorde coa temática do xogo, **decidimos que a protagonista teña características de druída, e, acordes á mitoloxía, a o inimigo sexa un esqueleto que lembra á morte**. 
Os _assets_ escollidos para esto son os creados por _luizmelo_ ([_Huntress_](https://luizmelo.itch.io/huntress)) e _darkpixel-kronovi_ ([_undead executioner_](https://darkpixel-kronovi.itch.io/undead-executioner)) respectivamente
Á protagonista engádeselle, ademáis, un _shade_ que simula un desvanecemento cando se supera o nivel, no mesmo tono vermello que estructura a linguaxe gráfica do xogo.

### Menú

Para o menú escollemos unha imaxe dentro do pack de fondos creado por [_royal-naym_](https://royal-naym.itch.io/dark-nights-wallpaper-pack) cuxa estética e temática resulta suficientemente adecuada. Enriba deste fondo engadimos filtros de cor verde, así como o título do xogo no rosa complementario e as opcións de menú, todo isto con _TextMeshPro_ e a tipografía [_Super Mario Bros.2_](https://www.dafont.com/es/super-mario-bros-2.font?text=00%3A15)

  


### Audio  

Os arquivos de audio están gardados na carpeta Assets/Sounds en formato .mp3 do proxecto en Unity. 

Distínguense dúas subcarpetas: 

- Music  
- Effects  
  
#### Música  
    
Os arquivos de audio da banda sonora de Bandúa están gardados na carpeta Assets/Sounds/Music do proxecto de Unity en formato .mp3
  
**Artista**

Para crear o ambiente apropiado a estética do xogo elexíuse un precioso tema de [C418](https://c418.bandcamp.com/), bastante longo, 9:12 minutos, para as primeiras fases do videoxogo, que nos sitúa no Inframundo onde Bandúa debe manterse relaxada pero alerta na súa tarefa. 

O tema é [Sleepless](https://commons.m.wikimedia.org/wiki/File:C418_-_circle_-_01_sleepless.flac), o primeiro clip do álbum [Circle](https://c418.bandcamp.com/album/circle) 

<!-- ![Circle](https://f4.bcbits.com/img/a4252844704_16.jpg) -->
   
  
**Licencia**  
  
![CC BY 3.0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/by.svg)   

O tema orixinal está publicado en formato flac con licencia [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/deed.es) en [WikiMedia Commons](https://commons.m.wikimedia.org/wiki/File:C418_-_circle_-_01_sleepless.flac)
  
   
**Software**

Para a edición de audio utilizouse o software gratuito [Audacity](https://audacity.es/). 

O tema principal foi separado en 4 cortes formateados a .mp3, apropiados para os ambientes do Menú Inicio/Pausa e 3 esceas:

- intro.mp3
- scene_1.mp3
- scene_2.mp3
- scene_3.mp3


Utilizóuse o software de [**_Demucs_**](https://github.com/facebookresearch/demucs), para separar o tema orixinal en 4 pistas:

- bass.wav
- keyboards.wav
- persussion.wav
- tweeter.wav

_TODO_ ca idea de crear diferentes efectos de son en próximas versións.
  

**Metadatos**
  
Tamén se utiliza _Audacity_ para etiquetar os metadados dos clips de audio ca información dos artistas orixinais e a licencia correspondente.  

Pódese comprobar, p.ex., ca ferramente online [Tag mp3](https://tagmp3.net/es). Sentídevos libres de notificar calquera falla ao respecto.  

  
##### Banda sonora de Bandúa  
  
**Menú principal:** [intro.mp3](https://github.com/Gommegab/Dxpp-2/Assets/Sounds/Music/Intro.mp3)   
  
Melodía de violíns en bucle extraída do inicio da canción orixinal, antes da primeira entrada en bass.   
   
Aporta o gusanillo e tensión da aventura a comezar aínda que máis relaxada, e invita a comezar a partida.   

**Xogo:** [scene_1_amplidada.mp3](https://github.com/Gommegab/Dxpp-2/blob/feature/18-Agregar-efectos-audio/Assets/Sounds/Music/scene_1_ampliada.mp3)

Fusión da scene_1.mp3 cos primeiros segundos da segunda con unha edición en _fade out_ ate completar os 100 segundos da fase. 
  
Aquí estamos totalmente sumerxidos on Inframnundo, cunha tensión sempre presente mais ecos in crescendo e descrecento dos perigos que nos rodean pero que nunca nos distraen da nosa tarefa.  
  

#### Efectos  

Os _Sound Effects_ de Bandúa están gardados na carpeta Assets/Sounds/Effects do proxecto de Unity en formato .mp3
      
Tódolos arquivos de Assets/Sounds/Effects están meta-etiquetados con _Audacity_
  

***

      
**Victoria** [forrest.mp3](https://github.com/Gommegab/Dxpp-2/Assets/Sounds/Effects/forrest.mp3)
    
> Breve e alegre sintonía de recompensa por completar o nivel.

@origin: [forest8888](https://pixabay.com/es/sound-effects/forest8888-38916/)

@author: [Pixabay-1](https://pixabay.com/es/users/pixabay-1)

@license: [Royalty-free by Pixabay](https://pixabay.com/es/service/license-summary)
    

***

      
**Enemy attack** [axe-slash.mp3](https://github.com/Gommegab/Dxpp-2/Assets/Sounds/Effects/axe-slash.mp3)  

> Efecto de son da gadaña atacando.  

@origin: [Axe Slash 1](https://pixabay.com/es/sound-effects/axe-slash-1-106748/)

@author: [Pixabay-1](https://pixabay.com/es/users/pixabay-1)

@license: [Royalty-free by Pixabay](https://pixabay.com/es/service/license-summary)


***


**Enemy dying** [piano-castanets.mp3](https://github.com/Gommegab/Dxpp-2/Assets/Sounds/Effects/piano-castanets.mp3)  
      
> Intrigante efecto cando botamos un inimigo fora da plataforma e queda suspendido no foso un resquicio de maldade inocua.  

@origin: [piano castanets](https://pixabay.com/es/sound-effects/piano-castanets-43044)

@author: [Pixabay-1](https://pixabay.com/es/users/pixabay-1)

@license: [Royalty-free by Pixabay](https://pixabay.com/es/service/license-summary)

  
***


**TimeUp is comming** [countdownSound.mp3](https://github.com/Gommegab/Dxpp-2/Assets/Sounds/Effects/countdownSound.mp3)

> 3 campanadas, sincronizadas ca GUI do xogo, de aviso de que vai rematando o tempo para chegar á meta. Están extraídas da banda sonora polo que resultan moi útiles e non nos distraen senon que nos instan a ese último sprint de +/- 10 segundos.
     
@origin: [WikiMedia Commons > C418 > Circle > Sleepless](https://commons.m.wikimedia.org/wiki/File:C418_-_circle_-_01_sleepless.flac)  

@author: [C418](https://c418.bandcamp.com/)  

@license [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/deed.es) 


***
   
    
**Perder un corazón** [heart-boom.mp3](https://github.com/Gommegab/Dxpp-2/Assets/Sounds/Effects/heart-boom.mp3)  

> Sístole e diástole dun corazonziño perdido. 

@origin: [Heartbeat loop](https://pixabay.com/es/sound-effects/heartbeat-loop-96879/)

@author: [Pixabay-1](https://pixabay.com/es/users/pixabay-1)

@license: [Royalty-free by Pixabay](https://pixabay.com/es/service/license-summary)


***


**Ups!** [woosh.mp3](https://github.com/Gommegab/Dxpp-2/Assets/Sounds/Effects/woosh.mp3)
  
> Efecto de aire teletransportando a Bandúa ao punto de reanudación tras caer nun foso. 
   
@origin: [Whoosh](https://pixabay.com/es/sound-effects/whoosh-6316/)

@author: [Pixabay-1](https://pixabay.com/es/users/pixabay-1)

@license: [Royalty-free by Pixabay](https://pixabay.com/es/service/license-summary)


***


**Caída de Bandúa** [fall-to-ground.mp3](https://github.com/Gommegab/Dxpp-2/Assets/Sounds/Effects/fall-to-ground.mp3)  
   
> Efecto de caída contra o chan sincronizada ca animación de morte de Bandúa.  

@origin: 51.wav by [99 Sound Effects](https://99sounds.org/free-sound-effects)

@author: [99 Sounds](https://99sounds.org)

@license: [Royalty-free by 99 Sounds](https://99sounds.org/license)
   

***


**Game Over** [heart-beating.mp3](https://github.com/Gommegab/Dxpp-2/Assets/Sounds/Effects/heart-beating.mp3)

> Os dous derradeiros pulsos do corazón de Bandúa en _fade out_ e, despois ... o silencio.

@origin: [Heart Beating 128bpm](https://pixabay.com/es/sound-effects/heart-beating-128bpm-38384/)

@author: [Pixabay-1](https://pixabay.com/es/users/pixabay-1)

@license: [Royalty-free by Pixabay](https://pixabay.com/es/service/license-summary)




