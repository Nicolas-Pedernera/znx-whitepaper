# ZNX — Whitepaper v1

**Proyecto:** Zend X Chain  
**Token nativo:** ZNX  
**Versión:** 1.0 — borrador técnico  
**Fecha:** 15 de agosto de 2026  
**Estado:** documento de trabajo; no constituye todavía una publicación oficial de mainnet ni una oferta de activos

## Aviso importante

Este documento describe el diseño actual de ZNX y las decisiones de producto y protocolo registradas hasta la fecha indicada. Algunos componentes todavía están en desarrollo, prueba o revisión externa. En particular, los parámetros definitivos del génesis de mainnet, las direcciones de custodia del premine, el calendario de lanzamiento, la disponibilidad comercial y el encuadre regulatorio aún no están cerrados.

ZNX no debe interpretarse como una promesa de rentabilidad, una participación societaria, un depósito, un valor negociable ni una recomendación de inversión. La disponibilidad y el uso del activo dependerán de la legislación aplicable en cada jurisdicción y de las autorizaciones que correspondan.

## 1. Resumen

Zend X Chain es una blockchain de capa 1 diseñada para funcionar como infraestructura nativa del ecosistema Zend X. Su objetivo es ofrecer un activo digital propio, transferible y verificable públicamente, integrado con servicios de wallet, custodia, depósitos, retiros y funcionalidades de la plataforma Zend X.

El diseño actual se basa en:

- Una red permissionless con consenso de Prueba de Trabajo (PoW).
- Un modelo de estado UTXO, en lugar de cuentas y balances mutables.
- Unidades de ZNX con 18 decimales.
- Firmas Ed25519 y hashing BLAKE3.
- Comunicación entre nodos mediante libp2p.
- Emisión limitada por un calendario de subsidios con halving.
- Un suministro teórico objetivo cercano a 100.000.000 ZNX.

La red de desarrollo (devnet) ya permite ejecutar nodos, sincronizar bloques, minar, consultar el estado mediante RPC y realizar transferencias. El devnet es independiente del futuro mainnet: sus ZNX no tienen valor real y no serán migrados automáticamente.

## 2. Problema y propuesta

Los usuarios de un ecosistema financiero digital necesitan una unidad nativa que pueda utilizarse de forma consistente entre productos, con reglas de emisión transparentes y una infraestructura auditable. Los sistemas internos de puntos o saldos pueden ser útiles para la operación de una plataforma, pero no ofrecen por sí mismos una red pública independiente ni verificabilidad de las transacciones.

ZNX propone combinar:

1. Un libro mayor público basado en una blockchain propia.
2. Emisión programada y limitada por reglas de consenso.
3. Transferencias verificables sin depender de un conjunto cerrado de validadores.
4. Integración con servicios de Zend X sin convertir la lógica comercial de la plataforma en lógica inseparable del protocolo.

La blockchain y la plataforma cumplen funciones diferentes. El protocolo valida bloques, transacciones y propiedad de UTXOs. La plataforma puede ofrecer productos y beneficios adicionales, como niveles, cashback, referidos o servicios de custodia, sujetos a sus propias reglas y condiciones.

## 3. Arquitectura del protocolo

### 3.1 Capa 1 propia

Zend X Chain se implementa desde cero en Rust, sin depender de un framework de blockchain generalista. La separación por módulos contempla criptografía, tipos de datos, serialización, almacenamiento, transición de estado, mempool, consenso, red P2P, RPC, wallet, custodia y herramientas de prueba.

La implementación busca reducir la superficie de código innecesaria y mantener reglas deterministas entre nodos.

### 3.2 Modelo UTXO

Las monedas se representan como salidas no gastadas (UTXOs). Una transacción consume una o más salidas previas y crea nuevas salidas. La propiedad se prueba mediante una firma digital válida.

Este modelo permite verificar explícitamente los fondos consumidos, detectar dobles gastos y mantener una transición de estado simple. En la versión inicial no existe una máquina virtual ni contratos inteligentes generales. Una VM, como WASM o una capa compatible con EVM, queda fuera del alcance de v1 y podrá evaluarse para una versión posterior.

### 3.3 Criptografía y unidades

- Curva y firmas: Ed25519.
- Hashing: BLAKE3.
- Direcciones: formato Bech32 con prefijo `znx1...`.
- Unidad mínima: 10^-18 ZNX.
- Representación interna: enteros `u128`.

La wallet utiliza un keystore cifrado para proteger las claves privadas. La custodia operativa debe mantenerse separada de los servicios públicos y sus claves no deben exponerse a internet.

## 4. Consenso y seguridad de la red

### 4.1 Prueba de Trabajo abierta

Cualquier nodo puede intentar producir bloques. El minero construye un bloque candidato y busca un nonce cuyo hash de encabezado cumpla el objetivo de dificultad. Los nodos verifican de forma independiente la prueba de trabajo, las transacciones, la raíz de transacciones, la coinbase y el objetivo esperado para la altura.

La red no utiliza un conjunto fijo de validadores ni finalidad determinística BFT. Por ello, la confirmación de una transacción es probabilística: cuanto más bloques se construyen encima, menor es el riesgo práctico de una reorganización, pero no existe una finalidad absoluta equivalente a un sistema BFT.

### 4.2 Dificultad

El objetivo de dificultad se reajusta cada 2.016 bloques, comparando el tiempo real del período con el tiempo esperado. El ajuste está limitado a un factor máximo de 4x por período para evitar cambios extremos.

