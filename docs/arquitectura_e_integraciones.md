# Arquitectura e integraciones — observatorios_crud

> Estado: resumen histórico consolidado. La vista canónica verificada está en
> [`sdd/arquitectura-as-is.md`](sdd/arquitectura-as-is.md) y la matriz en
> [`sdd/matriz_interacciones.md`](sdd/matriz_interacciones.md).

## Arquitectura del repositorio
- Stack: Django + DRF + Elasticsearch.
- Patrón principal: API REST por apps de dominio con capa común para operación en índices.

## Diagrama de contexto
```mermaid
flowchart LR
  C[observatorios_cliente] -->|CRUD REST y metadatos| CRUD[observatorios_crud]
  C -->|carga consulta reemplazo eliminación| GD[Gestor Documental]
  MID[observatorios_mid legado] -.->|datosArchivo no verificado| CRUD
  CRUD --> ES[(Elasticsearch)]
```

## Interacciones esperadas
| Sistema origen | Interacción | Resultado |
|---|---|---|
| `observatorios_cliente` | Consumo de endpoints `api/v1` | Operación funcional del módulo observatorios |
| `observatorios_cliente` | Gestor para binarios/visualización y CRUD para metadatos | Binario separado de metadatos/hash; visor con GET directo al Gestor |
| `observatorios_crud` | Campos y registros documentales | Persiste metadatos/hash; no transmite el binario |
| `observatorios_mid` | Código legado hacia `datosArchivo` | [INFERIDO] no operativo con el modelo actual |

## Riesgos técnicos
- Configuración sensible de seguridad y entorno debe endurecerse por ambiente.
- Acoplamiento alto a disponibilidad de Elasticsearch.
- Contratos entre versiones de API y consumidores deben formalizarse.

## Entregables SDD

- [Inventario de endpoints](api/openapi.yaml).
- [Compatibilidad de contratos](api/diferencias-contrato.md).
