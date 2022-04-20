**Integrantes**

### Rebeca Monserrat Guevara Lagunas A

### Jonatan Hernandez García A

### Axel González Carreto A

### Marcia Lechuga López A

### Desarrollo e implantación de sistemas de software(Gpo 561)

### Entregable Ciclo 1

**Profesores**

### Maestra Patricia Escamilla E.

### Dra. J. Julieta Noguez Monroy

### Maestro Andrés F. Torres Morán

### Maestro Jorge Valverde-Rebaza

### 19 de abril de 2022


- Módulo 1. Administración Avanzada de Proyectos
   - Reconsideración de los requerimientos
   - Diseño de la arquitectura de software del proyecto
   - Diseño de componentes del proyecto
   - Casos de Usuario y tareas de ingeniería
   - JIRA
- Módulo 2. Diseño y Arquitectura
- Módulo 3. Desarrollo Avanzado de Aplicaciones Web
   - Primera parte
   - Segunda parte
- Módulo 4. Bases de Datos Avanzadas
   - Staff
   - Recording
   - Instanciar el modelo
   - Usando SDK de AWS DynamoDB
   - Entregables
- Módulo 5. Calidad del Software


## Módulo 1. Administración Avanzada de Proyectos

### Reconsideración de los requerimientos

Tomando en cuentas las últimasdos sesiones que setuvieroncon el clientese
modificaronaspectosdedosrequerimientosquesetenían.Elprimeroescuandoel
agenteterminala grabación,específicamentealaencuestaquedebecontestar(el
requisito con númeroAG_RF05.1).El clientepidequeselimitelas tareasqueel
agentedebehacerenestaparteporloqueelcuestionarioserádepocaspreguntas
y deberá seleccionar pocos tags.

La otra sugerencia que tuvo el cliente fue el incluir la modalidad de chaten la
solución. Para estasugerenciasetomóencuentalagrabaciónde loskeystrokes
para cumplir con estasolicitud.Eltranscript de estagrabación será considerado
también como el chat.

### Diseño de la arquitectura de software del proyecto


### Diseño de componentes del proyecto

Este diseño de componentes está en progreso y solamente se incluyeron los
componentes de front end se especificaron los del agente.


### Casos de Usuario y tareas de ingeniería


#### AUTENTICACIÓN

```
Historia de Usuario AG_RF
Número: 1 Nombre: Autenticación
Usuario: Agente
Modificación de Historia
Número: Iteración asignada:
```
```
Prioridad en negocio: Alta Puntos estimados:
Riesgo en Desarrollo:
Bajo Puntos reales:
Descripción: Crear las interfaces y las conexiones necesarias
para que el agente pueda login con sus credenciales
autenticadas con la base de datos existente
```
```
Observaciones:
```
```
Tarea
Número Tarea: 1.1 Número Historia:AG_RF
Nombre Tarea: Crear la interfaz
Tipo de tarea: Desarrollo Puntos estimados:
```
```
Fecha inicio: 11 abril 22 Fecha fin: 19 abril 22
Programador responsable: Axel Gonzalez
Descripción: Con los campos de usuario y contraseña para que el
agente pueda entrar a la plataforma necesaria
```
#### RECIBIR LLAMADA

```
Historia de Usuario AG_RF
Número: 2 Nombre: Recibir llamada
Usuario: Agente
Modificación de Historia
Número: Iteración asignada:
Prioridad en negocio: Alta Puntos estimados:
Riesgo en Desarrollo:
Medio Puntos reales:
```

```
Descripción: Con el API de Amazon Connect se podrán
recibir llamadas desde cualquier celular si hay agentes
disponibles.
Observaciones:
```
```
Tarea
```
```
Número Tarea: 2.
```
```
Número
Historia:AG_RF
Nombre Tarea: Pop Up llamada
Tipo de tarea: Desarrollo Puntos estimados:
Fecha inicio: 18/04/22 Fecha fin: 2/05/
Programador responsable: Marcia Lechuga
Descripción: Utilizar el API de Amazon Connect,
específicamente la pantalla que despliega la llamada para
recibir y terminar llamadas
```
#### EMPEZAR GRABACIÓN

```
Historia de Usuario AG_RF
Número: 3 Nombre: Empezar a grabar
Usuario: Agente
Modificación de Historia
Número: Iteración asignada:
Prioridad en negocio: Alta Puntos estimados:
Riesgo en Desarrollo:
Alto Puntos reales:
Descripción: El sistema debe comenzar a grabar pantalla,
audio y keystrokes cuando el agente acepte la llamada
Observaciones:
```
```
Tarea
Número Tarea: 3.1 Número Historia: AG_RF
Nombre Tarea: Crear la interfaz
Tipo de tarea: Desarrollo Puntos estimados:
Fecha inicio: 18/04/22 Fecha fin: 02/05/
Programador responsable: Rebeca Guevara
```