El objetivo de tiempo de bloque previsto para mainnet es de 600 segundos, aproximadamente 10 minutos. El devnet utiliza parámetros separados, con bloques de aproximadamente 15 segundos, para facilitar las pruebas.

### 4.3 Selección de cadena y sincronización

Cuando existen cadenas competidoras, el nodo prioriza la cadena con mayor trabajo acumulado. Los bloques se validan antes de modificar el almacenamiento definitivo y los cambios pueden deshacerse durante una reorganización dentro de los límites implementados.

La sincronización entre nodos utiliza gossipsub para propagar transacciones y bloques, y request-response para solicitar bloques específicos. La versión actual no incluye descubrimiento automático de peers mediante DHT; utiliza bootnodes configurados explícitamente.

### 4.4 Limitaciones de seguridad conocidas

PoW no elimina ataques de mayoría de hash, reorganizaciones, censura temporal, eclipse attacks, doble gasto o problemas derivados de una concentración de minería. La resistencia real dependerá del hashpower distribuido, la cantidad de nodos, el monitoreo y el comportamiento económico de los participantes.

Antes de mainnet deben completarse testnet 24/7, pruebas adversariales, fuzzing de parsers y deserialización, métricas operativas, hardening de red y auditoría externa del código crítico.

## 5. Tokenomics de ZNX

### 5.1 Suministro

El suministro teórico objetivo es de 100.000.000 ZNX. La emisión se divide en dos mecanismos:

| Componente | Objetivo aproximado | Porcentaje objetivo | Mecanismo |
|---|---:|---:|---|
| Premine de génesis | 85.000.000 ZNX | 85% | Asignación directa en el bloque génesis |
| Minería y recompensas | ~14.979.600 ZNX | ~15% | Subsidio PoW con halving |
| **Total esperado** | **~99.979.600 ZNX** | **~100%** | Suma de ambos mecanismos |

La diferencia respecto de 100 millones se debe al redondeo entero del halving sucesivo. El protocolo no crea automáticamente el remanente para forzar una cifra exacta.

### 5.2 Premine

La asignación de génesis actualmente definida es:

| Asignación | ZNX | Porcentaje del suministro objetivo |
|---|---:|---:|
| Fundador | 35.000.000 | 35% |
| Socia fundadora | 25.000.000 | 25% |
| Socio inversor | 25.000.000 | 25% |
| **Total premine** | **85.000.000** | **85%** |

Estas asignaciones corresponden a direcciones concretas que deben generarse, verificarse y custodiarse en frío antes del lanzamiento real. Las direcciones definitivas todavía no forman parte de un génesis de mainnet publicado.

Este documento no define por sí solo vesting, lock-up, calendario de desbloqueo, derechos de gobierno ni restricciones de transferencia para esas asignaciones. Esos términos deberán publicarse por separado antes de cualquier lanzamiento o distribución pública que los requiera.

### 5.3 Minería y recompensas

El pool de minería está destinado a comunidad y recompensas del ecosistema. El parámetro previsto para mainnet es:

- Subsidio inicial: 47,5 ZNX por bloque.
- Período: 157.680 bloques.
- Tiempo objetivo: 10 minutos por bloque.
- Primer período estimado: aproximadamente 3 años.
- Halving: el subsidio se divide por dos al comenzar cada período posterior.

La suma matemática de la serie converge aproximadamente a 14.979.600 ZNX. En el protocolo actual, el minero que produce un bloque puede recibir el subsidio correspondiente más las comisiones válidas incluidas en el bloque.

La arquitectura permite que cualquiera mine. En la operación inicial de la plataforma, el nodo administrado por Zend X puede acumular recompensas en una wallet de custodia y distribuirlas posteriormente según programas de referidos, premios u otros incentivos. Esa distribución off-chain no debe confundirse con la emisión protocolaria ni con una garantía de recompensa futura.

### 5.4 Comisiones

Las transacciones pueden incluir comisiones para el productor del bloque. La política de comisiones, el mínimo operativo, la priorización del mempool y cualquier mecanismo de quema no están definidos como características económicas finales de v1. En particular, ZNX no debe describirse como un activo deflacionario: el diseño actual no incluye una quema protocolaria obligatoria.

## 6. Utilidad prevista

La utilidad de ZNX se desarrollará alrededor de los productos y servicios de Zend X, siempre sujeta a disponibilidad técnica y legal. Los casos previstos incluyen:

- Transferencias entre wallets compatibles.
- Depósitos y retiros mediante infraestructura de custodia.
- Liquidación interna o externa de operaciones admitidas por la plataforma.
- Programas de recompensas, referidos y premios.
- Acceso a funcionalidades o beneficios definidos por Zend X.
- Unidad nativa para futuras integraciones del ecosistema.

La utilidad concreta, los requisitos de tenencia, los descuentos y los beneficios pueden cambiar. Ningún caso de uso constituye una promesa de liquidez, precio, listado o rentabilidad.

## 7. Integración con Zend X

Zend X mantiene una capa de servicios que puede llevar un ledger interno para funcionalidades de producto y conectarse con la blockchain para depósitos y retiros. La custodia de ZNX utiliza un servicio separado de firma y un flujo controlado por backend.

La separación entre protocolo y plataforma implica que:

