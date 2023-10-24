REUTILIZACIÓN DE CÓDIGO
¿Favorecer la Composición sobre la herencia?
•La herencia es la forma más sencilla de reutilizar código entre clases,  osea que tendrá tres  clases con el mismo código
•POR EJEMPLO: “se crea una clase base común para estas tres clases y colocas dentro el  código similar “
•Pero la herencia tiene sus complicaciones ya que en el momento que comienzas a tener muchas clases y quieres cambiarlo resultará muy complicado.

Problemas que pueden surgir al querer cambiar las clases:
•Una subclase no puede reducir la interfaz de la superclase
•Al sobre escribir métodos debes asegurarte de que el nuevo comportamiento sea compatible con el de base
•La Herencia rompe la encapsulación de la superclase.
•Las superclases están fuertemente acopladas a superclases
•Intentar reutilizar código mediante la herencia puede conducir a la creación de jerarquías de herencia paralelas