Descripción: Crear la interfaz gráfica necesaria.

Tarea
Número Tarea: 3.2 Número Historia: AG_RF
Nombre Tarea: Botón grabación
Tipo de tarea: Desarrollo Puntos estimados:
Fecha inicio: 18/04/22 Fecha fin: 02/05/
Programador responsable: Jonatan Hernandez
Descripción: Habilitar un indicador que muestre al agente que la
pantalla se ha empezado a grabar

Tarea
Número Tarea: 3.3 Número Historia: AG_RF
Nombre Tarea: Identificar inicio de llamada
Tipo de tarea: Desarrollo Puntos estimados:
Fecha inicio: 18/04/22 Fecha fin: 02/05/
Programador responsable: Axel Gonzalez
Descripción: Reconocer cuando el API de Amazon Connect
comience con la llamada

Tarea
Número Tarea: 3.4 Número Historia: AG_RF
Nombre Tarea: Grabar teclas

Tipo de tarea: Desarrollo Puntos estimados:
Fecha inicio: 18/04/22 Fecha fin: 02/05/
Programador responsable:
Descripción: Grabar las keystrokes del agente e irlos poniendo el
un transcript

Tarea
Número Tarea: 3.5 Número Historia: AG_RF
Nombre Tarea: Grabar audio
Tipo de tarea: Desarrollo Puntos estimados:
Fecha inicio: 18/04/22 Fecha fin: 02/05/


```
Programador responsable: Marcia Lechuga
Descripción: Grabar la conversación del agente con el cliente
utilizando el API de Amazon Connect
```
```
Tarea
Número Tarea: 3.6 Número Historia: AG_RF
Nombre Tarea: Grabar pantalla
Tipo de tarea: Desarrollo Puntos estimados:
Fecha inicio: 18/04/22 Fecha fin: 02/05/
Programador responsable: Rebeca Guevara
Descripción: Grabar toda la pantalla del agente
```
#### PAUSAR GRABACIÓN

```
Historia de Usuario AG_RF
Número: 4 Nombre: Pausar Grabación
Usuario: Agente
Modificación de Historia
Número: Iteración asignada:
Prioridad en negocio:
Baja Puntos estimados:
Riesgo en Desarrollo:
Alto Puntos reales:
Descripción: Dejar de grabar y hacérselo saber al agente
Observaciones:
```
```
Tarea
Número Tarea: 4.1 Número Historia: AG_RF
Nombre Tarea: Indicador
Tipo de tarea: Desarrollo Puntos estimados:
Fecha inicio: 18/04/22 Fecha fin: 02/05/
Programador responsable: Jonatan Hernandez
Descripción: Que deje de aparecer el indicador de que está
grabando
```

#### TERMINAR GRABACIÓN

```
Historia de Usuario AG_RF
Número: 5 Nombre: Terminar grabación
Usuario: Agente
Modificación de Historia
Número: Iteración asignada:
Prioridad en negocio: Alta Puntos estimados:
Riesgo en Desarrollo:
Alto Puntos reales:
Descripción: Dejar de grabar y hacérselo saber al agente
Observaciones:
```
```
Tarea
Número Tarea: 5.1 Número Historia: AG_RF
Nombre Tarea: Botón
Tipo de tarea: Desarrollo Puntos estimados:
Fecha inicio: 18/04/22 Fecha fin: 02/05/
Programador responsable: Axel Gonzalez
Descripción: Implementar el botón de terminar la llamada en la
interfaz gráfica
```
```
Tarea
Número Tarea: 5.2 Número Historia: AG_RF
Nombre Tarea: Indicador 2
Tipo de tarea: Desarrollo Puntos estimados:
Fecha inicio: 18/04/22 Fecha fin: 02/05/
Programador responsable: Marcia Lechuga
Descripción:
```
```
Tarea
Número Tarea: 5.3 Número Historia: AG_RF
Nombre Tarea: Mostrar Cuestionario
Tipo de tarea: Desarrollo Puntos estimados:
Fecha inicio: 18/04/22 Fecha fin:
```

```
Programador responsable: Rebeca Guevara
Descripción: Mostrar cuando acabe la grabación una encuesta
rápida al agente y se guardará con el botón guardar
```
```
Tarea
Número Tarea: 5.4 Número Historia: AG_RF
Nombre Tarea: Juntar grabaciones
Tipo de tarea: Desarrollo Puntos estimados:
Fecha inicio: 18/04/22 Fecha fin: 02/05/
Programador responsable: Jonatan Hernandez
Descripción: Coordinar las grabaciones de audio con las de
video
```
#### BUSCAR GRABACIÓN

