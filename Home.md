# CTF CONPilar 2018 writeups

No soy mucho de CTF's pero el de CONPilar me enganchó por distintas razones. Entre ellas, que pensaba ir a la CON y no pude en el último momento, así que fue una forma de estar presente en cierta forma...

Al final me dio rabia no poder dedicar un rato a los retos que me faltaban, pero me fue imposible sacar tiempo. Dejo aquí el _writeup_ de alguno de los retos que me pareció más interesante

## Alemania - Antiguo pendrive infectado

> Hemos encontrado un pendrive en un cajón que puede contener información útil, pero estuvo conectado a un viejo ordenador de un usuario que descargaba muchas cosas de Softonic. No nos atrevemos a conectarlo, pero sabemos que contiene información.

Se nos proporciona un fichero pendrive.rar que contiene una supuesta imagen de un pendrive. Pues habrá que echar un ojo...:

    # unrar e pendrive.rar
    [....]
    Extracting  pendrive.img
    All OK
    # mount -o loop,offset=159744 -t auto pendrive.img /mnt
    # cd /mnt
    # ls
    'Nueva carpeta'              'Nueva carpeta - copia (6)'   earthquake.com
    'Nueva carpeta - copia'      'System Volume Information'   petya.com
    'Nueva carpeta - copia (2)'   antiviruspanda.com           photorec.exe
    'Nueva carpeta - copia (3)'   barrotes.com                 pingpong.com
    'Nueva carpeta - copia (4)'   chernovil.com                wannacry.com
    'Nueva carpeta - copia (5)'   cruzcampo.com                windowsvista.com

Como vemos, está todo lleno de peligrosísimos virus, como podemos comprobar inspeccionando cualquiera de ellos:

    root@kali:/mnt# cat petya.com
    X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*root@kali:/mnt#

Hay un photorec (una utilidad de recuperación de ficheros borrados). Tras varios intentos de ejecutarla, se recuperan algunos ficheros que no aportan demasiado. No sé, Rick, quizá sea una pista falsa...

Cada una de las carpetas "Nueva carpeta*" contiene miles de ficheros de este tipo:

    cat Nueva\ carpeta/New\ documento\ de\ Skynet\ -\ 39678.txt
    Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque...

Echando un ojo a unos cuantos al azar, parecen todos iguales; todos con el mimo tamaño (9046 bytes) y el mismo o semejante contenido. Hay una manera sencilla de comprobarlo: vamos a buscar fichero que no tengan 68 bytes (los "virus") ni 9046 (los documentos de Skynet)

    root@kali:/mnt# find Nueva\ carpeta* -type f ! -size 9046c ! -size 68c
    Nueva carpeta/photorec.exe
    Nueva carpeta - copia/photorec.exe
    Nueva carpeta - copia (2)/photorec.exe
    Nueva carpeta - copia (3)/photorec.exe
    Nueva carpeta - copia (4)/photorec.exe
    Nueva carpeta - copia (5)/photorec.exe
    Nueva carpeta - copia (5)/New documento de Skynet - 12451.txt
    Nueva carpeta - copia (6)/photorec.exe

¡Premio! Hay un documento diferente, vamos a ver si hay suerte:

    root@kali:/mnt# cat Nueva\ carpeta\ -\ copia\ \(5\)/New\ documento\ de\ Skynet\ -\ 12451.txt
    Enhorabuena, has encontrado el fichero especial, la soluci�n es:
    [... un poquito de troleo aquí...]
    
    Demasiado f�cil , no? la liamos un poquico m�s....
    
    L051ZXZhIGNhcnBldGEgLSBjb3BpYSAoMikvTmV3IGRvY3VtZW50byBkZSBTa3luZXQgLSAzMTE2MS50eHQ=
    root@kali:/mnt#
 
Bueno, nos van a hacer buscar _un poquico más_ :) Parece que tenemos una cadena codificada en base64, vamos a ver qué dice:

    root@kali:/mnt# echo -n "L051ZXZhIGNhcnBldGEgLSBjb3BpYSAoMikvTmV3IGRvY3VtZW50byBkZSBTa3luZXQgLSAzMTE2MS50eHQ="|base64 -d
    /Nueva carpeta - copia (2)/New documento de Skynet - 31161.txt

Seguimos la nueva pista...

    root@kali:/mnt# cat Nueva\ carpeta\ -\ copia\ \(2\)/New\ documento\ de\ Skynet\ -\ 31161.txt
    Sed ut perspiciatis [...]
    **** esta si ->>>>>>>>>>>>       unhackernoesunpiratainformatico      ******
    osam, nisi ut aliquid ex ea commodi

Y aquí encontramos el flag, diciendo una verdad como el Pilar de grande :)