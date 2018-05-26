# Brasil - El código sin sentido
> En una investigación de un phishing a Yahoo hemos encontrado un fichero de texto que contiene unos IDs y un código aparentemente sin sentido. ¿Podrías encontrar la flag que oculta? La flag debería ser la contraseña que se obtuvo mediante el phishing a la cuenta de Yahoo.

Para este reto tenemos un fichero `logins.txt` con este contenido:

    id1 6eX9863kTXTLCB26
    id2 PP7UfJdPkIGwPQGy
    id3 HgnKU6eW9GvW4wCw
    id4 2M6G3Um3YQxTJpMw
     
    9999996966666999969999999966999699996696696966666996996666996699999696999699999969966666669969699969969699999996969996969996969699666966996666696666699996969696996669969999999666996669699966996666666666969999996669966996699969666999699966999996969696996999696966999966969669669696966966666699969999969996999996969699969666699966696966669966696696969999696696699966969996966966966696966699696966669696696969696666696999969999966666666966669996666666669999999696969696969999999966666966996996996966666996999696969666696696999699699969666999699969699969969996969696966666969996996666696699666969696666699999999696669696669999999

Después de darle un montón de vueltas al churro de seises y nueves veo que son 625, es decir, 25 al cuadrado. Esto me lleva a partir la cadena y dejarla así:

    root@kali:~/ctf/BR# cat 25x25
    9999996966666999969999999
    9669996999966966969666669
    9699666699669999969699969
    9999969966666669969699969
    9696999999969699969699969
    6969966696699666669666669
    9996969696996669969999999
    6669966696999669966666666
    6696999999666996699669996
    9666999699966999996969696
    9969996969669999669696696
    6969696696666669996999996
    9996999996969699969666699
    9666969666699666966969699
    9969669669996696999696696
    6966696966699696966669696
    6969696966666969999699999
    6666666696666999666666666
    9999999696969696969999999
    9666669669969969969666669
    9699969696966669669699969
    9699969666999699969699969
    9699969696969666669699969
    9666669669966696969666669
    9999999696669696669999999

La verdad es que esto me dejaba bastante cerca de la solución, pero no me daba cuenta. Intenté un montón de transformaciones (base 64 y otras codificaciones, cambiar por unos y ceros, por ceros y unos...) sin éxito. ¿Y qué tenían que ver los ids que preceden a la cadena larga? La verdad es que líneas de 25 caracteres no me decían mucho, pero la pista apuntaba a que los tiros iban por ahí.

Estuve un buen rato dándole vueltas, pero no se me ocurría ya nada. En estos casos lo mejor es irse a dormir, con la esperanza de que, por la mañana, las cosas se vean más claras. Y así fue. Mientras me tomaba un té para desayunar se me ocurrió.. ¿qué tiene 25x25? ¡Un QR!

Así que, en lugar de ceros y unos, se trataba de convertir la cadena en "blancos y negros". Una cosa así:

    cat 25x25 |tr 9 "█"|tr 6 " "

que daría este resultado:

    root@kali:~/ctf/BR# cat qr |awk '{printf "    "; print}'
    ██████ █     ████ ███████
    █  ███ ████  █  █ █     █
    █ ██    ██  █████ █ ███ █
    █████ ██       ██ █ ███ █
    █ █ ███████ █ ███ █ ███ █
     █ ██   █  ██     █     █
    ███ █ █ █ ██   ██ ███████
       ██   █ ███  ██
      █ ██████   ██  ██  ███
    █   ███ ███  █████ █ █ █
    ██ ███ █ █  ████  █ █  █
     █ █ █  █      ███ █████
    ███ █████ █ █ ███ █    ██
    █   █ █    ██   █  █ █ ██
    ██ █  █  ███  █ ███ █  █
     █   █ █   ██ █ █    █ █
     █ █ █ █     █ ████ █████
            █    ███
    ███████ █ █ █ █ █ ███████
    █     █  ██ ██ ██ █     █
    █ ███ █ █ █    █  █ ███ █
    █ ███ █   ███ ███ █ ███ █
    █ ███ █ █ █ █     █ ███ █
    █     █  ██   █ █ █     █
    ███████ █   █ █   ███████

Contra todo pronóstico, apunto la cámara del móvil a ese engrendro y me da un resultado: `xploitz.net` ¿Cómo? ¿Vamos a _hackear un Facebook en menos de cinco minutos_? :D Afortunadamente no hace falta, ahora es cuando entran en juegos los id's del principio. Se trata de ir probando en la magnífica web encontrada hasta que encontramos las credenciales buscadas:

![](https://i.imgur.com/SOH0VrL.png)
