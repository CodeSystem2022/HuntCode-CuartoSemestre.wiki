### Reutilización de código
**¿Favorecer la Composición sobre la herencia?**
•La herencia es la forma más sencilla de reutilizar código entre clases,  osea que tendrá tres  clases con el mismo código
•POR EJEMPLO: “se crea una clase base común para estas tres clases y colocas dentro el  código similar “
•Pero la herencia tiene sus complicaciones ya que en el momento que comienzas a tener muchas clases y quieres cambiarlo resultará muy complicado.

**Problemas que pueden surgir al querer cambiar las clases**:
•Una subclase no puede reducir la interfaz de la superclase
•Al sobre escribir métodos debes asegurarte de que el nuevo comportamiento sea compatible con el de base
•La Herencia rompe la encapsulación de la superclase.
•Las superclases están fuertemente acopladas a superclases
•Intentar reutilizar código mediante la herencia puede conducir a la creación de jerarquías de herencia paralelas

**Composición**:
Existe una alternativa a la herencia llamada composición, esta se basa en la relación tiene un/a (un auto tiene un motor)
También puede aplicarse al principio de Agregación, donde un objeto puede contener una referencia al otro, pero no gestiona su ciclo vital. Aquí tienes un ejemplo: Un auto tiene un conductor, pero éste puede utilizar otro auto o caminar sin el auto
Por Ejemplo: Se debe crear una aplicación de un catálogo para un fabricante de automóviles. La empresa fabrica autos y camiones (pueden ser eléctricos o a nafta), todos los modelos pueden tener controles manuales o piloto automático.

**Herencia:** Extender una clase en varias dimensiones(tipo de carga de motor x tipo de navegación)puede provocar una explosión combinatoria de subclases