- Un saldo mostrado en la plataforma no equivale necesariamente a un UTXO on-chain hasta que el depósito se confirme.
- Los retiros requieren controles operativos, autenticación y reconciliación.
- Las funciones comerciales, como XP, cashback o tiers, no son reglas de consenso.
- La disponibilidad de un servicio de Zend X no garantiza que la red continúe operativa ni viceversa.

## 8. Estado de desarrollo

La base de código incluye componentes implementados para tipos UTXO, serialización, criptografía, almacenamiento, transición de estado, mempool, PoW, red P2P, RPC, wallet, custodia y testnet multi-nodo. El devnet se utiliza para verificar sincronización, minería y transferencias.

El devnet no es mainnet. Sus monedas no tienen valor real, no representan una asignación económica y no se trasladarán automáticamente al mainnet.

### Parámetros pendientes antes de mainnet

- Benchmark de hardware representativo para fijar el `initial_target`.
- Generación y verificación de las direcciones reales del premine.
- Custodia en frío y procedimiento de recuperación de claves.
- Génesis de mainnet firmado, reproducible y publicado.
- Testnet pública sostenida y monitoreo 24/7.
- Fuzzing, chaos testing y pruebas adversariales.
- Auditoría externa y corrección de sus hallazgos.
- Autenticación definitiva entre el servicio de custodia y el backend.
- Política de comisiones, operación de mineros y distribución de recompensas.
- Revisión legal y regulatoria por jurisdicción.

## 9. Roadmap

### Fase 0 — Fundaciones

Workspace, CI, criptografía, tipos de datos y codec canónico. Estado: completada.

### Fase 1 — Núcleo de blockchain

Estado UTXO, almacenamiento, wallet, mempool, nodo y minería. Estado: implementación inicial completada; continúa el hardening y el dogfooding.

### Fase 2 — Red y consenso

PoW, reajuste de dificultad, propagación P2P, sincronización, reorganizaciones y controles contra peers maliciosos. Estado: implementación inicial completada; quedan tareas de endurecimiento y validación en infraestructura real.

### Fase 3 — RPC e integración

RPC, explorador, servicio de custodia e integración con Zend X. Estado: implementación inicial completada; quedan autenticación final y cableado operativo completo.

### Fase 4 — Testnet pública

Operación continua, métricas, tracing, fuzzing, chaos testing y pruebas de carga. Duración estimada: 2,5 a 3 meses.

### Fase 5 — Auditoría y mainnet

Auditoría externa, remediación, definición final de génesis, custodia de premine y lanzamiento sujeto a criterios de seguridad y regulación. Duración estimada: 3 a 5 meses, sin constituir una fecha garantizada.

## 10. Riesgos

Los principales riesgos incluyen vulnerabilidades de implementación, fallos criptográficos o de consenso, baja participación minera, concentración de hashpower, ataques de red, pérdida de claves, errores de custodia, reorganizaciones, cambios regulatorios, falta de liquidez, dependencia operativa de Zend X y modificaciones del roadmap.

El desarrollo de una blockchain propia no reemplaza las obligaciones de licenciamiento, prevención de lavado, conocimiento del cliente, protección al consumidor ni cualquier otra exigencia aplicable a la plataforma.

## 11. Referencias técnicas

- `blockchain/docs/ARCHITECTURE.md` — arquitectura y roadmap técnico.
- `blockchain/docs/CONSENSUS.md` — reglas de PoW, emisión y dificultad.
- `blockchain/docs/INTEGRATION.md` — integración con custodia y Zend X.
- `blockchain/docs/MINING.md` — operación del devnet.
- `blockchain/genesis/devnet.json` — parámetros de la red de desarrollo.

## 12. Control de cambios

Esta versión documenta el diseño actual, pero no congela los parámetros de mainnet. Cualquier cambio en el suministro, distribución, emisión, consenso, utilidad, custodia o calendario deberá reflejarse en una nueva versión con fecha, motivo y alcance del cambio.

## Anexo A — Principios de diseño

### A.1 Transparencia verificable

El protocolo debe poder ser inspeccionado por terceros. Las reglas importantes no deben depender únicamente de una interfaz de Zend X ni de una base de datos privada. El código, los parámetros de génesis, la documentación de consenso y los cambios relevantes deben mantenerse versionados y acompañarse con una explicación comprensible.

La transparencia no significa que todos los componentes sean inmutables para siempre. Significa que un cambio debe ser identificable, revisable y comunicado antes de tener efectos económicos. Una nueva versión del protocolo debe incluir su motivo, alcance, compatibilidad, riesgos y procedimiento de activación.

### A.2 Separación de responsabilidades

La cadena, la plataforma y la custodia tienen modelos de confianza distintos. La cadena valida pruebas criptográficas y reglas de consenso. La plataforma administra cuentas, productos, atención al cliente y controles de cumplimiento. El servicio de custodia firma operaciones autorizadas sin exponer las claves privadas al resto de la aplicación.

Esta separación reduce el impacto de un fallo aislado, pero no elimina el riesgo de integración. Un error en el proceso que reconcilia depósitos, retiros o saldos internos puede producir un perjuicio aunque el consenso de la red funcione correctamente. Por esa razón, los flujos de integración deben tener límites, idempotencia, auditoría y reconciliación independiente.

### A.3 Seguridad antes que velocidad

La prioridad de v1 es una transición de estado pequeña y verificable. El diseño no incorpora contratos inteligentes generales, puentes complejos ni una VM en el primer año. La ausencia de esas funciones limita la superficie de ataque y permite concentrar el trabajo en almacenamiento, consenso, red, wallet y custodia.

