# Seguridad del portátil: de la celda NAND a LUKS2

> [!SUMMARY] Objetivo del proyecto
> Bueno, básicamente la idea de este proyecto es lograr conseguir la mayor seguridad posible respecto a robos, privacidad, accesos forzosos.

---

## Equipo: portátil personal

- **Memoria RAM:** `16 GB`.
- **Almacenamiento:** `512 GB SSD M.2 PCIe Gen4 NVMe`.
- **Sistema operativo de fábrica:** Windows 11.

Ficha de hardware detallada omitida a propósito en la versión pública.

---

> [!IMPORTANT] Dato importante
> En el plan que vamos a ejecutar es importante primero saber todo lo necesario sobre el disco, en este caso, `"512 GB SSD M.2 PCIe Gen4 NVMe"`, necesitamos analizar el chip del disco para ver qué tan viable es decirle al chip que ignore el tamaño de la partición seleccionada.

El disco es `512 GB SSD M.2 PCIe Gen4 NVMe`. Pero aparte de eso toca investigar si el disco tiene **SLC**, que sería óptimo pero muy raro. Tener un disco **SLC** es mucho mejor ya que los discos SSD no tienen vida ilimitada, por ende el tipo de célula SLC almacena un bit por transistor, lo que alarga la vida útil y lo hace más confiable; por el contrario, si tiene un disco **MLC** este podrá almacenar hasta dos bits por célula a costa de mayor latencia y acortar su vida útil dañando las células porque a veces por error los electrones quedan atrapados en el transistor, y si tiene un **TLC**, será posible almacenar 3 bits por célula pero mucha mayor latencia y vida útil acortada. También existen los **QLC**, que son 4 bits por celda pero aplican un proceso interesante, medio trampa:

> [!QUOTE]
> "Casi todos los SSD TLC y QLC modernos hacen trampa de forma inteligente: reservan una parte del disco y la operan temporalmente en modo SLC (1 bit por celda) para que las escrituras vuelen, y luego, cuando el PC está tranquilo, reacomodan esos datos en modo TLC/QLC."
>
> "Se sabe que los SSD basados en SLC son más confiables y tienen una esperanza de vida más larga que los SSD basados en MLC, pero a un costo de fabricación más alto. Por lo tanto, la mayoría de los SSD públicos en general están basados en MLC o TLC, y solo los SSD profesionales están basados en SLC."[^1]

*En la vida práctica esto no nos debería de importar, pero sí es bueno tenerlo en cuenta para así poder tener en mente si sería mucho mejor comprar otro o, cuando se compre uno, mirar bien las especificaciones.*

---

A continuación tenemos la arquitectura de los discos SSD y cómo funcionan:[^1]

![Diagrama de la arquitectura interna de un SSD: controlador, búfer de RAM, canales y paquetes de memoria flash NAND](imagenes/arquitectura-ssd.png)

> [!INFO] DATO CURIOSO
> Los discos SSD guardan un poco de espacio de reserva dado que no pueden borrar bit por bit sino bloque por bloque; si se requiere reemplazar algo, se reemplaza la página por una nueva y se elimina la otra, pero no lo hace al instante: primero la marca como inválida y allí es cuando se ocupa ese espacio reservado.

Ahora vamos a lo importante, los chips y cómo se comunica el controlador con el procesador a través del **FTL**, capa de traducción flash.

El **Flash Translation Layer** es súper importante porque cumple dos funciones que en este proyecto son vitales para la seguridad del sistema encriptado; las funciones son: ==mapeo de bloques lógicos== y ==recolección de basura==.[^2]

