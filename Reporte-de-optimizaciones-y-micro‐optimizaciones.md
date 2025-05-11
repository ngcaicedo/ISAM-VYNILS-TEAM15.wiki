# Optimizaciones App Vynils

Para esta segunda iteración se implementaron las 3 historias de usuario restantes junto con procesos de optimización. Dentro de las optimizaciones se realizaron:

## Gestión de memoria en la app y soporte para evitar ANRs (_Application Not Responding Errors_).
- Se introdujo una nueva clase CacheManager para almacenar y recuperar datos de álbumes e intérpretes.
- Se agregó la dependencia `libs.coroutines.android` para soporte de corutinas.
- NetworkServiceAdapter fue refactorizado para utilizar corutinas de Kotlin en lugar de callbacks.
- Se modificaron AlbumRepository y PerformerRepository para usar CacheManager, con mecanismo de fallback a red en caso de "cache miss".

## Micro-optmizaciones en código
- Se agregaron métodos auxiliares para el parsing de respuestas JSON y manejo de datos de álbumes e intérpretes, mejorando la legibilidad y reduciendo duplicación de código.
- Se realizaron chequeos con SonarQube y Lint de Android para eliminar imports no utilizados y código redundante. Algunos de los cambios más importantes se encuentran en el siguiente [archivo](https://uniandes-my.sharepoint.com/:x:/g/personal/j_casallasp_uniandes_edu_co/EVbFnyUwMb1Bjw1xeOqbPEMBT6zncDpMNVwwWBh6J4HWPQ?e=a4LzkZ). A modo de aclaración cabe resaltar que al ejecutar el análisis con SonarQube y Lint, se generaron ciertas recomendaciones que no fueron aplicadas, la mayoria eran de tipo errores en typo que pueden ser debido al lenguaje de la aplicación, y otros cambios en la lógica que si bien para el análisis en SonarQube no eran necesarias, al momento de verificar la lógica del proceso, si eran necesarias y se mantuvieron.