```
Historia de Usuario AG_RF
Número: 6 Nombre: Buscar grabación
Usuario: Agente
Modificación de Historia
Número: Iteración asignada:
Prioridad en negocio: Alta Puntos estimados:
Riesgo en Desarrollo: Alto Puntos reales:
Descripción: Crear la interfaces y conexiones necesarias
para que le puedan buscar las grabaciones por medio de
filtros
Observaciones:
```
```
Tarea
Número Tarea: 6.1 Número Historia:AG_RF
Nombre Tarea: Crear la interfaz
Tipo de tarea: Desarrollo Puntos estimados:
Fecha inicio: 11/04/22 Fecha fin: 19/04/
Programador responsable: Axel Gonzalez
Descripción: Realizar la interfaz gráfica necesaria
```

```
Tarea
Número Tarea: 6.2 Número Historia:AG_RF
Nombre Tarea: Hacer los filtros
Tipo de tarea: Desarrollo Puntos estimados:
Fecha inicio: 18/04/22 Fecha fin: 19/04/
Programador responsable: Axel Gonzalez
Descripción: Implementar los campos de filtros necesarios
```
### JIRA

**Hoja de ruta**

Seorganizaroncuatrosprints:ElprimeroacabaestasemanateniendocomoEPIC
esta entrega, para los siguientes sus EPICs son el MVP, MBI.1 y MBI.2.


**Backlog**

Tareasparaelprimersprint,paraelsegundosprintdondesepresentaelMVPlas
tareas con parecidas a las tareas de ingeniería de arriba.

Plan de administración JIRA por equipo para realizar los componentes asignados

https://oasisoftechnology.atlassian.net/jira/software/projects/OT/boards/1/backlog


## Módulo 2. Diseño y Arquitectura

Transacción Back-end con la Base de datos.

- Scan a tabla RECORD
- Scan a tabla STAFF


**GITHUB** :https://github.com/llFCAxelentell/komorebi

## Módulo 3. Desarrollo Avanzado de Aplicaciones Web

### Primera parte

