# Implementación del juego 0.01
## indrodución
Juego de plataformas 2d el objetivo del juego sera llegar a la meta antes que se acabe el tiempo
___
## Implementación

+ GameManager
  - sera el encargado de controlar el tiempo de juego y si se queda sin tiempo sera el encargado de sacar la pantalla de GameOver.
+ Player
  - tiene el movimiento del jugador en los ejes X y Z así como la velocidad en la que se mueve y la fuerza del salto.
+ CamFollow
  - se encargara de seguir al gameobject del player a través del nivel.
+ Finish
  - contiene un trigger que si el jugador atraviesa mandara un true al GameManager para indicar que ha llegado a la meta.
```mermaid
---
title: DXpp-2
---
classDiagram
    GameManager <|--|> Player : instance
 
    GameManager <|--|> Finish : instance
    class GameManager{
        GameManager instance
        float timeRemaining
        float positionDeadByFall
        float gameDuration
        bool gameOver
        bool stageOver
        ConvertSecondsToMinutesAndSeconds()
        GameEnd()
        StageEnd()
        SetGameOver()
    }
    class CamFollow{
        GameObject player
        GameObject gameOverSprite
        float endXposition
        float initialXposition
        GameObjectPosition()

    }
    class Finish{
        OnTriggerEnter2D()
    }
    class  Player{
        float speed 
        float jumpForce;
        float horizontal;
        Vector2 velocity;
        Rigidbody2D rb;
        Animator animator;
        Jump()
        IsGrounded()
    }

  

```

___
## Diseño
para esta primera versión  el escenario sera una plataforma de 20 unidades y cada diez un hueco. y al final la meta.
## GUI
en la parte arriba a la derecha saldrá el tiempo restante para llegar a la meta

# Implementación del juego 0.02
## indrodución
Juego de plataformas 2d el objetivo del juego sera llegar a la meta antes que se acabe el tiempo.
Se incorpora un enemigo que se mueve patrullando una zona
___
## Implementación

+ GameManager
  - sera el encargado de controlar el tiempo de juego y si se queda sin tiempo sera el encargado de sacar la pantalla de GameOver.
  - Controla si el player a muerto y si es así sacara la pantalla de GameOver.
+ Player
  - tiene el movimiento del jugador en los ejes X y Z así como la velocidad en la que se mueve y la fuerza del salto.
  - Se incorpora un ataque para matar al enemigo así y se calcula si el jugador muere o cae al vació manda al GameManager que saque el GameOver.
+ CamFollow
  - se encargara de seguir al gameobject del player a través del nivel.
+ Finish
  - contiene un trigger que si el jugador atraviesa mandara un true al GameManager para indicar que ha llegado a la meta.

___
## Diseño del nivel
para esta primera versión  el escenario sera una plataforma de 20 unidades y cada diez un hueco. y al final la meta.
Se añade un enemigo en el mata el cual patrulla una zona.

## GUI
en la parte arriba a la derecha saldrá el tiempo restante para llegar a la meta y el vida.