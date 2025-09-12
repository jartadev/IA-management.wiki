# Descripción general

Una librería (C#/.NET) para **crear, manipular y observar árboles** con utilidades para notificaciones de cambios, “wrappers” para UI/binding, colecciones reactivas y helpers variados. El índice del wiki organiza tutoriales, diseño interno, utilidades periféricas y árboles predefinidos, además de diagramas UML. ([GitHub][1])

## Núcleo del modelo de árbol

* **Interfaces base**: `ITreeNode<T>`, `IMutableTreeNode<T>`, `IObservableTreeNode<T>` definen parent/children, mutación (add/insert/remove/clear) y eventos de cambios estructurales. ([GitHub][2])
* **`TreeNodeBase<T>`**: separa la colección **interna** de hijos (mutable) de la **pública** (sólo lectura), y centraliza los procesos de inserción, eliminación, reajuste, etc. Ejemplos usan `ObservableCollection` internamente y `ReadOnlyObservableCollection` externamente. ([GitHub][2])
* **Nodos observables**: patrones para disparar `StructureChanged` cuando se reestructura el árbol (añadir/mover/quitar). ([GitHub][3])

## Cómo se usa (visión rápida)

* **Construcción**: ejemplos para montar árboles n‐arios a partir de listas y para nodos personalizados. ([GitHub][4])
* **Extensiones LINQ-like** sobre árboles: enumeración (DFS/BFS), navegación (`Parent`, `Ancestors`, `Depth()`…), edición (add/remove/move), predicados y **renders** como `ToTreeDiagram(...)`. ([GitHub][5])

## Wrappers para binding/UI

* **`TreeNodeWrapper`**: adapta nodos fuente a una jerarquía “vista” (útil en UI o DTOs). Tú decides cómo generar los hijos envueltos. ([GitHub][6])
* **`BindableTreeNodeWrapper`**: variante preparada para data-binding (propagación de cambios y colecciones públicas listas para UI). ([GitHub][2])
* **`HierarchyWrapper`**: patrón de orquestación que define **colecciones internas/públicas** y su sincronización. ([GitHub][7])

## Árboles predefinidos

* **`CategoryTree<TItem, TCategory>`**: agrupa items por funciones de categorización por niveles (p.ej., por año/mes/día) y ofrece un `Node` con `Category`, `HasItem`, `Item`. Incluye ejemplos y un wrapper de presentación. ([GitHub][8])
* **`ObservedPropertyTree<TNode>`**: te suscribes a **rutas de propiedades** (incluidas las de objetos anidados que implementan `INotifyPropertyChanged`) y recibes eventos cuando cambia cualquiera de los eslabones de la ruta; integra muestra con ReactiveProperty. ([GitHub][9])

## Colecciones reactivas incluidas

* **`ReadOnlyObservableProxyCollection<T,...>`**: proyección de una colección observable (con conversión/equality) que se mantiene sincronizada. ([GitHub][10])
* **`ReadOnlySortFilterObservableCollection`**: aplica **ordenación** y **filtro** dinámicos (reacciona a cambios de propiedades, con triggers configurables). ([GitHub][11])
* **`CombinableObservableCollection<T>`**: combina varias colecciones (observables o no) y propaga cambios en tiempo real. ([GitHub][12])
* **`ReadOnlyObservableTrackingCollection<T>`**: hace **tracking** de cambios en propiedades (incluso encadenadas) de los elementos y expone eventos de seguimiento. ([GitHub][13])

## Utilidades

* **`UniqueOperationExecutor`**: evita ejecuciones duplicadas/recursivas y permite “late-evaluate” para emitir notificaciones solo cuando corresponde. ([GitHub][14])
* **`PropertyChangeProxy`**: facilita implementar `INotifyPropertyChanged` (caché de `PropertyChangedEventArgs`, helpers `TrySetAndNotify`). ([GitHub][15])
* **`EventListener`**: patrón para **suscripción/unsuscripción segura** a eventos con `IDisposable`. ([GitHub][16])
* **`ResultWithValue<T>`**: envoltorio para patrones `Try...` con API fluida (`When(...)`, `EitherWay(...)`). ([GitHub][17])

## Serialización

* Extensión `ToSerializableNodeMap(...)` para **serializar/deserializar** árboles (ejemplo con XML y reconstrucción con `AssembleTree(...)`). ([GitHub][18])

## Material visual

* El Home enlaza **diagramas UML** de nodos, observables, wrappers y colecciones para entender herencias/composición. ([GitHub][1])



[1]: https://github.com/Houzkin/TreeStructures/wiki "Home · Houzkin/TreeStructures Wiki · GitHub"
[2]: https://github.com/Houzkin/TreeStructures/wiki/TreeNodeBase "TreeNodeBase · Houzkin/TreeStructures Wiki · GitHub"
[3]: https://github.com/Houzkin/TreeStructure/wiki/NotificationStructureChanged "NotificationStructureChanged · Houzkin/TreeStructures Wiki · GitHub"
[4]: https://github.com/Houzkin/TreeStructure/wiki/AssembleNaryTreeSample "AssembleNaryTreeSample · Houzkin/TreeStructures Wiki · GitHub"
[5]: https://github.com/Houzkin/TreeStructure/wiki/BindableWrapperSample "BindableWrapperSample · Houzkin/TreeStructures Wiki · GitHub"
[6]: https://github.com/Houzkin/TreeStructures/wiki/ExtensionMethodsSample "ExtensionMethodsSample · Houzkin/TreeStructures Wiki · GitHub"
[7]: https://github.com/Houzkin/TreeStructure/wiki/WrapperSample "WrapperSample · Houzkin/TreeStructures Wiki · GitHub"
[8]: https://github.com/Houzkin/TreeStructures/wiki/CategoryTree "CategoryTree · Houzkin/TreeStructures Wiki · GitHub"
[9]: https://github.com/Houzkin/TreeStructures/wiki/ObservedPropertyTree "ObservedPropertyTree · Houzkin/TreeStructures Wiki · GitHub"
[10]: https://github.com/Houzkin/TreeStructures/wiki/ReadOnlyObservableProxyCollection "ReadOnlyObservableProxyCollection · Houzkin/TreeStructures Wiki · GitHub"
[11]: https://github.com/Houzkin/TreeStructures/wiki/ReadOnlySortFilterObservableCollection "ReadOnlySortFilterObservableCollection · Houzkin/TreeStructures Wiki · GitHub"
[12]: https://github.com/Houzkin/TreeStructures/wiki/CombinableObservableCollection "CombinableObservableCollection · Houzkin/TreeStructures Wiki · GitHub"
[13]: https://github.com/Houzkin/TreeStructures/wiki/ReadOnlyObservableTrackingCollection "ReadOnlyObservableTrackingCollection · Houzkin/TreeStructures Wiki · GitHub"
[14]: https://github.com/Houzkin/TreeStructures/wiki/UniqueOperationExecutor "UniqueOperationExecutor · Houzkin/TreeStructures Wiki · GitHub"
[15]: https://github.com/Houzkin/TreeStructures/wiki/PropertyChangedProxy "PropertyChangedProxy · Houzkin/TreeStructures Wiki · GitHub"
[16]: https://github.com/Houzkin/TreeStructures/wiki/EventListener "EventListener · Houzkin/TreeStructures Wiki · GitHub"
[17]: https://github.com/Houzkin/TreeStructures/wiki/ResultWithValue "ResultWithValue · Houzkin/TreeStructures Wiki · GitHub"
[18]: https://github.com/Houzkin/TreeStructures/wiki/SerializeDeserialize "SerializeDeserialize · Houzkin/TreeStructures Wiki · GitHub"
