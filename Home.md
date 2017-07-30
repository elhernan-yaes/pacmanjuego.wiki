                                          # MANUAL DE ADMINISTRADOR# 
 # JUEGO DE PACMAN EN DEV C++ # 

## ## Definición Dev C++. ##
### **Dev-C++ es un entorno de desarrollo integrado (IDE) para programar en lenguaje C/C++. Usa MinGW, que es una versión de GCC(GNU Compiler Collection) como su compilador. Dev-C++ puede además ser usado en combinación con Cygwin y cualquier compilador basado en GCC.**
### El Entorno está desarrollado en el lenguaje Delphi de Borland. Tiene una página de paquetes opcionales para instalar, con diferentes bibliotecas de código abierto.## 

## como desarrollar el juego.## 
para programar el juego llamado pacman necesitamos instalar los siguientes:
1. Dev-C++.
2. Libreria Allegro.
3. Compilador MinGW.
## Los problemas que puede pasar a la hora de instalar o ejecutar los códigos  son ## ## 
Hay diferentes versiones de Dev, los cuales según compatibilidad necesitan, allegro, MinGW.
caso que pasó cuando instale Dev 5.11 y Allegro 4.2.0 resulto error que decía allegro.h no se encuentra, el error no es solucionable puesto que no son compatibles las librerías que estuve utilizando.
Pero nada es imposible instalé la versión de Dev version 4.9.9.2, la librería allegro 5.0.4 y MinGW 5.1.6. con esto si corre depende de la codificación.
## Paso para instar las versiones con los que si ejecuta sin ningún problema## 
1.- Descargue y Instale Dev C++ la versión mencionada.
2.- Descargue y instale allegro la versión mencionada.
3.- Descargue y instale MinGW la versión mencionada luego, en   la unidad C, buscar a y ubicar la carpeta de MinGW abrir la carpeta copiar todos los archivos y pegar dentro de la carpeta DEV C++. 
## Por que librería allegro.
esta librería  es una biblioteca libre y de código abierto para la programación de videojuegos desarrollada en lenguaje C.
La biblioteca cuenta con funciones para gráficos, manipulación de imágenes, texto, sonidos, dispositivos de entrada (teclado, ratón y mandos de juego) y temporizadores.
## Inicio modo gráfico.
En caso de Devc++
1. Archivo.
2. Nuevo.
3. Proyecto.
4. Multimedia.
5. Allegro aplicación

## Ejemplo:
,|#include <allegro.h>

int main()
{
    allegro_init();
   
set_color_depth(32);

set_gfx_mode(GFX_AUTODETECT_WINDOWED, 640, 480, 0, 0);

    readkey();
   
return 0;
}
END_OF_MAIN()

Y eso es todo lo que se necesita para iniciar una ventana modo gráfico en allegro.

##  Manejo del teclado
Para poder usar las funciones de teclado tenemos que instalar los controladores de allegro de este con   una función que llamaremos después del main.
 install_keyboard();
  Allegro tiene la facilidad de  detectar mediante funciones las pulsaciones, por ejemplo:

if (key[KEY_SPACE])
         printf("La barra espaciadora está siendo pulsada\n");

En sí, lo que hace es si se oprime SPACE nos devuelve 1 que corresponde a verdadero en caso de que no se oprima tendrá un valor de 0.

Estas son las teclas que allegro nos facilita.
## Módulo con fotos.
fotos
 BITMAP *Foto;
car=load_bitmap("car.bmp",NULL);
set_mouse_sprite (foto);
Esta función Nos permite cambiar la forma normal del puntero que es una flecha por una imagen que nosotros le queramos poner.

## Para manejar fotos usaremos el formato  bmp.
 (.BMP) es un formato de imagen de mapa de bits, propio del sistema
Operativo Microsoft Windows. Puede guardar imágenes de 24 bits (16,7 millones de colores), 8 bits (256 colores) y menos. Puede darse a estos archivos una compresión sin pérdida de calidad.*Wikipedia*

Para el manejo de otros formatos
## Para mostrar una foto por consola seguiremos 3 sencillos pasos:

## Número 1
Declarar una variable imagen que en allegro es BITMAP
BITMAP *foto

## Número 2
Le damos el valor a ala variable en este caso usaremos esta función
Foto =load_bitmap("foto.bmp",NULL);

-load_bitmap=cargar imagen
-"foto.bmp"=dirección de la imagen
-NULL=pronfundidad de la imagen por ahora usaremos solo null

## Número 3
Por último sólo es llamarla
raw_sprite(screen, foto, 100, 100);

En síntesis

-BITMAP *carro
-load_bitmap("carro.bmp",NULL);
-draw_sprite(screen, carro, 100, 100);

Para liberar espacio en memoria podemos usar destroy_bitmap(BIMAP);
## Módulo de sonido.
Audio

Primero que todo le indicaremos al programa que usaremos funciones de sonido poniendo

(install_sound(DIGI_AUTODETECT, MIDI_AUTODETECT, "")); después de la main

Para las funciones de audio utilizaremos el formato Wav

Al igual que las fotos se usan 3 pasos

## Número 1
Declarar una variable sonido que en allegro es BITMAP
SAMPLE *sonido1

## Número 2
Cargamos el sonido
sonido1 = load_wav("run.wav")

## Número 3
play_sample(sonido1, 200, 150, 1000, 0);

PONE A SONAR EL SONIDO .WAV
El primer parámetro es el sonido a reproducir; el segundo el volumen que va
de 0 a 255, el tercer parámetro, es por qué lado quieres que salga el sonido, el
0 es izquierda y 255 derecha y 127 sería el centro exacto. El siguiente
parámetro es la frecuencia, por decirlo de alguna manera la velocidad de
reproducción, para reproducirlo a una velocidad normal se debe poner 1000, si
lo queremos más lento inferior a 1000 y si es superior a 1000 se acelera, y finalmente loop, pues indica si queremos que se repita el sonido o no con el cero.*/  

Por último podemos liberar la memoria con
destroy_sample(sonido1);

Aunque no es necesario porque la función END_OF_MAIN() de allegro se encarga de hacer eso por nosotros

## todo lo que  hemos utilizado en el juego de pacman son los mencionados.
##  desarrollador: HERNAN PICHIHUA ALVAREZ 