Las funciones que no sean necesarias para una transferencia básica deben permanecer fuera del consenso hasta que exista una justificación clara, una especificación formal y una estrategia de auditoría.

## Anexo B — Ciclo de vida de una transacción

### B.1 Creación

La wallet selecciona UTXOs controlados por el usuario, calcula los outputs de destino y cambio, incorpora la comisión y firma la transacción con la clave privada correspondiente. El usuario debe revisar destino, monto, comisión y red antes de autorizar.

Una dirección de destino mal copiada no puede corregirse en la cadena después de la confirmación. Las interfaces deben mostrar la dirección completa en un formato verificable y, cuando sea posible, utilizar códigos QR o mecanismos de libreta de direcciones con controles contra sustitución.

### B.2 Mempool

El nodo receptor comprueba la estructura, el chain ID, las firmas, la existencia de los outpoints y que no exista un doble gasto con otra transacción pendiente. Una transacción aceptada en mempool todavía no está confirmada y puede ser reemplazada por una reorganización o quedar fuera del bloque.

La capacidad del mempool está limitada. La implementación actual rechaza nuevas entradas cuando alcanza el límite configurado, en lugar de desalojar silenciosamente transacciones ajenas. La política de prioridad por fee-rate queda para una versión posterior.

### B.3 Inclusión y confirmación

El minero selecciona transacciones y arma una coinbase con el subsidio permitido y las comisiones. Los nodos verifican que la coinbase no exceda el máximo y que la primera transacción del bloque sea válida. La inclusión en un bloque representa una confirmación; cada bloque posterior agrega profundidad.

La plataforma debe definir distintos niveles operativos de confirmación para depósitos y retiros según el monto y el riesgo. Esos niveles son una política de servicio, no una modificación de las reglas de consenso.

### B.4 Reorganizaciones

PoW permite que una cadena competidora termine siendo preferida si acumula más trabajo. Un explorador o una plataforma no debe tratar una transacción recién incluida como irreversible. Los sistemas internos deben registrar la altura y el hash del bloque observado, revalidar estados cuando cambia la cadena y evitar liberar fondos duplicados durante una reorganización.

## Anexo C — Modelo económico de la emisión

### C.1 Curva de subsidio

Durante el primer período de mainnet, el subsidio previsto es de 47,5 ZNX por bloque durante 157.680 bloques. Con un intervalo objetivo de 600 segundos, el período equivale aproximadamente a tres años. Luego el subsidio se divide por dos y continúa reduciéndose en períodos sucesivos.

La cantidad efectiva depende del redondeo entero definido por el protocolo. Los valores publicados en materiales comerciales deben utilizar el suministro efectivo calculado por el código, no una suma decimal aproximada que ignore el floor de cada halving.

### C.2 Distribución de recompensas

La emisión minera no es una reserva contable preexistente. Se crea gradualmente cuando se validan bloques. La distribución posterior de recompensas a usuarios, referidos o campañas es una decisión de operación y debe llevar registros separados que permitan distinguir:

- Subsidio creado por consenso.
- Comisiones pagadas al minero.
- Fondos retenidos para operación.
- Premios asignados a usuarios.
- Saldos internos acreditados por la plataforma.

Una campaña puede financiarse con ZNX ya emitido sin cambiar el límite de emisión. En cambio, no puede presentarse como recompensa protocolaria si depende de una aprobación manual, un ledger interno o condiciones comerciales externas.

### C.3 Premine y concentración

El premine representa una concentración inicial significativa. Es un riesgo económico y de gobernanza que debe comunicarse de manera visible. La existencia de un premine no implica por sí sola que las monedas estén disponibles para el público, pero sí exige explicar quién controla las direcciones, qué controles existen y qué restricciones se aplican.

Antes de mainnet se recomienda publicar un esquema de custodia con múltiples responsables, acceso por quórum, registro de movimientos y procedimientos de emergencia. Si se adopta vesting o lock-up, los contratos o mecanismos utilizados deberán poder verificarse y sus excepciones deberán ser públicas.

## Anexo D — Gobernanza y cambios de protocolo

### D.1 Gobernanza operativa

La v1 no define un token de gobierno ni una votación on-chain. Las decisiones iniciales corresponden al equipo que desarrolla y opera el proyecto, con revisión técnica y comunicación pública. Esto no debe presentarse como descentralización plena.

La operación de bootnodes, exploradores, custodias y servicios de plataforma puede estar centralizada aunque la producción de bloques sea abierta. La documentación debe diferenciar descentralización de consenso, disponibilidad de infraestructura y control económico.

### D.2 Proceso de actualización

Un cambio de consenso debe tener una propuesta versionada, una implementación de referencia, pruebas de compatibilidad, fecha de activación y procedimiento de rollback cuando sea técnicamente posible. Los cambios que afectan emisión, supply, premine o reglas de validación requieren un aviso destacado y no deben activarse de manera silenciosa.

Para cambios que no sean de consenso, el equipo puede actualizar servicios de aplicación con un ciclo más corto, siempre que no modifique retroactivamente saldos, condiciones ya aceptadas o registros de auditoría.

## Anexo E — Custodia y controles operativos

### E.1 Wallets de usuario

Las claves privadas de usuarios deben generarse localmente cuando sea posible, cifrarse en reposo y no registrarse en logs. La pérdida de una clave autocustodiada puede ser irrecuperable. Las comunicaciones de producto deben dejar claro si el usuario tiene autocustodia o si Zend X mantiene una wallet custodiada.

