Oskar Adolfo Villa López
A01275287
Diseño con lógica programable

## Introducción

En presente reporte se describe la actividad de movimiento de un objeto. El código está realizado en Processing. Esta actividad funciona como práctica del desarrollo de juegos interactivos para la realización del reto de la materia.
## Código

El código se compone de 2 funciones principales: setup, que se ejecuta una vez; y draw, que se ejecuta en un ciclo infinito mientras se ejecuta el programa.

En el setup se declara el color del fondo inicial, el tamaño de la pantalla y el grosor de las líneas. Además se crea un objeto de tipo myCharacter, con sus atributos correspondientes.
'''c
Character myCharacter;


void setup(){
   background(200);
   size(680, 680);
   strokeWeight(4);
   myCharacter = new Character(color(200),340,340,5);
 }
'''
En la función draw se dibuja la figura con un método del objeto. Se llama a un método diferente para mover el objeto, que depende de la tecla que se presiona.

'''c
void draw(){
  myCharacter.display();
  if ((keyPressed == true) && (key == 'w')){
     myCharacter.moveUp();
   }
  if ((keyPressed == true) && (key == 'a')){
     myCharacter.moveLeft();
   }
  if ((keyPressed == true) && (key == 's')){
     myCharacter.moveDown();
   }
  if ((keyPressed == true) && (key == 'd')){
     myCharacter.moveRight();
   }
}
'''

