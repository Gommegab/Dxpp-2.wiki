# Introducción
en este documento se encuentran todas las mejoras que habría que realizar al juego así como los posibles bug identificados

## Mejoras

### Menú
- en el botón sair no cierra el juego. este botón debe cerrar el juego.
- el color de la letra en reacción con el fondo de los botones cuesta verlos. sugiero cambio de color de las letras 
<img src="https://github.com/Gommegab/img/blob/main/1.PNG">

###  dentro del juego.

- las letras y el hub,no se adaptan bien la resolución de la pantalla a pesar de estar en 16:9. este ya había estos problemas en la versión anterior. y es algo que es bastante importante de arreglarlo, ya que el usuario final podría tener este error.

- Los ataques del enemigo son muy rápidas debería de haber un tiempo de espera entre ataque y otro ataque.



## bug
###  dentro del juego.


- al comienzo del nivel si nos desplazamos a la izquierda,y insistimos un poco el personaje queda atrapado, y no se puede mover
a veces la animación es la de correr o con la animación de caer.

- si en la primera plataforma elevada caes sobres el enemigo el personaje quedara atrapado entre la propia plataforma y el enemigo, y en los peores casos el enemigo consumirá toda las vidas sin poder racionar a esto.

- en algunas plataformas pequeñas el personaje se queda atascada con ellas, haciendo que el personaje no se pueda mover ni saltar  y se quede en la animación de correr o caer. este bug se producción cuando se volvía para atrás en las plataformas pequeñas.

- en algunas plataformas es complicado llegar y cuando llegas algunas veces el personaje se desliza de esta y mueres de una maneara demasiado frustrante, se debería añadir un pequeño marguen en el colader de la plataforma para que esto no pase y el usuario final no se sienta frustrado por llegar a la plataforma y resbalarse de esta

- el error del raycast afecta directamente a la jugabilidad del juego lo hace completamente injugable ya que no sabes en que momento vas a saltar y quedarte en el borde de una plataforma y no poder moverte

Solución: en este encontré el problema que lo causa es el siguiente. el raycast esta fuera de plataforma pero el collider del player esta en la plataforma. Ademas de esto el susodicho raycast no esta centrado en el collider 

![](https://github.com/Gommegab/img/blob/main/2.PNG)



##  Conclusiones

el juego, se puede completar con un poco de habilidad, los elementos del escenario funcionan correctamente, los puntos de control de indicados por los farolillos funcionan correctamente así como la meta, vidas y tiempo restante.
Lo que no funciona es el raycast del player ya que no esta centrado al collider del jugador lo cual crea una variedad de bugs considerables, lo cual nos lleva a que el juego esta completamente roto y no se puede jugar correctamente y habría que solucionar este error cuanto antes. ya que tengo la teoría de que todos los bugs que encontré los  origina la mala centralización del propio raycast. el error  que debería de ser muy sencillo de solucionar.
la impresión sobre el testeo realizado me inclina a pensar que después de que se arregle este error, el juego no debería presentar ningún bug importante.

de todas maneras se debería de realizar otro testeo cuando el problema del raycast este solucionado.

