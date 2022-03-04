Oskar Adolfo Villa López
A01275287
Diseño con lógica programable

## Introducción

En presente reporte se describe la actividad de movimiento de un objeto. El código está realizado en Processing. Esta actividad funciona como práctica del desarrollo de juegos interactivos para la realización del reto de la materia.
## Código

El código se compone de 2 funciones principales: setup, que se ejecuta una vez; y draw, que se ejecuta en un ciclo infinito mientras se ejecuta el programa.

En el setup se declara el color del fondo inicial, el tamaño de la pantalla y el grosor de las líneas. Además se crea un objeto de tipo myCharacter, con sus atributos correspondientes.
```c
Character myCharacter;


void setup(){
   background(200);
   size(680, 680);
   strokeWeight(4);
   myCharacter = new Character(color(200),340,340,5);
 }
```
En la función draw se dibuja la figura con un método del objeto. Se llama a un método diferente para mover el objeto, que depende de la tecla que se presiona.

```c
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
```

Posteriormente está la clase myCharacter, que es tiene diferentes métodos y atributos.

La clase tiene atributos para su posición en x y en y, además de un atributo que determina el color del fondo y otro para la velocidad del movimiento.

```c
class Character{
  color c;
  float xpos;
  float ypos;
  float speed;
  Character(color tempC, float tempXpos, float tempYpos, float tempSpeed){
   c = tempC;
   xpos = tempXpos;
   ypos = tempYpos;
   speed = tempSpeed;
  }
```
El método display dibuja el personaje mediante líneas y elipses. Estas se dibujan con respecto a la posición en x y y del objeto, por lo que cambiarán de lugar si estas cambian.

```c
  void display(){
   fill(255,0,0);
   rectMode(CENTER);
   ellipse(xpos,ypos+40,40,40);
   ellipse(xpos,ypos+80,40,40);
   ellipse(xpos,ypos,50,50);
   line(xpos-12,ypos-25,xpos-15,ypos-40);
   line(xpos+12,ypos-25,xpos+15,ypos-40);
   strokeWeight(2);
   fill(255);
   ellipse(xpos-12,ypos,20,20);
   ellipse(xpos+12,ypos,20,20);
 }
```
Finalmente se encuentran los métodos para mover el objeto. Todos tienen la misma estructura, con la diferencia de que arriba y abajo afectan a la posición en y, e izquierda y derecha afectan la posición en x. El fondo y el objeto se dibujan de nuevo después de realizar el cambio para que desaparezca el objeto anterior. Si se alcanzó uno de los límites no se cambia la posición y se cambia el color del fondo.

```c
 void moveUp(){
   if (ypos == 25){
     c = #EAF211;
   }
   else{
     ypos = ypos - speed;
   }
   background(c);
   myCharacter.display();
 }
```

```c
  void moveLeft(){
   if (xpos == 25){
     c = #A530E0;
     
   }
   else{
     xpos = xpos - speed;
   }
   background(c);
   myCharacter.display();
 }
```
## Resultados

El programa funciona correctamente y se muestra un movimiento suave. El color cambia al tocar un límite y se mantiene hasta tocar otro diferente.
El funcionamiento se puede observar en el siguiente [video](https://youtu.be/E1ZtYtLIhn4).


## Conclusiones

Se pudo observar que el programa obedece a las indicaciones de manera correcta, y se logró realizar utilizando métodos de prueba y error. Se realizaron ajustes al programa a lo largo del desarrollo para mejorar algunos aspectos, como el límite en el que se muestra el objeto y la permanencia del color en el fondo.

