# Arquitectura de Vento OS

## Estado y destino

Existen tres proyectos de desarrollo identificados en la revisión inicial. La [auditoría](https://github.com/vento-group-sas/vento-shell/issues/1062) debe contrastar su uso real y las ramas desplegadas. El nombre de un proyecto no acredita el ambiente ni su contenido.

El objetivo es un proyecto Supabase compartido por ambiente, con desarrollo separado de producción. Mantener aplicaciones y despliegues independientes. La consolidación queda pendiente de auditoría y ensayo.

| Responsable | Alcance |
|---|---|
| Shell | Migraciones comunes, acceso de empleados, sedes y contratos compartidos. |
| Core | Solo datos que necesitan varios módulos. Antes de crear tablas, comprobar si ya hay una fuente válida. |
| Pass | Catálogo comercial, personalizaciones, precios por canal, disponibilidad, clientes y pedidos. |
| Pass privado | Operaciones internas restringidas. Mantener fuera de la API pública. |
| Pulso | Caja y salón cuando se retome el módulo. |

## Límites

Pass puede vender un cappuccino con un suplemento por leche vegetal sin consultar una receta ni descontar existencias. Conservar identificadores estables para relacionarlos con inventario cuando exista esa integración. Evitar escrituras directas en tablas ajenas. Documentar el contrato al aparecer el segundo consumidor.

Separar permisos de clientes y empleados. Probar acceso permitido y denegado por sede y rol mediante privilegios y RLS. Los esquemas comparten capacidad y fallos. Revisar aislamiento adicional si aparecen requisitos concretos de disponibilidad o carga.

## Transición

Identificar el origen de cada migración existente antes de centralizar su ejecución en Shell. Evitar duplicar historiales. Comparar identidades, archivos, políticas, funciones, integraciones y trabajos programados. Ensayar restauración y reversión en un entorno aislado. Validar catálogo, pagos y acceso antes de cambiar conexiones. Cualquier retiro de un proyecto requiere decisión explícita y respaldo restaurable.