Para esta primera parte, se crearon 3 interfaces completas, las barras de
navegaciónysehizoquefueraparcialmentenavegable.Parasudesarrolloseusó
Material UI (https://mui.com/material-ui/getting-started/installation/).

Se creó la página de inicio (login).

Además, se crearon las interfaces de búsqueda y de configuración del video.

- Search


- Settings

Finalmente,encuantoalaprimeraparte,tambiénsehicieronlasdiferentessidebar
y se hizo que la página fuera navegable.

Se entregará el .zip del proyecto en ReactJS.


### Segunda parte

Utilizandolacuentadeagenterealizamosexploramosynospercatamosdevarias
cosas,nosetieneaccesoparaconfigurardesdeestacuenta,solamenteen lade
manager. Igualmente solamente el agente puede recibir y realizar llamadas.
Tomando en cuenta esto realizamos lo siguiente:

1. Se puede llamar hacia un teléfono desde la plataforma de Amazon Connect
2. Una vez recibida la llamada aparece este menú donde hay varias opciones
3. Probamos la parte de Create task y te sale lo que parece un cuestionario


4. Igualmenteenlapartedearribaaparecenotrasopcionescomochat,elcual
    no hemos habilitado todavía
5. Al terminar la llamada se regresará al menú del principio donde permite
    seleccionar siel agenteestá disponibleo no,al igual estala opción para
    llamar, contactos rápidos y crear task.

**Link de los videos:**
https://drive.google.com/drive/folders/1q5hcoLdCPYpz3gXaeQR78Ksl0Lb96X31?usp=sharin
g


## Módulo 4. Bases de Datos Avanzadas

Paraestaentrega,setomaronencuentaloscomentariosrealizadosenlaprimera
entrega (ciclo 0) y se rediseñaron los modelos, quedando de la siguiente forma.

### Staff


Ahora la clave de partición es el rol, la clave de ordenamiento es la fecha de
creación (timestamp);además, secuenta conelnombredelempleado(string),si
estáactivo ono (bool), sucorreo electrónico(string), telefono(string),unsetde
nombresdeagentesasignados(sinoesunsupervisor,estarávacío;delocontrario,
contaráconelnombredelosagentesasucargo)(stringset)ysuúltimafechade
inicio de sesión (string).

### Recording


Ahoralaclavedeparticióneselnombredelagente,laclavedeordenamientoesla
fecha de creación del video (timestamp); además se tiene el id del empleado
(number),laurldelvideo(string),unsetdecategorías(stringset),otrodeetiquetas
(stringset),setieneunalistadenotasconelformatonombre(string),fecha(string)
y texto (string), se cuenta con el nombre del cliente (string), con una lista de
configuracióndelvideoconelformatoencriptarvideo(0no, 1 sí),duraciónmáxima
(number), resolucióndelvideo(number)ycompartívideo(0no, 1 sí),tambiénse
tiene si la salida fue exitosa (bool) y finalmente una última lista del chat.

### Instanciar el modelo

Unavezmodificadaslastablasyconalgunosdatosparaprueba,podemosproceder
a instalar nuestro modelo.


1. Activar en Docker la imagen/contenedor de amazon/dynamodb local.
2. En NoSQL WorkBench ir al apartado Visualizer, Commit to Amazon
    DynamoDBalasecciónAddanew DynamoDBlocalconnection.Especificar
    puerto (debe coincidir con el Docker) y darle commit.
3. Esto nos crearáuna instancia,así mismo,nosgeneranuestrastablascon
    nuestros datos previamente ingresados.


### Usando SDK de AWS DynamoDB

UsaremoselSDKparacrearunprograma enJavaquesea capazdeenlistarlas
tuplas almacenadas en cada tabla y para ejecutar un query para obtener sólo
algunastuplasconbaseenunpredicado.SecrearaelcodigoenNoSQLWorkbench
parapoderhacerelprogramaenIntelliJ,sedebeespecificarelpuerto,accesskey
id y secret access key en el código generado por NoSQL Workbench.

```
● Scan en tabla Staff
```
En NoSQL Workbench:


En Java (IntelliJ):

```
● Query y scan en tabla Staff con condiciones
```
1. Query role = agent

En NoSQL Workbench:


En Java (IntelliJ):

2. Scan active = true

En NoSQL Workbench:


En Java (IntelliJ):

```
● Scan en tabla Recording
```
En NoSQL Workbench:


En Java (IntelliJ):

```
● Scan en tabla Recording con condicionales
```
1. Scan category contains “tipo 2”

En NoSQL Workbench:


En Java (IntelliJ):

### Entregables

1. Archivo .zip de IntelliJ
2. Archivo .json nuevo


## Módulo 5. Calidad del Software

**Timelog.**

1. Registrareltimelogdela especificacióndelosrequerimientosydelanálisis
    del reto (entregables realizados en el bloque anterior), utilizandoel script
    C16.

A continuación adjuntamos el archivo general del equipo:

**C16 Equipo**

2. De maneralocaleindividual,iniciarconelregistrodeltimelogdelafasede
diseño para, posteriormente integrar los registros individuales en el timelog del
equipo.
a) Entregarevidenciade un repositorio localen donde los integrantes del
equipo, como parte de su estrategia de registro del Timelog, registren las
actividadesrelevantesdelafasedediseño(fecha deinicio,fechadeterminación,
tiempos de interrupciónysu causa, tiemporeal); para,posteriormenteintegrarel
timelog de la fase de diseño.

A continuación adjuntamos los archivos individuales de cada integrante del equipo:

**Rebeca Monserrat Guevara Lagunas**

**Axel González Carreto**

**Jonatan Hernández García**

**Marcia Lechuga López**


**Defectlog.**

1. Registrareldefectlogdelaespecificacióndelosrequerimientosydelanálisis
    del reto, utilizando el script C14.

A continuación adjuntamos el archivo general del equipo:

**C14 Equipo**

2.Demaneralocaleindividual,iniciar conelregistrodeldefectlogdelafasede
diseño para, posteriormente integrarlos registrosindividuales en eldefectlog del
equipo.
a) Entregarevidenciade un repositorio localen donde los integrantes del
equipo,comopartedesuestrategiaderegistrodelDefectlog,registrenlosdefectos
delafasedediseño(descripcióndeldefectoylafaseendóndeseidentificó,fase
en la que fueinyectado, tiempodedicadoa sucorrección);para, posteriormente
integrar el defectlog de la fase de diseño.

A continuación adjuntamos los archivos individuales de cada integrante del equipo:

**Rebeca Monserrat Guevara Lagunas**

**Axel González Carreto**

**Jonatan Hernández García**

**Marcia Lechuga López**

PosteriormenteseenviaráellinkdelrepositoriodeGithubconlasetapas/cicloscon
base en los entregables solicitados
○ Etapa0 o Ciclo0: Estrategia de aplicación del Timelog y Defectlog
○ Etapa1 o Ciclo1: Nombre del entregable (puede ser: Timelog y
Defcetlog fase de requerimientos y análisis).
