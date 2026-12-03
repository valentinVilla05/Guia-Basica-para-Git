# Tema 5: Seguridad en Redes
En los últimos años, la interconexión de los ordenadores ha aumentado considerablemente. Cada vez son más dispositivos: Teléfonos, relojes, consoles de videojuegos, frigoríficos...

## 1. Retos que plantea Internet

> Dispostiivos Inteligentes -> Riesgos de Seguridad

* Violaciones de la vida privada (confidencialidad)
* Propagación de software malicioso
* Intrusiones más fáciles y frecuentes (script kiddies)
* Secuestro de ordenadores
* Automatización de los ataques

> Ahora los datos pueden estar disponibles desde cualquier dispositivo en cualquier lugar del mundo

## 2. Nuevas necesidades

* 1. **Anonimato**: Necesiario para garantizar la libertad
* 2. **Control de acceso a los contenidos:**
    * Internet -> Distribución de contenidos a coste cero
    * Dificultad para eliminar material. Protección a la intimidad
    * Gestión de derechos de autor
* 3. **Nacimiento de una sociedad de la información**
    * Democracia digital -> Voto electrónico
    * ANonimato + confidencialidad + auditabilidad

## 3. Situación Actual
* Los protocolos de red más usados no fueron diseñoados teniendo en cuenta las necesidades de seguridad actuales
* El diseoñ de nuevos protocolos se hace bajo grandes presiciones políticas y emrpesariales -> Neutralidad de Red
* Muchos probllmeas de seguridad alforan cuando lso sistemas están desplegados

## 4. La responsabilidad de descentralización

> Internet es un sistema descentralizado:
Cada uno se hace responsable sobre el trozo (grande o pequeño) de internet que controla

* **Problemas**:
    * CUalquier computadora puede ser secuestrada y empleadad para producir daños -> **Zombie**
    * Un usuario sin la formación adecuada no puede ejercer esta responsabilidad
    * La deficiencia de cadlidad de algunos sistemas operactivos domésticos ha agravado al situación

![alt text](image.png)

> Conclusiones:

* Internet en si misma es un sistema que nadie controla en su totalidad
    * Esi nsegura por naturaleza
    * No es malo que sea insegura
    * La seguridad se consigue dia a dia con un proceso de vigilancia constante
    * Asegurdad nnuestros sistemas constribuye a hacer una internet más segura
        * Bloqueando ataques externos
        * Evitando que desde nuestros sistema hagan ataques al exterior

## 5. Arquitectura de red

### Arquitectura de seguridad OSI

> Tarea del administrador de seguridad
* **Ciclo de Deming**:
    * Planificación (analisis de amenazas, vulnerabiliades y riesgos)
    * Acción (implementación de productos y políticas)
    * Control ( monitoreo , auditoria)
    * Ajuste (correción de erronres)

* **Necesidades**:
    * Definir de forma sistemática lso requisitos de seguridad

* **Amenaza**:
    * Posibilidad de violación de la seguridad cuando se da una circunstancia capaz de causar un perjicio

* **Ataque**
    * Asalto a la seguridad derivado de una amenaza inteligente
    * Acto deliberado para eludir los servicios de segurdidad
    * Encamindo a violar la polictica de seguridad de un sistema

* **Atauqe a la seguridad**
Cualqueir acción que comprometa la seguridad de una organización
    * Activo o pasivo
    
* **Mecanismos de seguridad**
    * Diseñado para prevenir, detectar o restablecerse de un ataque
    * Pueden ser especificos de alguna capa de protocolo o generales

* **Servicio de seguridad**
    * Servicio que mejora la seguridad de los sistemas de transferencia y procesamiento de datos
    * Hace uso a uno o más mecanismos

### Ataques pasivos a la seguridad

* Se producen den forma de escucha
* El ataque no interfiere al sistema -> Muy dificiles de detectar

* **Tipos**:
    * Obtención y análisis de l contenido de los mensajes
    * Analisis del trafico
        * Numero de mensajes, tamaño, origen y destino de los mismo
    * Uso de canales laterales
        * Perturbaciones electromagneticas , acusticas y termicas, variaciones de consumo electrico , timepo empleado en realizar operaciones
    * Prevención
        * Protección de los medios fisicos de tranasmisión
        * Empleo de técnicas de cifrado
### Ataques activos a las eguridad

* Modificación del flujo de datos
* Inserción de flujos falsos

* Tipos:
    * Suplantación de la identidad . Una entidad finde ser otra
    * Repetición: Se capturan datos de una transmisión legiitcma y se inyectan de neuvo en el sistema
    * Modificación de mensajes: Se intercepta un mensaje antes de que lcance su destino y luego se hace llegar modificado
    * Interrupción de servicio. Impide el uso o gestión de las utilidades de comunicación
* SOn relativamente fáciles de detectar y muy dificiles de prevenir 

### Servicios de seguridad
* Servicio de proceso o comunicación proporcionado por un sistema para garantizar algún tipo de protección para uno o más de sus recursos
* Implementan las politicas de seguridad
* Son implementados por mecanismos de seguridad

### Servicios de Seguridad seg´un la recomendaci´on X.800

* **Autentificación**
    * De las entidades de origen / destino
    * Del origen de los datos
* **Control de acceso**
* **Confidencialidad**
    * De la conexi´on.
    * No orientada a la conexión
    * De campos seleccionados.
    * Del flujo de tr´afico.

* **Integridad de los datos**
* De la conexión con recuperación.
* De la conexiónn sin recuperación.
* De la conexión de campos
seleccionados.
* No orientada a la
conexión.
* No orientada a la conexión de campos seleccionados.

* **No repudio**
    * Origen.
    * Destino

## 6. Protocolos de comunicación
* Un protocolo es un conjunto de reglas que permite la comunicación entre dos o más agentes
* Especifica cómo se construyen los mensajes, cómo se interpretan, y
qué mensajes pueden enviarse en cada instante
* Para simplificar su dise˜no se organizan en capas de abstracción
* Cada capa se comunica con la superior e inferior.
![alt text](../imagenes/nw.png)

### IPSec

> Protocolo IPSec
* Proporciona seguridad a nivel IP
* Servicios
    * Autentificaci´on.
    * Confidencialidad
* Permite tambi´en gestionar las claves p´ublicas.

> Aplicaciones
* Creación de redes privadas virtuales (VPN).
* Acceso remoto seguro a la red de una compañía desde cualquier
punto de Internet
* Inclusión de servicios de seguridad al contenido de los paquetes en
conexiones normales.