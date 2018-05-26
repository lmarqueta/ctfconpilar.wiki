# Australia (Está en el ONE R3, pero no sabemos el qué)

> Hemos conseguido hacernos con un prototipo de PCB de la competencia: un Arduino ONE R3, pero no funciona. ¿Serás capaz de hacer funcionar al dispositivo y descubrir qué oculta?

Para este reto se propone un circuito con una placa Arduino. Se supone que hay "algo" que no funciona y, una vez resuelto, nos llevará al flag. Casualmente tenía una placa a mano y podía montar el circuito, pero el reto enlaza a un simulador muy completo, que no conocía, y que hace innecesario el montaje.

A primera vista es suficiente recolocar algún cable y cambiar algunas resistencias por otras de 220Ω. Enseguida están todos los LEDs funcionando a la par. El montaje corregido queda así:

![](https://i.imgur.com/nhE2ZHR.png)

Los LEDs parpadean con una cadencia que sugiere que se trata de código morse. Como no se me da muy bien, ajusto un poco los temporizadores para verlo más claro. Hay cuatro temporizadores:

* Duración del "punto"
* Duración de la "raya"
* Duración de la pausa entre letras
* Duración de la pausa entre palabras

En el código están representados con variables que llevan un poco a engaño:

    int presion1 = 400;
    int presion2 = 400;
    int presion3 = 1000;
    int presion4 = 2000;

Los exagero un poco para verlo más claro y poder anotar y "traducir" el código (que ya no tengo ninguna duda, como puedo confirmar con la pista, de que es morse).

Tenemos algo así:

    .-. ...--- -- --- .-.. .-

Como no tengo ni idea de Morse, me voy a [https://morsecode.scphillips.com/translator.html](https://morsecode.scphillips.com/translator.html) y me llevo una desagradable sorpresa:

![](https://i.imgur.com/L46AFAB.png)

Por más vueltas que le doy -incluso "transcribiendo" el Morse directamente desde el código, eso es lo que hay. Y, efectivamente, `...---` no significa nada :( 

La verdad es que me cuesta unos cuantos intentos de _ensayo y error_ hasta que doy con ello. Hay un pequeño _error_ en el código, una raya de más... Así que cambiamos esto:

    int temperatura_leds2[] = {presion2, presion1, presion2, presion1, presion2, presion1, presion3, presion1, presion3, presion1, presion3, presion4};

Por esto:

    int temperatura_leds2[] = {presion2, presion1, presion2, presion1, presion2, presion1, presion3, presion1, presion3, presion4};

Y tenemos este resultado:

    .-. ...-- -- --- .-.. .-

Ahora sí:

![R3 mola](https://i.imgur.com/vr7lDNf.png)

Y es que, efectivamente, el Arduino UNO R3 mola mucho :)