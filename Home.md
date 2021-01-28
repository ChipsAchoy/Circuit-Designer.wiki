# Documentación del proyecto Circuit Designer

## Aspectos generales

Circuit Designer es un programa de simulación de circuitos donde el usuario puede simular cualquier circuito resistivo, operado por resistencias y fuentes. El programa cuenta con modo de creación y modo de simulación, para que el usuario pueda crear circuitos y aprender cómo funcionan y cómo se comportan al simularlos. Este proyecto fue desarrollado en su totalidad en Python.

## Menú principal y modo de creación
Al iniciar Circuit Designer, el menú principal aparece, donde se cuenta con las opciones de "Crear " o "Importar circuito". Al seleccionar la opción de "Crear nuevo circuito", aparece el área de trabajo del proyecto, donde el usuario puede crear su circuito a gusto, con fuentes y resistencias. Para colocarlas están los botones de nodos, fuentes y resistencias, así como botones de simular, exportar y limpiar el área de trabajo. Se pueden colocar nodos en cada parte del lienzo, pero para conectar una resistencia o fuente, debe: -Ingresar el nombre de la resistencia o fuente. -Ingresar el valor de la resistencia o fuente. - Para colocarla se deben seleccionar 2 nodos, de manera que se dibuja el componente en medio de ellos. Todos los cables se forman automáticamente al colocar los componentes. También se puede observar el nombre de cada componente creado en 2 listas de forma ascendente y descendente, utilizando algoritmos de ordenamiento.

## Modo de simulación y exportación.
Ya cuando el usuario haya terminado el circuito, lo puede probar con el modo simulación o exportar para cargarlo en otra sesión. Al activar el modo simulación, el usuario puede poner el mouse por encima de cada componente, así muestra los datos del mismo, como resistencia, voltaje e intensidad, etc. Una vez que el usuario esté satisfecho con los datos proporcionados, tiene la opción de exportar el circuito, que se guardará con el nombre propuesto por él. Este circuito se guardará en un archivo .txt, y el usuario puede importar este archivo la próxima vez que inicia el programa con la opción "Importar circuito".