En la que nos vamos a concentrar es en la primera, **mapeo de bloques lógicos**, esto es básicamente recibir las direcciones del bloque lógico desde el espacio del host a direcciones en espacio en el bloque físico, que es el espacio en la memoria NAND flash físico, y esa tabla se almacena en la memoria RAM para mayor velocidad de acceso, pero igual se hace un tipo "respaldo" en flash por si existiera algún fallo;[^3] ahora, modificando el FTL podríamos controlar todo el mapeo lógico y el físico, que es lo que muestra las tablas de partición, pero lastimosamente las empresas controlan todo esto y no dejan que uno modifique el FTL sin el riesgo de dañar el disco con solo un error, así que en realidad para ocultar una partición, que es lo que queremos hacer, necesitaremos escoger un camino diferente dadas las limitaciones.

Ya abordada la primera función del FTL viene ahora la segunda, **Garbage Collection**, será importante por cómo maneja todo lo que borramos o sobreescribimos. Antes de entrar en detalles es importante mencionar que en un SSD lo que se borra no se borra al instante, solo queda marcado como basura o inválido. El recolector de basura tiene dos formas de trabajar:[^4]

- **Page-level-mapping (mapeo por página):** Esta forma de trabajar es como una filosofía NOR; básicamente el recolector de basura va a un bloque, lo escanea página por página sacando copia de las páginas que son válidas del bloque escaneado y las mueve a un bloque limpio, dejando el bloque viejo listo para borrarse; el problema es que esto gasta mucha RAM porque la RAM tendría que tener una tabla con la posición individual de cada página suelta.
- **Block-level-mapping (mapeo por bloques):** Esta forma de trabajar consiste en lo siguiente: el recolector de basura guarda en un borrador el archivo que modificamos de dos maneras, uno inválido y uno actualizado o válido; así es el proceso cada que se modifica un archivo. La cosa es que el archivo está en un bloque con más archivos; entonces, cuando se acaban los borradores, el controlador de basura agarra el archivo actualizado y los demás archivos del bloque y los condensa en un bloque limpio, y aplica una descarga donde deja el bloque original y los borradores como bloques limpios en la bodega para el uso.

> [!TIP] Conclusión sobre el SSD
> Ya explicado el funcionamiento de un disco SSD por dentro, la pregunta es: **¿Para qué sirvió todo esto?** Aquí viene un detalle interesante: si nos fijamos bien, el recolector de basura no borra al instante los archivos, solo los marca como inválidos y los borra cuando ya el espacio está lleno, ya que si borrara siempre el disco se quemaría porque son descargas eléctricas de 1000 páginas aprox. y solo para borrar un `archivo.txt`; por ende siempre quedan copias de lo inválido, de lo "borrado", lo que nos da a entender una cosa: **¿dónde queda la privacidad ante una inspección forense?**, un gran problema porque si no podemos borrar algo al instante porque quemaríamos el disco, tampoco podemos controlar el recolector de basura por lo mismo que no podemos controlar el FTL, las empresas no nos lo permiten. **¿Cómo aseguraremos nuestros datos?** Simple: encriptando desde un inicio todo, incluso los archivos inválidos; así no dañamos el disco y a su vez tampoco comprometemos nuestra privacidad, ==básicamente no podemos quemar nuestra basura, pero sí la podemos proteger, triturar, cifrar.==

---

## CIFRADO DEL DISCO

Bueno, llegamos a lo interesante de los discos: el cifrado, ocultar lo de adentro, que nadie distinga qué tenemos y qué no, ni tampoco pueda acceder a ello.[^5][^6]

Ya repasado cómo es la arquitectura de un disco adentro, quién manda a quién y cómo funcionan sus partes, es momento de aplicar los conocimientos tomando ciertas decisiones de peso para lo que sería la seguridad y privacidad de nuestro disco.

### 1_TRIM