### E.2 Wallet de custodia

La wallet de custodia debe operar en un proceso separado, con autenticación fuerte, red privada y permisos mínimos. El backend no debe recibir ni almacenar claves privadas. Los retiros deben tener límites por usuario, controles de velocidad, revisión de cambios de dirección y posibilidad de pausa operativa ante incidentes.

El servicio debe registrar solicitud, autorización, firma, envío, hash de transacción, confirmaciones, resultado de reconciliación y cualquier reintento. Los reintentos deben ser idempotentes para evitar enviar dos veces una misma orden.

### E.3 Recuperación ante incidentes

El proyecto debe mantener procedimientos documentados para pérdida de servidor, corrupción de almacenamiento, compromiso de credenciales, error de despliegue y sospecha de compromiso de claves. Las copias de seguridad deben probarse restaurándolas en un entorno aislado; una copia no verificada no es una estrategia de recuperación confiable.

## Anexo F — Privacidad y cumplimiento

La blockchain pública puede exponer direcciones, montos, tiempos y relaciones entre transacciones. Una dirección no contiene necesariamente el nombre legal del usuario, pero la combinación con datos de una plataforma, depósitos, retiros, IPs o información de verificación puede permitir identificar actividad.

Zend X debe definir qué datos se almacenan on-chain, qué datos se mantienen off-chain, durante cuánto tiempo se conservan y quién puede acceder a ellos. No se debe colocar información personal, documentos, contraseñas ni datos bancarios en transacciones públicas.

La operación de una plataforma con custodia, conversión, retiros o servicios financieros puede activar obligaciones de licenciamiento, AML, KYC, reportes, sanciones, protección del consumidor y tratamiento de datos. El código de la blockchain no determina por sí mismo la clasificación jurídica de ZNX ni exonera a la empresa de esas obligaciones.

El lanzamiento comercial debe estar precedido por un análisis jurídico escrito por profesionales habilitados en cada jurisdicción objetivo. Ese análisis debe cubrir la naturaleza del activo, la oferta o distribución inicial, la publicidad, la custodia, la conversión a moneda fiat, los proveedores de liquidez y las restricciones geográficas.

## Anexo G — Modelo de amenazas

### G.1 Amenazas de consenso

Un atacante con suficiente hashpower puede reorganizar bloques recientes, censurar transacciones o intentar un doble gasto. Las mitigaciones son aumentar confirmaciones, monitorear reorgs, distribuir minería, mantener nodos independientes y evitar liberar montos elevados con una sola confirmación.

### G.2 Amenazas de red

Un atacante puede intentar aislar un nodo, saturar sus conexiones, propagar mensajes inválidos o explotar diferencias de implementación. Los límites de conexiones, el scoring de peers, los strikes, los timeouts, el backfill acotado y la validación estricta reducen el riesgo, pero no reemplazan una red diversa y un descubrimiento robusto de peers.

### G.3 Amenazas de wallet y custodia

El phishing, malware, reutilización de contraseñas, filtración de backups, errores de autorización y compromiso del servidor pueden provocar pérdida de fondos. La defensa requiere separación de funciones, MFA, límites, revisión humana para operaciones sensibles, monitoreo, cifrado y educación del usuario.

### G.4 Amenazas de plataforma

Un saldo interno incorrecto, una integración duplicada, un error de precio o una falla de reconciliación puede causar pérdidas aunque la cadena no tenga ningún bug. La plataforma debe poder detener depósitos o retiros sin alterar la cadena y debe comunicar el estado del incidente de forma clara.

## Anexo H — Métricas públicas

Antes de mainnet se recomienda publicar un tablero con altura, hash de punta, tiempo medio de bloque, dificultad, hash rate estimado, número de peers, tasa de reorganizaciones, transacciones confirmadas, tamaño de mempool y estado de los servicios críticos.

Las métricas deben indicar su fuente, frecuencia y limitaciones. El hash rate calculado a partir de una ventana corta es una estimación; no debe presentarse como una medición exacta de toda la red. Las estadísticas de usuarios y volumen de plataforma deben distinguirse de las métricas on-chain.

## Anexo I — Explorador y verificabilidad

El explorador debe permitir consultar bloques, transacciones, direcciones y UTXOs sin convertir la interfaz en la única fuente de verdad. Cada dato importante debe poder contrastarse mediante RPC o ejecutando un nodo propio.

Las respuestas de API deben indicar altura, hash, estado de confirmación y fecha de actualización. Si existe una demora de indexación, debe mostrarse. El explorador no debe ocultar una reorganización ni presentar como final un dato que todavía puede cambiar.

## Anexo J — Política de comunicación

La publicidad debe diferenciar hechos actuales, objetivos, estimaciones y posibilidades futuras. Frases como “suministro limitado”, “red descentralizada”, “disponible”, “garantizado” o “seguro” deben utilizarse solo con el alcance que pueda demostrarse.

No debe prometerse precio, rendimiento, liquidez, listado, rentabilidad ni recuperación de fondos. Los beneficios de la plataforma pueden estar condicionados por verificación, jurisdicción, disponibilidad de producto y reglas contra abuso.

Los cambios de documentación deben conservar un historial. Cuando una cifra cambie, la nueva publicación debe explicar la anterior, la fecha del cambio y si afecta a usuarios, mineros, custodios o inversores.

