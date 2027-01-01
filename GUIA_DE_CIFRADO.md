# Seguridad del portátil: de la celda NAND a LUKS2

> [!NOTE]
> **Objetivo del proyecto:** Bueno, básicamente la idea de este proyecto es lograr conseguir la mayor seguridad posible respecto a robos, privacidad, accesos forzosos.

---

## Modelo de amenaza

Antes de avanzar a lo técnico debemos fijar **qué cubre y qué no** este proyecto; para ello usaremos un **modelo de amenaza**. Este modelo de amenaza será un panorama de lo que este proyecto protege, *¿por qué?*, y bajo qué circunstancias.

Existen **4 preguntas fundamentales** que todo buen modelo de amenazas debe responder.

### What are we working on? *(¿En qué estamos trabajando?)*

Esta documentación se centra en cómo **blindar un portátil** frente a robos, intentos de acceso físico sin permiso, acceso intrusivo a datos de la partición principal con el equipo apagado y análisis forense del `SSD`. El sistema es un portátil con **dos particiones**:

1. **Principal:** con `LUKS2` + **cabecera `USB`** *(con una `USB` de respaldo)* + **`TRIM` apagado**.
2. **Señuelo público:** contiene dos usuarios: **A.** *Admin* con permisos y con contraseña de `32 bytes`. **B.** *Usuario invitado* sin contraseña, sin permisos. **`TRIM` encendido** para el recolector de basura.

Con el **equipo apagado** su sistema principal queda protegido; con el **equipo encendido sin la cabecera**, el equipo entrará en el sistema operativo señuelo (`Windows 11` en este caso) y su sistema principal queda protegido. Una vez dentro de su sistema principal, el modo suspendido o activo queda a responsabilidad del usuario; el cifrado del disco y esta documentación no cubren estos aspectos por ahora.

Queda **fuera del alcance** la **coacción física** *(que alguien lo obligue a dar su clave y su `USB`)*, el **borrado del disco** *(para más información, ve a la sección 11 de esta documentación)* y el **malware/rootkit con el sistema desbloqueado**.

```mermaid
flowchart TD
    AF["atacante físico"] --> PC["pc"]
    AR["atacante remoto"] -.->|fuera de alcance v1.0| PC
    PC --> SSD["ssd"]

    SSD --> USB["acceso con cabecera usb"]
    USB --> LUKS["cifrado LUKS2"]
    LUKS --> VER["verificación de contraseña"]
    VER --> DESC["descifrado"]
    DESC --> P1["partición 1"]
    P1 --> TD["trim desactivado"]
    P1 --> SP["sistema principal"]

    SP --> A1(("sesiones y cuentas / llaves SSH y GPG"))
    SP --> A2(("proyectos en desarrollo"))
    SP --> A3(("fotos y videos privados"))
    SP --> A4(("documentos importantes"))

    SSD --> P2["partición 2"]
    P2 --> SS["sistema señuelo (quemado)"]
    P2 --> TA["trim activado"]
    SS --> UD["usuarios disponibles"]
    UD --> INV["invitado, sin contraseña ni privilegios"]
    UD --> ADM["administrador contraseña de 32 bytes"]
    INV --> CAP["capturas de pantalla automatizadas"]
```

**Se asume equipo apagado (no suspendido).**

> [!NOTE] Nota 1 — remoto
> **Fuera de alcance `v1.0`:** con el SO encendido y desbloqueado los datos están descifrados y accesibles para quien ejecute código o robe sesión. Queda como responsabilidad del usuario *(firewall, servicios mínimos, actualizaciones)* y línea futura posible *(`sandboxing`/VM desechable)*.

<!-- -->

> [!NOTE] Nota 2 — señuelo
> Queda en el usuario final la decisión de agregar o no documentos señuelo o fotos falsas para confundir al atacante; sin embargo, se debe tener en cuenta el espacio para que el **recolector de basura** tenga sus bloques limpios y no sature el disco, dado que usa solo el espacio de la **partición 2**.

### What can go wrong? *(¿Qué puede salir mal?)*

1. El atacante puede implantar *malware* en la parte no cifrada *(señuelo o arranque)* que espere hasta que el usuario arranque con el `USB` e inicie sesión, para capturar la *passphrase*. **Consecuencia:** si la obtiene, accede a la partición 1 *(**confidencialidad**)*.
2. El atacante podría robar el PC y el `USB` con la cabecera e intentar un **ataque *offline*** contra la *passphrase* (`Argon2id`). **Consecuencia:** si la obtiene, lee los datos de la partición 1.
3. Con acceso físico se puede **formatear el disco** *(desde el admin del señuelo o arrancando otro medio)*; desde Windows solo el admin, no el invitado. No compromete los datos *(confidencialidad)*, pero sí deja libre el PC y se pierde el acceso a los datos *(**disponibilidad**)*.
4. La contraseña de una cuenta local de Windows se puede saltar (*bypass*) si se logra arrancar desde otro medio, obteniendo acceso al admin del señuelo y desde allí hacer cambios en el señuelo o habilitar el punto 1.
5. El hecho de que esté cifrado no garantiza que el atacante no pueda modificar o alterar el cifrado: **`XTS` no autentica**, así que modificar bloques produce corrupción parcial o total *(o reemplazarlos por copias viejas)* sin aviso criptográfico. **Consecuencia:** **integridad/disponibilidad**.
6. Pérdida o daño del `USB` de la cabecera: quedamos sin acceso a la partición 1 *(**disponibilidad**)*.

### What are we going to do about it? *(¿Qué vamos a hacer al respecto?)*

1. Activamos el **`Secure Boot`**, después de la instalación, para que no se ejecute ninguna cadena de arranque que no esté firmada. Se conservan las llaves de Microsoft para que arranquen Windows 11 y la GPU, así que también se confía en cualquier binario EFI firmado por Microsoft *(como un `shim` de otra distribución)*. **Se asume el riesgo**.
2. La **contraseña debe de ser segura** para que aun el `USB` no sirva de mucho por sí solo.
3. No se pierde el acceso a los datos por el **respaldo** *(el respaldo restaura archivos, no el disco ni la cabecera)*.
4. Como el señuelo está quemado, no gana datos de la partición 1. **Se asume el riesgo**; queda en decisión del usuario la opción de blindar medianamente el Windows señuelo, pero debe tener en cuenta que ese espacio se usa para el recolector de basura (*Garbage Collector*).
5. `XTS` no autentica; **se acepta el riesgo**: `Btrfs` detecta corrupción con *checksums* *(alteraciones ingenuas, no un rollback coherente)* y hay respaldos *(existe una forma de colocarle una huella digital al disco, pero todavía no se ha decidido porque es muy experimental)*.
6. Se recomienda tener **2 `USB`**, uno principal y uno de respaldo.

### Did we do a good enough job? *(¿Hicimos un trabajo suficientemente bueno?)*

Estado actual: **Planificado, no probado.**

- Arrancar **sin el `USB`** → entra al señuelo.
- Arrancar **con `USB` + *passphrase*** → abre la partición; con *passphrase* incorrecta → no.
- El disco **no muestra cabecera `LUKS`** *(la cabecera está en el `USB`)*.
- `Secure Boot` activo y la `UKI` firmada arranca (`sbctl status`).
- En Arch, `TRIM` no está activo (`findmnt -o OPTIONS`).
- El clon del `USB` abre; `restic`/`rclone` restaura un archivo.
- **Cuándo se revisa el modelo:** si cambia la arquitectura o el alcance.

