## Descripción
Proyecto de demostración de uso de objetos gráficos para manipular arrays de estructuras de plc mapeado en el HMI.
* **DataGrid**
  Éste control usa su método IndirectWrite, llamado desde un botón, para escribir en un solo evento los valores modificados de la tabla.

* **ObjectBrowser**
  Éste también usa la entrada indirecta IndirectWrite para escribir los valores.

* **User Control**
  * El primer UserControl usa la función **CreateBindingByIndex()** más la función **GetElementByIndex()** para vincularlo dinámicamente a una estructura de datos dentro del array. Para apuntar a la estructura dentro del array se usa también como parámetro un índice. Este es el método recomendado.
  * El segundo UserControl usa las funciones **GetElementByIndex()/SetElementByIndex()** para leer/escribir respectivamente.

![Captura](Captura01.png)