## Anexo K — Criterios de lanzamiento

Mainnet no debe activarse únicamente porque el nodo produzca bloques. Como mínimo, el criterio de lanzamiento debe incluir:

1. Código de consenso revisado y congelado para la versión inicial.
2. Génesis reproducible con hashes y direcciones verificadas.
3. Pruebas multi-nodo en red pública durante un período sostenido.
4. Pruebas de recuperación de almacenamiento y claves.
5. Auditoría externa o revisión equivalente documentada.
6. Monitoreo, alertas, procedimientos de incidente y responsables de guardia.
7. Términos de servicio, privacidad, AML/KYC y evaluación regulatoria aprobados.
8. Publicación de la distribución, custodia y condiciones del premine.
9. Política de depósitos, retiros, confirmaciones y pausas operativas.
10. Comunicación pública de riesgos y estado real del lanzamiento.

Si un criterio no se cumple, el proyecto debe mantener la red en testnet o demorar la disponibilidad comercial. Un calendario aproximado no debe imponerse sobre un bloqueo de seguridad o cumplimiento.

## Anexo L — Testnet y participación comunitaria

La testnet permite que terceros ejecuten nodos y descubran problemas antes de que existan fondos reales. Los participantes deben recibir instrucciones para obtener el software, verificar releases, configurar peers, consultar el estado y reportar vulnerabilidades.

Los fondos de testnet no deben venderse, intercambiarse ni anunciarse como anticipos del mainnet. Si existiera un programa de recompensas por bugs o participación, sus reglas deben estar publicadas y debe aclararse que no crea derechos sobre ZNX de mainnet.

Los reportes de vulnerabilidades deben gestionarse mediante un canal privado cuando su publicación inmediata pueda poner fondos o disponibilidad en riesgo. Una vez corregido el problema, el proyecto debería publicar un resumen técnico y la versión que lo resolvió.

## Anexo M — Dependencias y licencias

El proyecto depende de bibliotecas de criptografía, networking, serialización, almacenamiento y runtime. Las versiones deben fijarse, auditarse y actualizarse mediante un proceso controlado. Una vulnerabilidad en una dependencia puede afectar el nodo aunque la lógica propia sea correcta.

Las licencias del código propio y de las dependencias deben revisarse antes de distribuir binarios, imágenes Docker, aplicaciones móviles o servicios comerciales. La publicación del whitepaper no reemplaza la publicación de avisos de licencia ni define por sí sola los derechos sobre marcas, logos o software.

## Anexo N — Interoperabilidad futura

Los puentes hacia otras redes no forman parte del alcance de v1. Un puente introduce custodios, contratos, relayers, mensajes cross-chain y nuevos supuestos de seguridad. No debe publicitarse compatibilidad con otra red hasta que exista una implementación revisada y un proceso claro para pausas y recuperación.

Las futuras integraciones deberían preferir estándares simples y limitar el valor bloqueado durante la etapa inicial. La existencia de una dirección o un par de trading no demuestra que exista un puente seguro ni una convertibilidad garantizada.

## Anexo O — Cierre

ZNX se encuentra en una etapa de construcción y validación. El objetivo de este whitepaper es convertir las decisiones técnicas y económicas actuales en un documento revisable, no presentar como terminado lo que todavía está pendiente.

La versión pública debe permanecer alineada con el código, el génesis, los términos legales y la operación real. Si alguno de esos elementos contradice este documento, debe corregirse la documentación o el producto antes de solicitar confianza del público.

## Anexo P — Especificación funcional de la red

### P.1 Nodo completo

Un nodo completo descarga y valida bloques, mantiene el conjunto UTXO y participa en la propagación de transacciones y bloques. La validación local no depende de que un explorador, una wallet web o un servidor de Zend X confirme el resultado. Un operador puede ejecutar el nodo en infraestructura propia y comprobar la punta de la cadena mediante RPC.

El nodo debe conservar suficiente información para reconstruir el estado y aplicar las reglas de reorg definidas por consenso. Los datos de bloques, índices, UTXOs y undo data deben tener un esquema versionado. Una actualización que cambie el formato debe incluir migración o una forma documentada de reconstruir el estado desde el génesis.

### P.2 Minero

El minero consulta transacciones pendientes, construye el encabezado, calcula el objetivo esperado y busca un nonce válido. El parámetro `miner-address` determina la dirección que recibe la coinbase. Omitirlo permite ejecutar un nodo que valida y sincroniza sin competir por bloques.

La minería no debe describirse como una rentabilidad garantizada. El resultado depende del hashpower, la dificultad, el tiempo de actividad, el costo energético, la conectividad, las comisiones y la competencia de otros mineros. Las recompensas pueden ser pequeñas, irregulares o nulas durante períodos prolongados.

### P.3 Wallet

La wallet genera o importa claves, deriva direcciones, consulta UTXOs, selecciona inputs, calcula cambio, firma y envía transacciones. La interfaz debe mostrar claramente si está conectada a mainnet, testnet o devnet. Una misma apariencia visual no puede ocultar una diferencia de red.

Las copias de seguridad deben incluir instrucciones para restaurar el keystore y la contraseña, pero nunca deben solicitar al usuario que envíe su clave privada al equipo de soporte. El soporte no puede recuperar fondos de una wallet autocustodiada si el usuario perdió sus credenciales.

## Anexo Q — Diseño de datos y auditoría