## Equipo: portátil personal

- **Memoria RAM:** `16 GB`.
- **Almacenamiento:** `512 GB SSD M.2 PCIe Gen4 NVMe`.
- **Sistema operativo de fábrica:** Windows 11.

Ficha de hardware detallada omitida a propósito en la versión pública.

---

> **Hipótesis descartada**
>
> *"En el plan que vamos a ejecutar es importante primero saber todo lo necesario sobre el disco, en este caso, `"512 GB SSD M.2 PCIe Gen4 NVMe"`, necesitamos analizar el chip del disco para ver qué tan viable es decirle al chip que ignore el tamaño de la partición seleccionada."*  (el controlador solo ve datos crudos LBA y no sabe de particiones; además, no es viable reprogramar el firmware del SSD porque es cerrado y firmado)

El disco es `512 GB SSD M.2 PCIe Gen4 NVMe`. Pero aparte de eso toca investigar qué tipo de celda tiene: **`SLC`** sería óptimo pero muy raro. Una celda **`SLC`** es mucho mejor ya que los discos SSD no tienen vida ilimitada; la celda `SLC` almacena **un bit por transistor**, lo que alarga la vida útil y la hace más confiable. Por el contrario, la **`MLC`** almacena hasta **dos bits por celda** a costa de mayor latencia y de acortar su vida útil: **el desgaste viene de los ciclos `P/E` (*program/erase*), que dañan la capa de óxido de túnel y desplazan el voltaje de umbral de la celda**. Si es **`TLC`**, se almacenan **3 bits por celda**, con aún más latencia y menos vida útil. También existen las **`QLC`**, de **4 bits por celda**, que aplican un proceso interesante, medio trampa:

> "Casi todos los SSD TLC y QLC modernos hacen trampa de forma inteligente: reservan una parte del disco y la operan temporalmente en modo SLC (1 bit por celda) para que las escrituras vuelen, y luego, cuando el PC está tranquilo, reacomodan esos datos en modo TLC/QLC."
>
> "Se sabe que los SSD basados en SLC son más confiables y tienen una esperanza de vida más larga que los SSD basados en MLC, pero a un costo de fabricación más alto. Por lo tanto, la mayoría de los SSD públicos en general están basados en MLC o TLC, y solo los SSD profesionales están basados en SLC."[^1]

<!-- -->

> [!NOTE] Ojo: esa cita es de `2014`
> Los números de Goossaert quedaron viejos. Hoy el `SLC` prácticamente desapareció (solo nichos empresariales y la caché `pSLC`), y tanto consumo como empresa usan **`3D TLC`/`eTLC` con caché `pSLC`** (y `3D QLC` en los más baratos). Las páginas físicas actuales rondan los **`~16 KB`** y los bloques de borrado van de cientos a más de mil páginas.

*En la vida práctica esto no nos debería de importar, pero sí es bueno tenerlo en cuenta para así poder tener en mente si sería mucho mejor comprar otro o, cuando se compre uno, mirar bien las especificaciones.*

---

A continuación tenemos la arquitectura de los discos SSD y cómo funcionan:[^1]

![Diagrama de la arquitectura interna de un SSD: controlador, búfer de RAM, canales y paquetes de memoria flash NAND](imagenes/arquitectura-ssd.png)

> [!NOTE]
> **Dato curioso:** Los discos SSD guardan un poco de espacio de reserva dado que no pueden borrar bit por bit sino bloque por bloque; si se requiere reemplazar algo, se reemplaza la página por una nueva y se elimina la otra, pero no lo hace al instante: primero la marca como inválida y allí es cuando se ocupa ese espacio reservado.

Ahora vamos a lo importante, los chips y cómo se comunica el controlador con el procesador a través del **FTL**, capa de traducción flash.

El **Flash Translation Layer** es súper importante porque cumple dos funciones que en este proyecto son vitales para la seguridad del sistema encriptado; las funciones son: **mapeo de bloques lógicos** y **recolección de basura**.[^2]

En la que nos vamos a concentrar es en la primera, **mapeo de bloques lógicos**: esto es básicamente recibir las direcciones del bloque lógico desde el espacio del *host* a direcciones de espacio en el bloque físico, que es el espacio en la memoria `NAND` flash física, y esa tabla se almacena en la memoria `RAM` para mayor velocidad de acceso, pero igual se hace un tipo *"respaldo"* en flash por si existiera algún fallo;[^3] ahora, modificando el `FTL` podríamos controlar todo el mapeo lógico y el físico, pero lastimosamente las empresas controlan todo esto y no dejan que uno modifique el `FTL` sin el riesgo de dañar el disco con solo un error, por cuestiones de **firmware cerrado y firmado**; solo se podría en discos `Open-Channel`/`ZNS NVMe` *(empresariales)*, no es nuestro caso, así que en realidad para ocultar una partición, que es lo que queremos hacer, necesitaremos escoger un camino diferente dadas las limitaciones.

Ya abordada la primera función del `FTL` viene ahora la segunda, **Garbage Collection**, será importante por cómo maneja todo lo que borramos o sobreescribimos. Antes de entrar en detalles es importante mencionar que **en un SSD lo que se borra no se borra al instante, solo queda marcado como basura o inválido**. Para entender el recolector hay que entender cómo se **mapea** lo lógico a lo físico. En teoría existen tres esquemas:[^2][^4]

- **Page-level-mapping (mapeo por página):** cada página lógica puede vivir en cualquier página física, así que la tabla necesita una entrada por página. Es flexible y soporta escrituras aleatorias sin mover bloques enteros, pero gasta mucha RAM porque la tabla tendría que guardar la posición individual de cada página suelta.
- **Block-level-mapping (mapeo por bloques):** la tabla mapea bloque lógico → bloque físico conservando el offset dentro del bloque. La tabla es diminuta, pero una actualización obliga a reescribir el bloque entero, lo que castiga las escrituras pequeñas; en la práctica no se usa puro.
- **Hybrid / log-block-mapping (mapeo híbrido):** los datos normales se mapean por bloque, pero las escrituras nuevas caen en unos **bloques de borrador** (*log blocks*) que sí usan tabla por página. El recolector guarda en ese borrador el archivo que modificamos de dos maneras, uno inválido y uno actualizado o válido: así es el proceso cada que se modifica un archivo. La cosa es que el archivo está en un bloque con más archivos; entonces, cuando se acaban los borradores, el controlador de basura agarra el archivo actualizado y los demás archivos del bloque y los condensa en un bloque limpio, y aplica una descarga donde deja el bloque original y los borradores como bloques limpios en la bodega para el uso. Es el esquema que usan los SSD comerciales, así que es el que vamos a usar en el resto del documento.