`TRIM` es ==🟡"el funcionamiento donde la capa superior (por ejemplo, el sistema de archivos) informa al dispositivo qué sectores ya no se utilizan (ya no contienen datos válidos) y ese dispositivo no necesita mantener el contenido de los datos."==[^7] Lo atrayente de `TRIM` es que todo lo que sea borrado con él es casi imposible de recuperar, exceptuando algunos datos de los chips NAND. `TRIM` funciona de la siguiente manera: le indica al FTL que borre la entrada de la tabla lógica al instante, es decir, es imposible entrar a nivel de software de nuevo, pero los datos en la celda/página física siguen allí, ya que ella no tiene control sobre el controlador; como vimos arriba, borrar implica no solo borrar una página sino 1000 aprox. Como toda herramienta, `TRIM` tiene su ventaja (puede borrar de modo que ni programas forenses puedan recuperar archivos) y su desventaja, que fue vital en la decisión de si incorporar `TRIM` o no al proyecto.

Ya vimos de forma muy resumida cómo funciona `TRIM`, la pregunta es: *¿dónde está la desventaja?* Como vimos en la definición, **"...informa al dispositivo qué sectores ya no se utilizan..."**, esto es una desventaja en nuestro caso, ya que nuestro disco va a ser cifrado. Usar `TRIM` sería una desventaja brutal en cuestiones de privacidad, porque `TRIM` marcaría qué partes del disco están ocupadas y cuáles no; por el contrario, sin `TRIM` solo aparecería un bloque negro, que no se distingue cuáles son datos aleatorios y cuáles datos cifrados. Sacrificamos el borrado, sí, pero en este caso no se siente como un sacrificio real, dado que cuando borramos un archivo no es nuestro archivo legible: es ruido cifrado con `AES-256` usando `LUKS`[^8] y la única llave de ese archivo no vive en el PC sino afuera. *(Eso lo veremos más adelante).*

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

    B -- "Error evitado: Si activáramos TRIM en Arch" --> G["El FTL marca sectores vacíos con ceros"]
    G --> H["Fallo de privacidad: Delata qué partes del disco están ocupadas y cuáles no"]

    B -- "Arch Linux + LUKS (TRIM Desactivado)" --> I["NO informa al FTL qué sectores quedaron libres"]
    I --> J["Lo borrado es ruido cifrado AES-256 (La llave vive fuera del PC)"]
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

> [!QUOTE]
> *"Un método común utilizado para la remanencia de los datos es escribir sobre los medios de almacenamiento con nuevos datos. Esto a menudo se llama **limpiar** o **triturar** un disco o archivo, por [analogía](https://en.wikipedia.org/wiki/Analogy "Analogía") a los métodos comunes de [destrucción](https://en.wikipedia.org/wiki/Paper_shredding "Trituración de papel") de [medios](https://en.wikipedia.org/wiki/Paper_shredding) de [impresión](https://en.wikipedia.org/wiki/Paper_shredding), aunque el mecanismo no tiene similitud con estos."*
>
> ---
>
> *"La sobreescritura es generalmente un método aceptable de limpieza, siempre y cuando los medios de comunicación sean escribibles y ==no dañados==."*[^11]

La remanencia de datos no nos resulta un problema: dado que el disco está vacío, la sobreescritura será **100% efectiva**; lo único que llegó a ser una preocupación al principio fue lo siguiente:

> [!QUOTE]
> *"El problema es especialmente significativo en las unidades de estado sólido (SSD) que dependen de tablas de bloques malos reubicadas relativamente grandes. Los intentos de contrarrestar la remanencia de los datos mediante la sobreescritura pueden no tener éxito en tales situaciones, ya que los restos de datos pueden persistir en tales áreas nominalmente inaccesibles."*[^11]

**Las celdas de los discos se jubilan**: cuando una celda física del disco empieza a fallar por desgaste, el **FTL** copia sus archivos en un bloque sano y mete el bloque dañado en una lista negra *(bad blocks table)*; ninguna sobreescritura por software puede tocar jamás un bloque dañado, jubilado.

En este caso no se tiene esa preocupación porque el disco es nuevo, no tiene celdas malas, pero **¿cuando las celdas comiencen a dañarse?** Simple, seguimos el mismo principio: ==*"...básicamente no podemos quemar nuestra basura, pero sí la podemos proteger, triturar, cifrar..."*==; los bloques que se encuentren en celdas jubiladas tampoco servirán para nada, porque también estarán cifrados con `AES-256`, cuya llave vive afuera *(lo veremos más adelante)*.

