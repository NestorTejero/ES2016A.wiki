

## Convención de Nombramiento de Assets
Para tener un proyecto más ordenado y hacer mas fácil el trabajo a terceros queutilicen nuestro material vamos ha hacer una convención de nombramiento de assets.

Todo personaje tendrá un nombre que seguirá la estructura _tipo-nombre_.
Por ejemplo:
 * _tower-tanque_
 * _enemy-cavernicola_
 * _enemy-projectile_

### Modelos
Los .blend irán en la carpeta _Assets/Models/scr_, con el nombre _tipo-nombre.blend_.

Dentro del proyecto también habrá que denominarlo de igual forma(ver ejemplo).

![Ejemplo blender](http://i.imgur.com/N4w0r3h.png)

Los .fbx se denominaran de igual forma y estarán en la carpeta _Assets/Models_

### Materiales
En caso de que creéis un nuevo material, debéis utilizar el mismo convenio.
Ejemplo:
_Assets/Materials/enemy-cavernicola.mat_


### Texturas y Sonido
En el caso de las texturas y los sonidos es igual, aun que en estos casos hay subdirectorios según el tipo.
Ejemplos:
 * _/Assets/Resources/Textures/Buildings/tower-tanque.png_
 * _/Assets/Resources/Sounds/Enemies/enemy-cavernicola.mp3_

## Convención de Nombramiento de Ramas

Para poder navegar mejor por las diferentes ramas creadas para las issues, sería interesante que todo el mundo use la misma nomenclatura:

dev_IssueNumero      donde Numero = numero de la issue

Ejemplos:
* dev_Issue74
* dev_Issue122
* dev_Issue167