> [!TIP] Conclusión sobre el SSD
> Ya explicado el funcionamiento de un disco SSD por dentro, la pregunta es: **¿Para qué sirvió todo esto?** Aquí viene un detalle interesante: si nos fijamos bien, el recolector de basura no borra al instante los archivos, solo los marca como inválidos y los borra cuando ya el espacio está lleno, ya que si borrara siempre el disco se quemaría porque son descargas eléctricas de 1000 páginas aprox. y solo para borrar un `archivo.txt`; por ende siempre quedan copias de lo inválido, de lo "borrado", lo que nos da a entender una cosa: **¿dónde queda la privacidad ante una inspección forense?**, un gran problema porque si no podemos borrar algo al instante porque quemaríamos el disco, tampoco podemos controlar el recolector de basura por lo mismo que no podemos controlar el FTL, las empresas no nos lo permiten. **¿Cómo aseguraremos nuestros datos?** Simple: encriptando desde un inicio todo, incluso los archivos inválidos; así no dañamos el disco y a su vez tampoco comprometemos nuestra privacidad, **básicamente no podemos quemar nuestra basura, pero sí la podemos proteger, triturar, cifrar.**

---

## CIFRADO DEL DISCO

Bueno, llegamos a lo interesante de los discos: el cifrado, ocultar lo de adentro, que nadie distinga qué tenemos y qué no, ni tampoco pueda acceder a ello.[^5][^6]

Ya repasado cómo es la arquitectura de un disco adentro, quién manda a quién y cómo funcionan sus partes, es momento de aplicar los conocimientos tomando ciertas decisiones de peso para lo que sería la seguridad y privacidad de nuestro disco.

### 1_TRIM

`TRIM` es **🟡"el funcionamiento donde la capa superior (por ejemplo, el sistema de archivos) informa al dispositivo qué sectores ya no se utilizan (ya no contienen datos válidos) y ese dispositivo no necesita mantener el contenido de los datos."**[^7] Lo atrayente de `TRIM` es que lo que se descarte con él es casi imposible de recuperar, exceptuando algunos datos de los chips NAND; pero ojo, toca matizar esto: `TRIM` **no es un borrado seguro** ni escribe ceros. `TRIM` funciona de la siguiente manera: le dice al dispositivo que ese rango ya no está en uso y el **FTL** quita el mapeo lógico de la tabla al instante, lo que complica la recuperación por software, pero los datos siguen en la celda/página física hasta que el recolector de basura (*Garbage Collector*, `GC`) haga el borrado del bloque (*erase*) y la reescriba; como vimos arriba, borrar implica no solo borrar una página sino 1000 aprox. Como toda herramienta, `TRIM` tiene su ventaja (alimenta al recolector de basura y complica recuperar archivos por software) y su desventaja, que fue vital en la decisión de si incorporar `TRIM` o no al proyecto.

Ya vimos de forma muy resumida cómo funciona `TRIM`, la pregunta es: *¿dónde está la desventaja?* Como vimos en la definición, **"...informa al dispositivo qué sectores ya no se utilizan..."**, esto es una desventaja en nuestro caso, ya que nuestro disco va a ser cifrado. Usar `TRIM` sería una desventaja brutal en cuestiones de privacidad, porque `TRIM` marcaría qué partes del disco están ocupadas y cuáles no; por el contrario, sin `TRIM` solo aparecería un bloque negro, que no se distingue cuáles son datos aleatorios y cuáles datos cifrados. Sacrificamos ese aviso al SSD, sí, pero en este caso no se siente como un sacrificio real, dado que cuando borramos un archivo no es nuestro archivo legible: es ruido cifrado con `AES-256` usando `LUKS`[^8]. Y no hay una llave por archivo: hay una sola *volume key* para todo el volumen, que en reposo viaja cifrada en la cabecera `LUKS2` (en el USB externo) y mientras el sistema está desbloqueado vive en la RAM. *(Eso lo veremos más adelante, en `LUKS2` y en `RAM`/`Cold Boot`.)*

Ahora, en Linux existen dos formas de enviar `TRIM` al disco:[^18]

- **`discard` continuo (`mount -o discard`):** el sistema de archivos avisa al dispositivo en cada borrado, apenas se liberan los bloques.
- **Periódico (`fstrim` / `fstrim.timer`):** recorre el sistema de archivos montado cada cierto tiempo (por defecto una vez por semana en `systemd`) y manda `TRIM` de todo el espacio libre, como hace la optimización programada de unidades en Windows.

En Arch, con `TRIM` desactivado, no usamos ninguna de las dos. Además, tenemos un seguro extra por diseño: **`LUKS` / `dm-crypt` bloquea `TRIM` por defecto**.[^19] Aunque el sistema de archivos de arriba mande `TRIM`, dentro de `LUKS2` esa orden no sale al disco físico salvo que se habilite explícitamente con `--allow-discards` al abrir el volumen (o `discard` en `crypttab`). En nuestro diseño no se habilita, así que `TRIM` queda desactivado de verdad desde la capa de cifrado, no solo por no montar con `discard`.

> [!NOTE] Nota
> En Windows sí se dejará activado, para que el disco no se ahogue; solo se desactiva en la partición de Arch.

---

A continuación un diagrama de la explicación anterior:

```mermaid
flowchart TD
    A["Se borra un archivo en el SSD (512 GB NVMe)"] --> B{"¿Cómo actúa TRIM en el proyecto?"}

    B -- "Windows 11 (TRIM Activado)" --> C["Informa al FTL qué sectores ya no se usan"]
    C --> D["Tabla Lógica (FTL): Borra entrada al instante (Irrecuperable por software)"]
    C --> E["Celda Física (NAND): Datos esperan al Garbage Collector (~1000 págs/bloque)"]
    E --> F[("Recarga la bodega de bloques limpios (El SSD no se ahoga)")]

    B -- "Error evitado: Si activáramos TRIM en Arch" --> G["El FTL libera el mapeo lógico del rango (no escribe ceros)"]
    G --> H["Fallo de privacidad: Delata qué partes del disco están ocupadas y cuáles no"]

    B -- "Arch Linux + LUKS (TRIM Desactivado)" --> I["NO informa al FTL qué sectores quedaron libres"]
    I --> J["Lo borrado es ruido cifrado AES-256 (volume key cifrada en la cabecera USB)"]
    J --> K["Vista Forense: Bloque 100% negro uniforme (Indistinguible de datos aleatorios)"]

    F -. "Comparte bodega física con" .-> K

    style G fill:#2d6a4f,stroke:#52b788,color:#ffffff
    style H fill:#7f1d1d,stroke:#ef4444,color:#ffffff
    style K fill:#111827,stroke:#9ca3af,color:#ffffff
    style F fill:#1e3a5f,stroke:#3b82f6,color:#ffffff
```

---

### 2._Ruido en el disco

Esta sección es súper importante en lo que sería ocultar el disco camuflándolo con el ruido, para que cuando escaneen el disco no puedan diferenciar: *¿dónde empieza el ruido?, ¿dónde termina?, ¿dónde empieza mi sistema?, ¿dónde termina?*, esto es vital para la privacidad del mismo, pero ¿entonces?

#### ¿Cómo lo hacemos?

> [!WARNING] Regla antes de empezar
> Para poder lograrlo es muy importante **no usar el disco ni guardar nada antes**, ya que eso complicaría la instalación, por culpa de la **bodega oculta** *(que ya vimos arriba en cómo funciona la recolección de basura y los dos métodos)*; como lo que estamos haciendo es de seguridad, privacidad, puede que aún queden registros de algunos usuarios o contraseñas importantes.[^9][^10]

Una vez asegurados de que no existe registro de uso, ni tampoco archivos importantes, entonces procedemos.

#### 1._Sobreescritura

La sobreescritura nace como la solución a la **remanencia**:

> *"Un método común utilizado para la remanencia de los datos es escribir sobre los medios de almacenamiento con nuevos datos. Esto a menudo se llama **limpiar** o **triturar** un disco o archivo, por [analogía](https://en.wikipedia.org/wiki/Analogy "Analogía") a los métodos comunes de [destrucción](https://en.wikipedia.org/wiki/Paper_shredding "Trituración de papel") de [medios](https://en.wikipedia.org/wiki/Paper_shredding) de [impresión](https://en.wikipedia.org/wiki/Paper_shredding), aunque el mecanismo no tiene similitud con estos."*
>
> ---
>
> *"La sobreescritura es generalmente un método aceptable de limpieza, siempre y cuando los medios de comunicación sean escribibles y **no dañados**."*[^11]

En la práctica, la remanencia de datos nuestros no nos resulta un problema porque el equipo es nuevo y no le guardamos nada antes (solo trae el Windows de fábrica). Ojo con el detalle técnico: escribir sobre todo el rango `LBA` **no toca el 100% de las celdas físicas** del SSD —no alcanza el *over-provisioning* (la bodega de reserva del **FTL**) ni bloques reasignados—, por lo que físicamente solo minimiza la remanencia;[^23] pero en nuestro caso cumple de sobra, porque en esa reserva no hay secretos nuestros y lo que buscamos es llenar de ruido uniforme toda la parte visible (`LBA`). Lo único que llegó a ser una preocupación al principio fue lo siguiente:

> *"El problema es especialmente significativo en las unidades de estado sólido (SSD) que dependen de tablas de bloques malos reubicadas relativamente grandes. Los intentos de contrarrestar la remanencia de los datos mediante la sobreescritura pueden no tener éxito en tales situaciones, ya que los restos de datos pueden persistir en tales áreas nominalmente inaccesibles."*[^11]

**Las celdas de los discos se jubilan**: cuando una celda física del disco empieza a fallar por desgaste, el **FTL** copia sus archivos en un bloque sano y mete el bloque dañado en una lista negra *(bad blocks table)*; ninguna sobreescritura por software puede tocar jamás un bloque dañado, jubilado.

En este caso no se tiene esa preocupación al inicio porque el disco es nuevo: aunque traiga bloques malos marcados de fábrica, esos nunca se usaron ni tienen nada nuestro adentro. Pero **¿cuando las celdas comiencen a dañarse con el uso?** Simple, seguimos el mismo principio: *"...básicamente no podemos quemar nuestra basura, pero sí la podemos proteger, triturar, cifrar..."*; los bloques que se encuentren en celdas jubiladas tampoco servirán para nada, porque también estarán cifrados con `AES-256`, cuya *volume key* vive cifrada en la cabecera `USB` cuando el equipo está apagado *(lo veremos más adelante)*.

El **RNG incorporado del kernel de Linux**, ese es el único responsable de llenar nuestro disco de puro ruido. El **RNG** usa a `BLAKE2s`[^12] y a `ChaCha20` para así llenar el disco: `BLAKE2s` recoge una semilla de la entropía, de todo el caos eléctrico, se la pasa a `ChaCha20`, y `ChaCha20` ordena los datos en una matriz de **16 palabras de 32 bits**: 4 constantes, 8 de clave y 4 de contador/nonce. Gracias a ese contador, aunque parta de la misma recolección de entropía de `BLAKE2s`, no se repite ningún bloque, todos salen diferentes al anterior, y así produce **datos pseudoaleatorios criptográficamente seguros**.[^13] Existen otras opciones como cifrar `/dev/zero` con una clave aleatoria, pero como bien dice la misma página de Arch Wiki, hoy en día no existe ninguna ventaja sobre **RNG** y de hecho existe un riesgo de que se guarde la clave en algún lugar por accidente.

> *"En el pasado, cuando el generador de números aleatorios del kernel era lento, una alternativa común para la generación de datos pseudoaleatorios era usar un flujo de datos cifrado, como mediante el cifrado `/dev/zero` con una clave aleatoria. Si bien esto debería ser seguro en teoría, ya no presenta ninguna ventaja sobre el nuevo generador de números aleatorios más rápido del kernel, y existe el riesgo de que la clave temporal se pueda guardar accidentalmente en algún lugar."*[^10]

---

### 3._Cifrado del disco

Primero necesitamos saber cómo funciona el cifrado, en este caso `AES-256`;[^14] el cifrado en términos simples se puede entender de la siguiente forma:

> [!TIP]
> **Analogía de transformación:** Imaginemos que tenemos un dato o letra `'p'`, necesitamos que el acceso a ella sea complejo, **¿qué hacemos?**, simple: cambiamos la forma en la que se representa esta `'p'`, hacemos que la representación de `'p'` no sea `'p'`, sino más bien `'k'`, y a su vez la representación de `'k'`, que representa a `'p'`, sea `2`, y a su vez dos lo multiplicamos por `8`, pasando a ser `16`, a `16` lo elevamos al cuadrado que resultaría en `256`. Vieron, `'p'` ya no es representada por `'p'`, la representación se convirtió en:
>
> `p -> k -> 2 -> 16 -> 256`

Para encontrar `'p'` de nuevo tendríamos que hacer una operación al inverso de todo, pero entonces **¿dónde está la seguridad y de dónde sale la llave?** Aquí toca separar bien la **jerarquía de claves** para no mezclar qué hace el kernel, qué guarda `LUKS2` y qué introduce el usuario:[^20]

- **Creación (`cryptsetup` + RNG):** el **RNG del kernel (`ChaCha20`)** genera la ***volume key*** (la llave real que cifra los bloques del disco), y `cryptsetup` la guarda cifrada dentro de un ***key slot*** en el *header* (cabecera) de `LUKS2`.
- **Desbloqueo (usuario):** el usuario **no** introduce la *volume key*; aporta su ***passphrase*** → pasa por **`Argon2id`** → genera una **clave derivada** → desencripta el ***key slot*** del *header* → y así obtiene la ***volume key***.

Ya con la *volume key*, las sub-claves tampoco salen directamente del **RNG**: salen del ***key schedule*** (*expansión de clave*) de `AES-256`,[^21] que a partir de esa llave deriva **15 sub-claves distintas**, una inicial (para un `AddRoundKey` previo) y una diferente para cada una de las **14 rondas**. Y ojo, una ronda de `AES` **no es solo un `XOR` con la sub-clave**; cada ronda encadena cuatro transformaciones sobre el bloque, salvo la ronda final (`14`) que omite `MixColumns`:[^15][^21]

- **`SubBytes` (*S-Box*):** sustitución no lineal de cada byte usando una caja de sustitución (*S-Box*).
- **`ShiftRows`:** desplazamiento/rotación cíclica de las filas de la matriz.
- **`MixColumns`:** mezcla de los bytes dentro de cada columna (se ejecuta en las rondas `1` a `13`; **la ronda final omite `MixColumns`**).
- **`AddRoundKey`:** fusión (`XOR`) de los bits del estado *(ejemplo `110`)* con los bits de la sub-clave de la ronda correspondiente *(ejemplo `001`)*, lo cual nos entrega el **mismo tamaño exacto pero transformado** *(ejemplo `111`)*.

