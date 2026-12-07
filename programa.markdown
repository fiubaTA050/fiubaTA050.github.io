---
layout: page
title: Programa
permalink: /programa/
---

## Fundamentos transversales

*Marco teórico común a todas las áreas del curso. Establece los modelos y abstracciones necesarias para razonar sobre sistemas donde las fallas parciales, la ausencia de relojes globales y la concurrencia son la norma.*

- Modelos arquitectónicos: cliente-servidor y peer-to-peer
- Modularidad y los límites de la transparencia
- Remote Procedure Call y semánticas de entrega
- Idempotencia y reintentos
- Modelos de falla y tolerancia a fallos
- Causalidad y tiempo: relojes físicos, lógicos y vectoriales
- Modelos de consistencia: linealizabilidad, consistencia eventual, read-your-writes y external consistency
- Modelos de rendimiento: teoría de colas, cuellos de botella y ley de Little
- Load balancing y routing

## Áreas de aplicación

*Los contenidos se organizan en cuatro áreas de aplicación que no son independientes entre sí: los mismos problemas de consenso, replicación y consistencia aparecen en todas ellas. La división busca claridad pedagógica, no fronteras rígidas. Cada área se estudia a partir de papers que describen sistemas reales; los conceptos surgen de esos casos y no de una teoría previa.*

## Área 1 — Cómputo batch

*Cómo coordinar múltiples nodos para ejecutar trabajo de forma correcta, eficiente y tolerante a fallos, tomando como caso el modelo que inauguró el procesamiento masivo de datos en clústeres de hardware commodity.*

- Modelo de programación map-reduce
- Ejecución en el clúster: shuffle y localidad de datos
- Distribución y coordinación de tareas desde un nodo coordinador
- Detección y recuperación de fallos
- Limitaciones del cómputo batch

**Papers:** MapReduce. **Trabajo práctico:** TP1 MapReduce.

## Área 2 — Replicación y consenso

*Replicar un servicio para tolerar fallas obliga a que todas las réplicas acuerden un único orden de operaciones. Esta área estudia ese problema desde los esquemas de replicación con un primario hasta los algoritmos de consenso, y cómo encapsular el consenso en un servicio de coordinación reutilizable.*

- Sharding y replicación
- State transfer y replicación por máquina de estados
- El log como mecanismo de ordenamiento
- Chain replication
- Reconfiguración, split-brain y servicio de configuración
- Mayorías y quórums
- Raft: elección de líder, replicación del log, persistencia y snapshots
- Linealizabilidad y lecturas linealizables sobre Raft
- Servicios de coordinación: watches, locks distribuidos y leases

**Papers:** Chain Replication, Raft, ZooKeeper. **Trabajo práctico:** TP2 Raft.

## Área 3 — Storage

*Persistir datos en múltiples nodos implica navegar trade-offs fundamentales entre consistencia, disponibilidad y performance. Esta área estudia cómo los sistemas reales resuelven esos trade-offs, desde filesystems hasta bases de datos globalmente distribuidas, y qué implica ofrecerlos como servicio gestionado.*

- Filesystems distribuidos
- Trade-offs entre consistencia y disponibilidad
- Consistent hashing
- Replicación sin líder: sloppy quorum y hinted handoff
- Anti-entropía con Merkle trees; gossip y membresía
- Reconciliación de versiones: relojes vectoriales y CRDTs
- Servicios cloud: elasticidad, control plane y data plane, diseño orientado al SLA
- Replicación en bases de datos relacionales: write-ahead log, replicación sincrónica y asincrónica, read replicas
- Dual writes, change data capture e idempotency keys
- Transacciones distribuidas: two-phase locking y two-phase commit
- Timestamp ordering y lecturas transaccionales
- Sagas como alternativa a two-phase commit
- Control de concurrencia multiversión, TrueTime y external consistency
- Consistencia en cachés: look-aside, invalidación, leases y thundering herd

**Papers:** GFS, Dynamo, DynamoDB, Transacciones en DynamoDB, Spanner, Memcache. **Trabajo práctico:** TP3 Mini-DynamoDB.

## Área 4 — Mensajería y procesamiento de streams

*Muchas decisiones no pueden esperar a un procesamiento batch. Esta área estudia los modelos de mensajería que hacen posible la comunicación asíncrona a escala, y cómo procesar flujos de datos en tiempo real con garantías semánticas precisas.*

- Comunicación indirecta y desacople
- Message Oriented Middleware: request-reply y publisher-subscriber
- Colas de trabajo: entrega, reintentos, visibility timeout y dead-letter queues
- Diseño interno de un broker: persistencia, sharding y replicación
- Event streaming: log particionado y consumer groups
- Procesamiento de streams: tiempo de evento frente a tiempo de procesamiento, watermarks y ventanas
- Particionado por clave y reasignación dinámica
- Semántica exactly-once

**Papers:** Kafka, MillWheel.

## Temas complementarios

*Clases especiales a cargo de docentes invitados, que llevan los conceptos del curso a dominios específicos. El caso de blockchain retira los dos supuestos sobre los que descansa todo lo anterior, nodos que cooperan y una autoridad que decide, y estudia cómo un sistema abierto entre participantes que no confían entre sí llega igual a un acuerdo sobre un único orden de eventos.*

- Blockchain: sistemas sin autoridad central, proof of work y proof of stake
- Forks, longest chain y finalidad probabilística
- Modelo UTXO frente al estado global
- Máquinas virtuales distribuidas y smart contracts
- Servicio de modelos de lenguaje a escala