### Q.1 Trazabilidad on-chain

Cada bloque tiene altura, hash de encabezado, referencia a su padre, objetivo de dificultad, raíz de transacciones, timestamp y nonce. Cada transacción debe poder relacionarse con sus inputs, outputs y bloque de inclusión. Esta trazabilidad permite comprobar el origen de un saldo sin confiar únicamente en un número mostrado en una interfaz.

Un registro de plataforma debe almacenar también el identificador on-chain, la altura observada, la cantidad de confirmaciones en el momento de la acreditación y el estado de reconciliación. En caso de una divergencia, esos datos deben permitir reconstruir qué vio el sistema y qué decisión tomó.

### Q.2 Logs y datos sensibles

Los logs operativos deben ser útiles para investigar fallas, pero no deben incluir claves privadas, contraseñas, tokens de autenticación, documentos personales ni secretos de recuperación. Los identificadores de usuario deben minimizarse o pseudonimizarse cuando no sea necesario revelar identidad.

Los logs de custodia requieren retención, control de acceso y protección contra alteración. Un operador no debería poder borrar sin registro una orden de retiro, cambiar el destinatario después de firmar o ocultar un error de reconciliación.

### Q.3 Auditoría interna

La auditoría interna debe comparar periódicamente el ledger de la plataforma con UTXOs controlados por la custodia, retiros enviados, depósitos confirmados, comisiones y saldos pendientes. Las diferencias deben tener un estado explícito: investigando, corregida, compensada o cerrada con justificación.

La reconciliación no debe corregirse modificando silenciosamente un saldo histórico. Cuando se necesita un ajuste, debe existir un asiento compensatorio con motivo, autorizador, fecha y referencia al incidente original.

## Anexo R — Economía de usuarios y productos

### R.1 Diferencia entre saldo y utilidad

Poseer ZNX no otorga automáticamente acceso a todos los productos de Zend X. Un producto puede exigir identidad verificada, residencia elegible, nivel de riesgo, límites de operación, disponibilidad de liquidez o aceptación de términos específicos.

Del mismo modo, un usuario puede acceder a una función utilizando ZNX sin que eso cree derechos sobre la empresa, sus ingresos, sus activos ni sus decisiones de gobierno. El token nativo y la relación contractual con la plataforma deben explicarse por separado.

### R.2 Cashback, referidos y premios

Los programas de cashback, referidos y premios son incentivos comerciales. Sus condiciones deben indicar elegibilidad, límites, vencimientos, controles contra fraude, tratamiento de cancelaciones y jurisdicciones excluidas. Un beneficio anunciado en ZNX puede estar denominado en unidades, pero su acreditación puede depender de eventos off-chain y de una verificación posterior.

Las campañas no deben utilizar el supply máximo como si fuera un presupuesto disponible. Solo pueden distribuirse fondos que hayan sido emitidos, reservados legalmente o asignados mediante un mecanismo que esté descrito y controlado. Cambiar una campaña no cambia el calendario de emisión de la blockchain.

### R.3 Liquidez y mercados

La existencia de un par de trading no garantiza profundidad, continuidad ni precio justo. La liquidez puede cambiar por condiciones de mercado, restricciones regulatorias, decisión de proveedores o interrupciones técnicas. El proyecto debe evitar presentar una cotización puntual como valor intrínseco o precio garantizado.

Los usuarios deben conocer la diferencia entre una transferencia on-chain, una operación interna de exchange y una operación P2P. Cada una tiene contrapartes, riesgos de liquidación, tiempos y mecanismos de reversión diferentes.

## Anexo S — Marco legal de publicación

### S.1 Naturaleza del documento

El whitepaper es una descripción técnica y económica del proyecto. No sustituye términos de uso, política de privacidad, contrato de custodia, acuerdo de afiliados, política de riesgos ni documentos exigidos por un regulador. En caso de contradicción, los documentos contractuales válidos y la legislación aplicable determinan la relación jurídica correspondiente.

### S.2 Distribución pública

Antes de ofrecer, vender, asignar o promocionar ZNX en una jurisdicción, debe analizarse si esa actividad constituye una oferta de activos, un servicio de pago, una actividad de cambio, una operación de custodia, una actividad de mercado o cualquier otra categoría regulada. El análisis debe considerar el diseño del activo y la forma concreta en que se comercializa, no solo su nombre técnico.

La comunicación debe evitar llamados a invertir, estimaciones de rendimiento y mensajes que sugieran que el equipo trabajará para aumentar el valor de las tenencias. También debe identificar restricciones territoriales, requisitos de elegibilidad y riesgos materiales.

### S.3 Protección de consumidores

La interfaz debe informar comisiones, tiempos estimados, límites, condiciones de cancelación y riesgos de pérdida antes de pedir confirmación. Las comunicaciones deben ser comprensibles para personas no técnicas. En operaciones irreversibles, el usuario debe tener una oportunidad razonable de revisar el destino y el monto.

La atención al cliente no debe prometer reversión de una transacción confirmada. Si existe un proceso de compensación comercial, debe distinguirse expresamente de una reversión en la blockchain.

### S.4 Datos personales

La empresa debe documentar la base legal para recolectar datos, los fines, los destinatarios, los períodos de retención y los mecanismos de derechos del titular. Las direcciones on-chain deben tratarse como potencialmente vinculables a identidad cuando la plataforma pueda asociarlas con una cuenta verificada.

## Anexo T — Plan de pruebas