> [!IMPORTANT] Estructura del bloque en `AES-256` y aceleración `AES-NI`
> Esto lo hace `AES-256` en una **matriz de 4×4 bytes (16 bytes)**, en exactas **14 rondas por bloque**.[^15] Aunque suenen a muchas operaciones por cada `16 bytes`, nuestro **procesador** soporta **`AES-NI`** y acelera `AES` directamente en hardware, por lo que el coste de `AES-256-XTS` en rendimiento es casi nulo.[^20][^22]

A continuación un diagrama de flujo del proceso de cifrado `AES-256`:

```mermaid
flowchart TD
    RNG["RNG del kernel (ChaCha20)"] -- "Genera Volume Key y cryptsetup la cifra en" --> KS["Key Slot del header LUKS2"]
    U["Usuario: Passphrase -> Argon2id -> Clave derivada"] -- "Desencripta el Key Slot" --> KS
    KS -- "Obtiene" --> K["Volume Key"]

    A["Dato o bloque original: Matriz 4x4 (16 bytes, ej: 'p' = 110)"] --> C["AddRoundKey inicial (XOR con Sub-clave 0)"]
    K --> KE["Key Schedule de AES-256: deriva 15 sub-claves (1 inicial + 14 de ronda)"]
    KE --> C

    C --> R["Rondas 1 a 13: SubBytes (S-Box) -> ShiftRows -> MixColumns -> AddRoundKey"]
    KE -- "Sub-claves 1..13" --> R
    R --> R14["Ronda 14 (final, sin MixColumns): SubBytes -> ShiftRows -> AddRoundKey (ej: 110 XOR 001 = 111)"]
    KE -- "Sub-clave 14" --> R14
    R14 --> OUT["Bloque cifrado AES-256 en el SSD (Mismo tamaño exacto: 16 bytes transformados)"]

    OUT --> Q{"¿Hacer la operación al inverso?"}
    Q -- "Sin la Volume Key (Atacante)" --> NO["Sin las sub-claves no puede deshacer AddRoundKey; recuperar la clave exige fuerza bruta (~2^256)"]
    Q -- "Con la Volume Key vía Passphrase -> Argon2id -> Key Slot (Usuario)" --> SI["Operación inversa exacta: 256 -> 16 -> 2 -> k -> p"]

    style RNG fill:#1e3a5f,stroke:#3b82f6,color:#ffffff
    style K fill:#1e3a5f,stroke:#3b82f6,color:#ffffff
    style R fill:#4c1d95,stroke:#8b5cf6,color:#ffffff
    style R14 fill:#4c1d95,stroke:#8b5cf6,color:#ffffff
    style OUT fill:#111827,stroke:#9ca3af,color:#ffffff
    style NO fill:#7f1d1d,stroke:#ef4444,color:#ffffff
    style SI fill:#2d6a4f,stroke:#52b788,color:#ffffff
```

---

Bueno, ya sabemos cómo funciona el cifrado del disco: asignaremos **`120 GiB` para Windows / `356 GiB` para Arch** (`120 + 356 = 476 GiB`, dentro de los `~476,9 GiB` útiles del SSD), y en Windows tendremos `TRIM` activado. Si Windows 11 y lo que reserva para el sistema ocupan aproximadamente `39` a `46 GiB`, entonces quedan libres `74` a `81 GiB` (`120 − 46 = 74`; `120 − 39 = 81`), lo que nos deja **un colchón de `~74` a `81 GiB` para que el recolector de basura tenga de dónde sacar bloques limpios sin ahogarse**.

Ahora, `AES-256` por sí solo cifra bloques de `128 bits` (`16 bytes`) y tenemos que cifrar un disco de `356 GiB`: **el `256` es el tamaño de la llave, no del bloque** *(el bloque mide `16 bytes` en todo `AES`, sea `128`, `192` o `256`)*. El problema de usar `AES` solo en modo `ECB` es que **filtra patrones**.

> *"the disadvantage of this method is a lack of diffusion, wherein it fails to hide data patterns when it encrypts identical plaintext blocks into identical ciphertext blocks."*[^16]

Aquí vemos un ejemplo gráfico de cómo este método resulta inefectivo ocultando patrones.

---

