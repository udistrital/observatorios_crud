# Arquitectura distribuida SDD (referencia local)

> Estado: referencia histórica. Consulte
> [`arquitectura-as-is.md`](arquitectura-as-is.md) para la vista verificada.

## Contexto
`observatorios_crud` forma parte de una arquitectura distribuida de 3 repositorios separados.

## Límites de responsabilidad
- **CRUD (este repo)**: API de dominio y persistencia/indexación.
- **observatorios_cliente**: consumo UI.
- **Gestor Documental**: almacenamiento binario; cliente lo consume para
  carga/consulta/reemplazo/eliminación.
- **observatorios_mid**: dependencia legada para un flujo `datosArchivo` no verificado.

## Integraciones críticas
1. Cliente -> CRUD (`api/v1/*`).
2. Cliente -> Gestor Documental para binarios, incluido `GET document/{hash}`.
3. Cliente -> CRUD para metadatos (`campos/datos/*`).
4. MID -> CRUD (`datosArchivo/*`) como integración legada.