### T.1 Pruebas unitarias

Las reglas de montos, firmas, serialización, coinbase, halving, dificultad, merkle roots, UTXO y reorganización deben tener pruebas deterministas. Las pruebas de consenso deben incluir límites, valores cero, máximos enteros, timestamps extremos, bloques inválidos y datos malformados.

### T.2 Pruebas de integración

La red debe probar nodos con distintas latencias, reinicios, pérdida de mensajes, peers que envían bloques fuera de orden, cadenas divergentes y sincronización desde altura cero. Las pruebas deben ejecutarse con binarios reales y no únicamente con mocks.

### T.3 Fuzzing

Los parsers de transacciones, bloques, mensajes P2P, RPC y keystores deben recibir entradas aleatorias y casos generados. El objetivo es encontrar panics, desbordamientos, loops no acotados, consumo excesivo de memoria y diferencias entre validadores.

### T.4 Pruebas de carga

La prueba de carga debe medir propagación, validación, escritura en RocksDB, consulta RPC, tamaño de mempool y recuperación. Un nodo que funciona en laboratorio con pocos bloques puede degradarse cuando conserva meses de historial o procesa muchas transacciones concurrentes.

### T.5 Criterio de aprobación

Un test exitoso no demuestra que no existan vulnerabilidades. El criterio de aprobación debe combinar cobertura, revisión manual, resultados de herramientas, ausencia de fallos conocidos críticos y capacidad del equipo para detectar y responder a una anomalía en producción.

## Anexo U — Operación de mainnet

El lanzamiento requiere un calendario operativo para bootnodes, endpoints RPC, explorador, documentación de wallet, releases firmadas y canales de incidentes. Los binarios distribuidos deben permitir verificar versión, checksum y procedencia. Las imágenes Docker deben construirse desde fuentes versionadas y no depender de etiquetas mutables sin digest.

Los cambios de infraestructura deben tener revisión, ventana de despliegue y plan de vuelta atrás. Un cambio de configuración de dificultad, custodio o endpoint no debe mezclarse con una actualización de consenso sin comunicarlo como dos cambios independientes.

El equipo debe definir quién responde ante una caída de nodo, un ataque de red, un aumento de reorgs, una discrepancia de supply o un retiro sospechoso. El plan de guardia debe incluir contactos alternativos y una lista de acciones que puedan ejecutarse sin improvisación.

## Anexo V — Publicación y preservación documental

La copia canónica del whitepaper debe vivir en el repositorio público, acompañada por su historial de cambios. La web debe servir una copia visible y enlazar al archivo fuente de GitHub. Cuando se publique una nueva versión, la página debe mostrar versión, fecha y estado, y la versión anterior debería permanecer accesible para comparar cambios.

IPFS puede utilizarse como copia adicional para preservar el documento y permitir que terceros lo obtengan desde múltiples gateways. Un CID prueba la integridad del contenido identificado, pero no prueba por sí solo quién lo publicó, cuándo fue publicado ni que el contenido sea correcto. La página debe enlazar el CID junto con la versión, el hash y la fuente de GitHub.

La publicación en IPFS no sustituye backups, control de versiones, almacenamiento web ni una política de actualización. Si el documento contiene datos que luego se descubren erróneos, la inmutabilidad de una copia no elimina la obligación de publicar una corrección visible.

## Anexo W — Matriz de responsabilidades

| Área | Responsable primario | Evidencia esperada |
|---|---|---|
| Código de consenso | Equipo técnico | Repositorio, tests y revisión |
| Génesis y premine | Equipo fundador y custodios | Hash, direcciones y procedimiento de custodia |
| Wallet y claves | Usuario o custodio según modalidad | Keystore, backups y controles |
| Depósitos y retiros | Operación de plataforma | Reconciliación y logs de custodia |
| AML/KYC y restricciones | Área legal/compliance | Políticas y análisis por jurisdicción |
| Disponibilidad de nodos | Infraestructura | Monitoreo, alertas y runbooks |
| Comunicación pública | Equipo responsable del producto | Versiones, avisos y changelog |
| Auditoría | Revisor independiente | Informe, alcance y remediación |

La matriz no convierte a una persona o área en garante de resultados financieros. Su objetivo es evitar zonas sin dueño durante el desarrollo y la operación.

## Anexo X — Glosario

**Address:** representación codificada de una clave pública o destino de fondos.  
**Block:** conjunto de transacciones y encabezado aceptado por las reglas de consenso.  
**Coinbase:** transacción especial que asigna subsidio y comisiones al productor del bloque.  
**Devnet:** red de desarrollo sin valor económico y separada de mainnet.  
**Genesis:** configuración y bloque inicial de una red.  
**Halving:** reducción periódica del subsidio de minería.  
**Mainnet:** red destinada a operar con fondos y condiciones económicas reales.  
**Mempool:** conjunto local de transacciones pendientes de inclusión.  
**Premine:** asignación directa incluida en el génesis, separada de la emisión minera.  
**PoW:** Prueba de Trabajo, mecanismo que selecciona productores mediante capacidad de cómputo.  
**UTXO:** salida no gastada que representa fondos disponibles para una transacción posterior.  
**Reorg:** reorganización de la cadena cuando otra rama obtiene preferencia por trabajo acumulado.  
**RPC:** interfaz de consulta o envío de operaciones al nodo.  
**CID:** identificador de contenido utilizado por IPFS para referenciar datos por su hash.
