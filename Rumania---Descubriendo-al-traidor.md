# Rumania - Descubriendo al traidor

> Hemos descubierto a un traidor en la organización que se dedica a enviar información sobre las pruebas del reto por correo a sus amiguitos los "juakers". No sabemos quién es (todavía) pero sabemos que utiliza ordenadores indistintamente para enviar las banderas de las pruebas. Lo único que sabemos seguro es que la empresa de correo está en la calle Chile. ¿Puedes ayudarnos con la contraseña de la cuenta de correo que utiliza el traidor para comprobar si ha enviado las soluciones a sus amigos?

El fichero que nos dan es, aparentemente, una imagen de memoria de un Windows que tocará analizar con `volatility`.

Lamentablemente, no soy capaz de abrir el fichero. Pruebo con varios perfiles, con distintas versiones de volatility, lo pruebo en Linux, en Mac y en Windows... nada :( 

Pero bueno, no hay que darse por vencido por tan poca cosa. Basta con recurrir a mi herramienta forense favorita: `strings`. ¿Cómo? ¿`strings` sobre un volcado de 4GB? Pues sí, cosas peores se han visto :D 

A fin de cuentas, es una tarea sencilla, ya que menciona a _"una empresa de la calle Chile"_. Resulta que esa empresa ofrece un servicio de correo que permite el login vía webmail por un dominio común, [https://serviciodecorreo.es/](https://serviciodecorreo.es/). Vamos a ver si hay suerte:

    root@kali:~/ctf/RO# strings Windows10x64.vmem|grep -i --color -P3 serviciodecorreo.es

Pues sí:

![](https://i.imgur.com/mqn0FRt.png)

Aparentemente el traidor ha usado el navegador para consultar el correo y no ha tomado precauciones para evitar que le capturen una imagen de memoria. Mal asunto... Basta con echar un vistazo al HTML del webmail para hacernos una idea de qué buscar; por ejemplo, el login

    <div id="company-name">Webmail</div><img id="login-branding" src="https://serviciodecorreo.es/images/serviciodecorreo.es_dark.png" alt=""><form name="form" method="post" action="./?_task=login">
    [...]
    <input name="_pass" id="rcmloginpwd" required="required" size="40" autocapitalize="off" type="password">
    [...]
    </form>

Con un poco de suerte encontraremos las cadenas buscadas. Vamos a ver... ¡premio!

![](https://i.imgur.com/3mzaXLH.png)