El **RNG incorporado del kernel de Linux**, ese es el único responsable de llenar nuestro disco de puro ruido. El **RNG** usa a `BLAKE2s`[^12] y a `ChaCha20` para así llenar el disco: `BLAKE2s` recoge una semilla de la entropía, de todo el caos eléctrico, se la pasa a `ChaCha20` y `ChaCha` ordena los datos en **8 casillas**, las últimas **4 casillas** llevan un contador y gracias a ese contador, aunque parta de la misma recolección de entropía de `BLAKE2s`, no se repite ningún bloque, todos salen diferentes al anterior, y así produce ==datos pseudoaleatorios criptográficamente seguros==.[^13] Existen otras opciones como `/dev/zero`, pero como bien dice la misma página de Arch Wiki, hoy en día no existe ninguna ventaja sobre **RNG** y de hecho existe un riesgo de que se guarde la clave en algún lugar por accidente.

> [!QUOTE]
> *"En el pasado, cuando el generador de números aleatorios del kernel era lento, una alternativa común para la generación de datos pseudoaleatorios era usar un flujo de datos cifrado, como mediante el cifrado `/dev/zero` con una clave aleatoria. Si bien esto debería ser seguro en teoría, ya no presenta ninguna ventaja sobre el nuevo generador de números aleatorios más rápido del kernel, y existe el riesgo de que la clave temporal se pueda guardar accidentalmente en algún lugar."*[^10]

---

### 3._Cifrado del disco

Primero necesitamos saber cómo funciona el cifrado, en este caso `AES-256`;[^14] el cifrado en términos simples se puede entender de la siguiente forma:

> [!EXAMPLE] Analogía de transformación
> Imaginemos que tenemos un dato o letra `'p'`, necesitamos que el acceso a ella sea complejo, **¿qué hacemos?**, simple: cambiamos la forma en la que se representa esta `'p'`, hacemos que la representación de `'p'` no sea `'p'`, sino más bien `'k'`, y a su vez la representación de `'k'`, que representa a `'p'`, sea `2`, y a su vez dos lo multiplicamos por `8`, pasando a ser `16`, a `16` lo elevamos al cuadrado que resultaría en `256`. Vieron, `'p'` ya no es representada por `'p'`, la representación se convirtió en:
>
> `p -> k -> 2 -> 16 -> 256`

Para encontrar `'p'` de nuevo tendríamos que hacer una operación al inverso de todo, pero entonces **¿dónde está la seguridad?** Aquí entra en juego la clave del **RNG**, que genera `ChaCha20`.

`AES-256` agarra trozos de esta clave, genera **15 sub-claves distintas**, una inicial y una diferente para las **14 rondas**, después fusiona los bits del dato *(ejemplo `110`)* con los bits de la sub-clave de la ronda correspondiente *(ejemplo `001`)*, lo cual nos entrega el ==mismo tamaño exacto pero transformado== *(ejemplo `111`)*.

> [!IMPORTANT] Estructura del bloque en `AES-256`
> Esto lo hace `AES-256` en una **matriz de 4×4 bytes (16 bytes)**, en exactas **14 rondas por bloque**.[^15]

A continuación un diagrama de flujo del proceso de cifrado `AES-256`:

```mermaid
flowchart TD
    A["Dato o bloque original: Matriz 4x4 (16 bytes, ej: 'p' = 110)"] --> C["Fusión inicial (XOR) con Sub-clave 0"]
    K["Clave Maestra del RNG (Generada por ChaCha20)"] --> KE["Genera 15 Sub-claves distintas (1 inicial + 14 para las rondas)"]
    KE --> C

    C --> R["14 Rondas exactas de transformación (Representación en cadena: p -> k -> 2 -> 16 -> 256)"]
    KE -- "Toma trozos para cada ronda (ej: 001)" --> R
    R --> X["Fusión de bits dato + sub-clave: 110 XOR 001 = 111 (Mismo tamaño exacto: 16 bytes)"]
    X --> OUT["Bloque cifrado AES-256 en el SSD (16 bytes transformados)"]

    OUT --> Q{"¿Hacer la operación al inverso?"}
    Q -- "Sin la clave del RNG (Atacante)" --> NO["Imposible invertir las 14 rondas hacia atrás"]
    Q -- "Con la clave del RNG (Usuario)" --> SI["Operación inversa exacta: 256 -> 16 -> 2 -> k -> p"]

    style K fill:#1e3a5f,stroke:#3b82f6,color:#ffffff
    style R fill:#4c1d95,stroke:#8b5cf6,color:#ffffff
    style OUT fill:#111827,stroke:#9ca3af,color:#ffffff
    style NO fill:#7f1d1d,stroke:#ef4444,color:#ffffff
    style SI fill:#2d6a4f,stroke:#52b788,color:#ffffff
```

---
Bueno, ya sabemos cómo funciona el cifrado del disco, asignaremos `120 GiB` para Windows / `356 GiB` para Arch, en Windows tendremos `TRIM` activado y con `120 GiB` si descontamos lo que se reserva para el sistema quedan aprox. `~39` a `46 GiB`, lo que nos deja un colchón de `~67` a `75 GiB` para que el recolector de basura tenga de dónde sacar bloques limpios sin ahogarse.

Ahora, `AES-256` por sí solo sabe cifrar 1 bloque de 16 bytes y tenemos que cifrar un disco de `356 GiB`, el problema de usar `AES` solo en modo (`ECB`) es que filtra patrones.

> [!QUOTE]
> *"the disadvantage of this method is a lack of diffusion, wherein it fails to hide data patterns when it encrypts identical plaintext blocks into identical ciphertext blocks."*[^16]

Aquí vemos un ejemplo gráfico de cómo este método resulta inefectivo ocultando patrones.

---

[![Tux original](https://thumb.wikimedia.org/wikipedia/commons/thumb/3/35/Tux.svg/250px-Tux.svg.png?utm_source=en.wikipedia.org&utm_campaign=parser&utm_content=thumbnail)](https://en.wikipedia.org/wiki/File:Tux.svg)

Imagen original

[![Tux cifrado en modo ECB: el patrón sigue visible](https://thumb.wikimedia.org/wikipedia/commons/thumb/9/96/Tux_encrypted_ecb.png/250px-Tux_encrypted_ecb.png?utm_source=en.wikipedia.org&utm_campaign=parser&utm_content=thumbnail)](https://en.wikipedia.org/wiki/File:Tux_encrypted_ecb.png)

El uso del `ECB` permite discernir fácilmente los patrones.

[![Tux cifrado en modo CTR: el patrón desaparece](https://thumb.wikimedia.org/wikipedia/commons/thumb/0/00/Tux_encrypted_ctr.png/250px-Tux_encrypted_ctr.png?utm_source=en.wikipedia.org&utm_campaign=parser&utm_content=thumbnail)](https://en.wikipedia.org/wiki/File:Tux_encrypted_ctr.png)

---

La solución encontrada al problema es `XTS`, cabe recalcar que `XTS` no reemplaza a `AES-256` sino que trabajan juntos, con la llave de `512 bits` que nos da el kernel, se parte a la mitad y genera 2 llaves, la llave 1 se va a cifrar nuestros datos mientras que la llave 2 cifra el *tweak* (el número de sector / *data unit number*), y ese resultado se aplica con `XOR`; dentro del sector de `512 bytes`, el *tweak* se va multiplicando por `α` en `GF(2^128)` para cada bloque de `16 bytes`.[^17]
Los modos distintos del `ECB` dan lugar a pseudo-aleatoriedad.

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