[![Tux original](https://thumb.wikimedia.org/wikipedia/commons/thumb/3/35/Tux.svg/250px-Tux.svg.png?utm_source=en.wikipedia.org&utm_campaign=parser&utm_content=thumbnail)](https://en.wikipedia.org/wiki/File:Tux.svg)

Imagen original

[![Tux cifrado en modo ECB: el patrón sigue visible](https://thumb.wikimedia.org/wikipedia/commons/thumb/9/96/Tux_encrypted_ecb.png/250px-Tux_encrypted_ecb.png?utm_source=en.wikipedia.org&utm_campaign=parser&utm_content=thumbnail)](https://en.wikipedia.org/wiki/File:Tux_encrypted_ecb.png)

El uso del `ECB` permite discernir fácilmente los patrones.

[![Tux cifrado en modo CTR: el patrón desaparece](https://thumb.wikimedia.org/wikipedia/commons/thumb/0/00/Tux_encrypted_ctr.png/250px-Tux_encrypted_ctr.png?utm_source=en.wikipedia.org&utm_campaign=parser&utm_content=thumbnail)](https://en.wikipedia.org/wiki/File:Tux_encrypted_ctr.png)

---

La solución encontrada al problema es **`XTS`**. Cabe recalcar que `XTS` no reemplaza a `AES-256` sino que **trabajan juntos**: con la llave de `512 bits` que nos da el kernel, se parte a la mitad y genera **2 llaves**; la **llave 1** va a cifrar nuestros datos mientras que la **llave 2** cifra el ***tweak*** *(el número de sector / data unit number)*, y ese resultado se aplica con `XOR`; dentro del sector de `512 bytes`, el *tweak* se va multiplicando por `α` en `GF(2^128)` para cada bloque de `16 bytes`.[^17]

Las consecuencias prácticas son dos: **sectores distintos cifran distinto el mismo texto plano** *(así desaparece el patrón de la imagen de `ECB`)*, y **dentro del mismo sector, la misma posición es determinista**: `XTS` no guarda un `IV` a propósito, para poder leer un sector al azar sin metadatos. El cifrado no es un PRNG: la salida de `XTS` es **indistinguible del azar sin la clave**, y eso se consigue con el *tweak* único por sector.

Una cosa muy importante es que el hecho de que el disco esté cifrado **no impide** que el atacante pueda modificar su contenido sin darnos cuenta. Si un atacante altera un bloque cifrado, **`XTS` es maleable, así que lo descifra igual (corrupto)**. El `XTS` por sí solo no deja ninguna huella digital o sello de seguridad como `Poly1305`.

> *"Normal disk encryption modes are length-preserving (the plaintext sector is the same size as a ciphertext sector) and can provide only confidentiality protection, not cryptographically sound data integrity protection."*[^24]

Existen formas de ponerle un sello de seguridad (`--integrity` / `AEAD` sobre `dm-integrity`) a la partición, pero son **experimentales**: se llaman **cifrado con autenticación** y requieren de un espacio adicional y de una segunda clave, además es más lento al escribir.[^24]

> [!IMPORTANT] Decisión sobre integridad en `XTS`
> Visto esto, **la decisión final es aceptar el riesgo y confiar en los respaldos**, si llegase a pasar una alteración en los datos cifrados.

### 4. Cabecera con LUKS2

Ahora viene una parte importante del proyecto, las llaves de nuestro proyecto, en el caso de este diseño solo usaremos una ranura, pero LUKS2 puede almacenar varias, (usaremos una ranura pero dos `USB`, uno como copia o respaldo y el otro como principal) la llave sirve para que se complique entrar a nuestro sistema cifrado (siempre y cuando esté apagado), para entender cómo funciona nuestra llave vamos a ver cómo es LUKS2 (cabecera) desde adentro:

- **Zona 1 — Cabecera binaria:** Esta es la parte de la cabecera encargada de guardar "La firma (`LUKS\xba\xbe`)", que le dice al sistema que no es una partición normal sino un volumen LUKS2.[^25][^26]
  Después le dice al sistema qué versión es (en este caso 2) para que sepa cómo leerlo y su UUID, un identificador único, para que el sistema pueda identificar ese disco específico sin confundirlo con otro.
  Después del primer bloque JSON va la copia secundaria que solo abarca el área JSON y la cabecera binaria por si llegase a ocurrir algún fallo.
  También esta parte es la encargada de ponerle una huella digital (hash SHA-256) que recorre únicamente la cabecera binaria + su área JSON, pero, esto es solo para detectar fallos, errores, no sirve para detener a un atacante, dado que este podría alterar o modificar el JSON y recalcular SHA-256 generando así otro hash.[^25]
  Por último tiene un sistema de autorreparación, LUKS2 guarda dos copias:

  - La **primaria**, marcada con `LUKS\xba\xbe`.
  - La **secundaria** (respaldo), marcada al revés: `SKUL\xba\xbe`.

  Esto lo hace para que, si se daña una copia o queda a medio terminar por culpa de un apagón, no quedemos fuera de nuestros datos ya que `cryptsetup` revisa ambas, busca la que tenga el `csum` sano y el `seqid` más alto, y la usa para reparar automáticamente la copia dañada (funciona siempre y cuando al menos 1 de las copias esté sana).[^25][^26]

> [!TIP] Tamaño de sector y escritura atómica (`LUKS2` §2 y §2.1)
> *"binary structured header (one 4096-byte sector, only 512-bytes are used) [...] The binary header size ensures that the binary header is always written to only one sector (atomic write)."*
>
> *"The rest of the binary header (including padding fields) must be zeroed."*[^25]

- **Zona 2 — Área JSON (`JSON Area`):** Esta es una parte fundamental de nuestra cabecera; el área `JSON` está encargada de varias cosas que vamos a ver a continuación:[^25][^29]

  - La sección de metadatos `JSON` define qué ranuras existen *(y su prioridad opcional, `priority`)*.
  - La sección de metadatos `JSON` define qué algoritmo de cifrado se utiliza tanto para cada *keyslot* como para los datos del volumen.
  - La sección de metadatos `JSON` almacena un hash derivado (`digest`) calculado con `PBKDF2` + `SHA-256` + `salt`, que `cryptsetup` utiliza para comprobar que la clave recuperada del *keyslot* es la correcta *(y por tanto que la contraseña introducida corresponde)*.
  - La sección de metadatos `JSON` almacena tanto el tamaño de la *volume key* guardada (`key_size`) como el tamaño de la clave que cifra el área binaria de la ranura (`area.key_size`).
  - La sección de metadatos `JSON` define también el `KDF` (**Key Derivation Function**).
  - La sección de metadatos `JSON` define también la `RAM`, tiempo, `CPU` y su propio `salt` en el `KDF` *(distinto al `salt` del `digest`)*.
  - La sección de metadatos `JSON` define también en `segments` dónde empieza (`offset`), cuánto mide (`size`) y el tipo de cifrado que usa el volumen de datos (`encryption`).
  - La sección de metadatos `JSON` guarda un bloque `config` donde `LUKS2` guarda `json_size`, `keyslots_size` y las `flags` persistentes — opciones importantes como `TRIM`, que en este diseño desactivamos.
  - La sección de metadatos `JSON` almacena el bloque `tokens` para métodos alternativos de desbloqueo asociados a ranuras, como `FIDO2`, `TPM2` o `keyring` *(en este diseño no se usan y el bloque va vacío)*.

Aquí un diagrama de cómo es la arquitectura de la cabecera por dentro y cómo se comunica con nuestra partición cifrada:[^27]

![Arquitectura en disco de la cabecera LUKS2 y el volumen cifrado](imagenes/cabecera-luks2.png)

*(Este diagrama, de Trail of Bits, muestra un `Header` en la parte naranja junto con nuestro volumen cifrado en la parte azul, pero en este diseño la cabecera va a estar separada en un `USB` externo.)*[^27]

Ahora vamos a ver la seguridad de tener una cabecera separada.

> *"When a null cipher is used to encrypt a keyslot, that keyslot can be successfully opened with any passphrase. In this case, the attacker does not need any information about the CVM’s encryption keys to produce a malicious disk."*[^27]

*(Este caso fue demostrado por Trail of Bits sobre máquinas virtuales confidenciales —`CVM`— con cabecera expuesta; desde `cryptsetup 2.8.1+` ya se rechazan cifrados nulos en los keyslots con contraseña no vacía, aunque siguen permitidos en `segments`, por lo que aquí nos sirve como demostración real de que el `JSON` y su `SHA-256` no autentican modificaciones intencionales.)*[^27]

Como ya vimos, existe el riesgo de que, aun sin contraseña, un atacante con acceso a la cabecera podría modificar nuestros metadatos `JSON` y recalcular el hash (`SHA-256`);[^25][^27] incluso se podrían descifrar los datos sin la cabecera ni la contraseña si llegase a obtener nuestra *volume key* de `512 bits`.

> *"Beware that the volume key cannot be changed without reencryption and can be used to decrypt the data stored in the LUKS container without a passphrase and even without the LUKS header."*[^28]

Por eso en este diseño decidimos usar la opción `--header`, lo que permite que tanto la cabecera como la *volume key* *(cifrada dentro de ella)* no vivan en el PC: si alguien se llegara a robar el PC, no tendría forma de descifrar los datos con el equipo apagado y sin el `USB` *(y si se robaran tanto el PC como el `USB`, quedaría el ataque offline contra la contraseña protegida por `Argon2id`, no acceso directo)*. *(Ojo: esto es contra un ataque físico con el equipo apagado; ya vimos que existen otros riesgos, como volcar la *volume key* o que un atacante remoto la robe mientras la *volume key* se encuentra en la memoria `RAM`.)* Así también evitamos que un atacante pueda modificar nuestro `JSON`, porque ni siquiera vive en el PC.[^25][^28]

- **Zona 3 (`Keyslots Area` — Área de ranuras de claves):** Este apartado trata de dónde vive la verdadera llave de nuestro cifrado, la de `512 bits`: vive cifrada dentro de la cabecera, en el área de *keyslots* *(en este diseño, en el `USB`)*. Primero `Argon2id` deriva una clave de nuestra contraseña humana para que así cada intento cueste `RAM` y tiempo de `CPU`, por lo que si un atacante quiere probar millones de contraseñas le consume mucha `RAM` y `CPU`, lo que hace que un ataque de diccionario sea muy costoso y lento; esa clave derivada es la que descifra el área del *keyslot*.[^25][^31] Ojo con los topes reales de `cryptsetup`: aunque el portátil tenga `16 GB` de `RAM`, para `Argon2id` exige mínimo `4` iteraciones, hilos (`cpus`) de `1` a `4` y memoria entre `32 KiB` y `4 GiB`, pero su cálculo automático (*benchmark*) siempre se queda entre `64 MiB` y `1 GiB`; si en el diseño queremos subir de `1 GiB` *(hasta el tope de `4 GiB`)* toca fijarlo con `--pbkdf-memory`.[^34]

  Aquí toca aclarar qué pasa por debajo cuando cambiamos la contraseña humana (`luksChangeKey`): **no re-cifra los `356 GiB` de datos ni cambia la *volume key***, sino que usa la contraseña vieja para recuperar esa misma *volume key*, la vuelve a cifrar con la clave derivada nueva y borra la ranura anterior *(por eso, si lo que se filtrara fuera la *volume key*, cambiar la contraseña no serviría de nada y tocaría re-cifrar el volumen)*.[^28][^30] Como en este diseño usamos `--header`, ese cambio se aplica sobre la cabecera en el `USB`, sin tocar el `SSD`, y nos obliga a **actualizar o volver a clonar el `USB` de respaldo** *(y borrar cualquier copia vieja)*: como la *volume key* del disco sigue siendo la misma, un `USB` o respaldo viejo sin actualizar seguiría abriendo el sistema con la contraseña antigua.[^30][^35] Otra cosa a tener en cuenta es que cada vez que cambiamos la clave humana y especificamos la ranura con `--key-slot`, sobreescribimos esa ranura, lo que nos conlleva a aceptar un riesgo.

> [!NOTE]
> *"If a keyslot is overwritten, a media failure during this operation can cause the overwrite to fail after the old passphrase has been wiped, making the LUKS container inaccessible. LUKS2 mitigates that by never overwriting the existing keyslot area as long as there’s a free space in the keyslots area at least for one more LUKS2 keyslot."*[^30]

Por lo que se recomienda, desde mi punto de vista, es mejor optar por no estar constantemente cambiando la clave para evitar riesgos y, en dado caso de ser necesario, entonces no especificar en cuál ranura, para que así se escriba en una ranura limpia y no borre ni sobrescriba la antigua. *(Ojo: esto solo funciona si tenemos ranuras libres; si no, la sobrescribirá de una vez.)*

En `LUKS1` los *key slots* tienen un tamaño de `48 bytes` y consisten de:[^32]

| Offset | Size | Value | Description                                                                |
| ------ | ---- | ----- | -------------------------------------------------------------------------- |
| 0      | 4    |       | State (of key slot): 0x0000dead ⇒ inactive (dead); 0x00ac71f3 ⇒ active     |
| 4      | 4    |       | Key material number of iterations                                          |
| 8      | 32   |       | Key material salt                                                          |
| 40     | 4    |       | Key material start sector                                                  |
| 44     | 4    |       | Key material number of (anti-forensic) stripes                             |

En `LUKS2` el *keyslot* no es ese *struct* de `48 bytes`: sus datos están en el objeto `JSON` del *keyslot* (`type`, `key_size`, `af`, `area`, `kdf`), y el área binaria guarda el material de clave cifrado.[^25] Además, a diferencia de la cabecera binaria y el `JSON` (que guardan copia primaria y secundaria), en `LUKS2` el espacio binario de `Keyslots Area` **se asigna bajo demanda** *(según se van creando ranuras, sin posiciones fijas como en `LUKS1`)* y **no tiene redundancia** *(no se duplica por seguridad, para no dejar copias extra del material de clave)*.[^25]

En el ejemplo del `JSON` de la spec (`§3.1`), el *keyslot* `0` tiene `area.offset = "32768"` y `area.size = "131072"` en bytes; no son valores universales: el *keyslot* `1` tiene `offset = "163840"`, y el tamaño total del área de *keyslots* está en `config.keyslots_size` (`4161536` bytes en ese ejemplo).[^25]

Bueno, ahora veamos qué es el `AF-Splitter` (`LUKS1` `§2.4`, mantenido en `LUKS2` `§3.2.1` y `§3.2.4`):[^32][^33] esta es la función anti-forense que `LUKS` usa; sirve para inflar la *volume key* antes de guardarla en el *keyslot*. Se puede usar una implementación `SHA-1`, pero se puede modificar *(actualmente para `LUKS2` recomiendo usar `SHA-256`)*.[^32][^33] Este es un ejemplo gráfico de la función que aplica:

> `d0 = 0`
> `dk = H(dk−1 ⊕ sk)`
> `sn = dn−1 ⊕ D`
> *To reverse the process, `AFmerge` computes `dn−1` and recovers `D` from:*
> `D = dn−1 ⊕ sn`[^32]

Ahora, ¿por qué es importante? ¿Solo infla la contraseña? La función parte nuestra *volume key* en `4000` franjas; si se modifica una, es imposible recuperar la *volume key* y, a su vez, imposible acceder a la ranura.[^32][^33] Otra cosa: el problema original es que una clave de `16 bytes` o `32` podía ser reasignada completa por el firmware del disco a un sector reservado; al inflarla a `4000x`, la probabilidad de que todo el conjunto se remapee o sobreviva intacto a un borrado parcial baja mucho.[^32]

> [!WARNING]
> *"The LUKS1 AF splitter is no longer much effective on modern storage devices. The functionality is here mainly for compatibility reasons. In future, it will be probably replaced."*[^33]

---

> [!TIP] Cierre de `LUKS2` en este diseño (por qué dos `USB` y respaldos separados)
> Con las tres zonas juntas cierra la lógica del proyecto con el equipo apagado: para llegar a la *volume key* hacen falta **posesión** *(el `USB` con la cabecera y el *keyslot*)* + **conocimiento** *(la contraseña humana)*; sin el `USB`, en el `SSD` solo queda ruido sin metadatos `LUKS`, y si llegaran a robarse el PC junto con el `USB` no obtienen acceso directo, sino un ataque *offline* frenado por `Argon2id` *(como ya fijamos en el modelo de amenaza y en la Zona 2)*.[^25][^36] A cambio asumimos un costo claro en **disponibilidad**: como el área binaria de *keyslots* no tiene redundancia y vive fuera del PC, si ese único `USB` falla o se pierde nos quedamos fuera de la partición.[^25][^36] Por eso el diseño exige **dos `USB` verificados** *(manteniéndolos sincronizados si algún día se cambia la clave)* y separar dos respaldos que cumplen funciones distintas: **`restic`/`rclone` respaldan los archivos**, mientras que **el clon del `USB` *(o un `luksHeaderBackup` fuera del equipo)* respalda la cabecera que abre el volumen** —ninguno reemplaza al otro.[^35][^36]

---

![Esquema de cifrado: el archivo en disco está cifrado y los datos se descifran hacia la memoria RAM](imagenes/cifrado-ram.png)

---

![Esquema de descifrado: los sectores cifrados del disco pasan a datos no cifrados en memoria RAM](imagenes/descifrado-ram.png)

---

## Referencias

[^1]: Emmanuel Goossaert — *Coding for SSDs – Part 2: Architecture of an SSD and Benchmarking*: <https://codecapsule.com/2014/02/12/coding-for-ssds-part-2-architecture-of-an-ssd-and-benchmarking/>
[^2]: Emmanuel Goossaert — *Coding for SSDs – Part 3: Pages, Blocks, and the Flash Translation Layer*: <https://codecapsule.com/2014/02/12/coding-for-ssds-part-3-pages-blocks-and-the-flash-translation-layer/#ref>
[^3]: Sabrent — *SSD Mapping (Logical-to-Physical FTL Mapping)*: <https://sabrent.com/blogs/storage/mapping>
[^4]: Nitin Agrawal et al. (ACM SIGMETRICS) — *Design Tradeoffs for SSD Performance*: <https://dl.acm.org/doi/abs/10.1145/2492101.1555371>
[^5]: ArchWiki — *Data-at-rest encryption*: <https://wiki.archlinux.org/title/Data-at-rest_encryption>
[^6]: ArchWiki — *Data-at-rest encryption (Español): Cifrar dispositivo de bloques vs. sistema de archivos apilados*: <https://wiki.archlinux.org/title/Data-at-rest_encryption_(Espa%C3%B1ol)#Cifrar_dispositivo_de_bloques_vs_cifrar_de_sistema_de_archivos_apilados>
[^7]: Milan Brož — *TRIM & dm-crypt ... problems?*: <https://asalor.blogspot.com/2011/08/trim-dm-crypt-problems.html>
[^8]: ArchWiki — *dm-crypt*: <https://wiki.archlinux.org/title/Dm-crypt>
[^9]: ArchWiki — *Data-at-rest encryption: Preparing the disk*: <https://wiki.archlinux.org/title/Data-at-rest_encryption#Preparing_the_disk>
[^10]: ArchWiki — *dm-crypt/Drive preparation: Partitioning & Random data*: <https://wiki.archlinux.org/title/Dm-crypt/Drive_preparation#Partitioning>
[^11]: Wikipedia — *Data remanence: Overwriting & Complications on SSDs*: <https://en.wikipedia.org/wiki/Data_remanence#Complications>
[^12]: Wikipedia — *BLAKE (hash function): BLAKE2*: <https://en.wikipedia.org/wiki/BLAKE_(hash_function)#BLAKE2>
[^13]: ArchWiki — *Random number generation*: <https://wiki.archlinux.org/title/Random_number_generation>
[^14]: ArchWiki — *Data-at-rest encryption: How the encryption works*: <https://wiki.archlinux.org/title/Data-at-rest_encryption#How_the_encryption_works>
[^15]: Wikipedia — *Advanced Encryption Standard: Descripción del cifrado*: <https://es.wikipedia.org/wiki/Advanced_Encryption_Standard#Descripci%C3%B3n_del_cifrado>
[^16]: Wikipedia — *Block cipher mode of operation: Electronic codebook (ECB)*: <https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation#Electronic_codebook_(ECB)>
[^17]: Wikipedia — *Disk encryption theory: XTS*: <https://en.wikipedia.org/wiki/Disk_encryption_theory#XTS>
[^18]: ArchWiki — *Solid state drive: TRIM (Continuous vs. Periodic TRIM / fstrim)*: <https://wiki.archlinux.org/title/Solid_state_drive#TRIM>
[^19]: ArchWiki — *dm-crypt/Specialties: Discard/TRIM support for solid state drives (SSD)*: <https://wiki.archlinux.org/title/Dm-crypt/Specialties#Discard/TRIM_support_for_solid_state_drives_(SSD)>
[^20]: ArchWiki — *dm-crypt/Device encryption (LUKS keyslots, PBKDF Argon2id & volume key)*: <https://wiki.archlinux.org/title/Dm-crypt/Device_encryption>
[^21]: NIST — *FIPS 197: Advanced Encryption Standard (AES), Section 5.1 Cipher & 5.2 Key Expansion*: <https://csrc.nist.gov/pubs/fips/197/final>
[^22]: Wikipedia — *AES instruction set (AES-NI)*: <https://en.wikipedia.org/wiki/AES_instruction_set>
[^23]: NIST — *SP 800-88 Rev. 1: Guidelines for Media Sanitization (Clear vs. Purge on SSDs)*: <https://csrc.nist.gov/pubs/sp/800/88/r1/final>
[^24]: cryptsetup(8) — *Authenticated disk encryption (EXPERIMENTAL)*: <https://man.archlinux.org/man/cryptsetup.8.en>
[^25]: Milan Brož — *LUKS2 On-Disk Format Specification, §1.1 Design Goals, §1.2 Security Goals, §2 LUKS2 On-Disk Format, §3 LUKS2 JSON Metadata Format & §4.2 Keyslot Initialization*: <https://gitlab.com/cryptsetup/cryptsetup/-/raw/main/docs/on-disk-format-luks2.pdf>
[^26]: Joachim Metz (libyal) — *Linux Unified Key Setup (LUKS) Disk Encryption format: Volume header - format version 2*: <https://github.com/libyal/libluksde/blob/main/documentation/Linux%20Unified%20Key%20Setup%20%28LUKS%29%20Disk%20Encryption%20format.asciidoc#volume_header_v2>
[^27]: Trail of Bits (2025) — *Vulnerabilities in LUKS2 disk encryption for confidential VMs (`The LUKS2 on-disk format` & `LUKS, ma—No keys`)*: <https://blog.trailofbits.com/2025/10/30/vulnerabilities-in-luks2-disk-encryption-for-confidential-vms/#the-luks2-on-disk-format>
[^28]: cryptsetup-luksDump(8) — *Dump LUKS header information (`--dump-json-metadata` & `--dump-volume-key`)*: <https://man.archlinux.org/man/cryptsetup-luksDump.8.en>
[^29]: Joachim Metz (libyal) — *Linux Unified Key Setup (LUKS) Disk Encryption format: JSON area*: <https://github.com/libyal/libluksde/blob/main/documentation/Linux%20Unified%20Key%20Setup%20%28LUKS%29%20Disk%20Encryption%20format.asciidoc#json-area>
[^30]: cryptsetup-luksChangeKey(8) — *Change an existing passphrase*: <https://man.archlinux.org/man/cryptsetup-luksChangeKey.8.en>
[^31]: RFC 9106 — *Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications*: <https://www.rfc-editor.org/rfc/rfc9106.html>
[^32]: Clemens Fruhwirth & Milan Brož — *LUKS1 On-Disk Format Specification, §1 Overview, §2.4 AF-Splitter & §3.1 The partition header (key slot layout)*: <https://gitlab.com/cryptsetup/cryptsetup/-/raw/main/docs/on-disk-format.pdf>
[^33]: Milan Brož — *LUKS2 On-Disk Format Specification, §3.2.1 Keyslot Type luks2 & §3.2.4 Anti-Forensic Object*: <https://gitlab.com/cryptsetup/cryptsetup/-/raw/main/docs/on-disk-format-luks2.pdf>
[^34]: cryptsetup-luksFormat(8) — *Format a LUKS partition (`--pbkdf`, `--pbkdf-memory` & `MINIMAL AND MAXIMAL PBKDF COSTS`)*: <https://man.archlinux.org/man/cryptsetup-luksFormat.8.en>
[^35]: cryptsetup-luksHeaderBackup(8) — *Store a binary backup of the LUKS header and keyslot area*: <https://man.archlinux.org/man/cryptsetup-luksHeaderBackup.8.en>
[^36]: ArchWiki — *dm-crypt/Specialties: Encrypted system using a detached LUKS header*: <https://wiki.archlinux.org/title/Dm-crypt/Specialties#Encrypted_system_using_a_detached_LUKS_header>
