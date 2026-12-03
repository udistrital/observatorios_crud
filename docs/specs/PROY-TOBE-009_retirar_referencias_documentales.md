# PROY-TOBE-009 Retirar referencias documentales cifradas

## Identidad

| Campo | Valor |
|---|---|
| Sistema dueño | `observatorios_crud` |
| Estado | implementado; despliegue a producción bloqueado |
| Fecha | 2026-12-03 |
| Evidencia histórica | padre `f51497c` del cambio `156d5f1` |
| Dependencia coordinada | Cliente `PROY-TOBE-010` |

## Historia de usuario

**Como** equipo de Observatorios, **quiero** retirar del CRUD el mecanismo de
referencias cifradas que ya no consumirá el cliente, **para** restaurar el contrato
histórico sin conservar código, secretos o endpoints obsoletos.

## Alcance implementado

- Retiro de `POST /api/{version}/campos/documentos/referencias/`.
- Retiro de `GET /api/{version}/campos/documentos/{referencia}/`.
- Eliminación de vistas, serializer, `apps/campos/documentos.py`, cifrado Fernet,
  proxy HTTP, validación de TTL, spool, tasa/concurrencia y pruebas exclusivas.
- Eliminación de `DOCUMENT_REFERENCE_KEY`, `GESTOR_DOCUMENTAL` y constantes del
  proxy en settings/plantillas/scripts.
- Eliminación de la dependencia `cryptography` incorporada solo para Fernet.
- Restauración de OpenAPI y configuración Gunicorn al estado anterior.
- Conservación de estructuras, campos, registros, paginación, tipo Enlace y vista
  previa temporal de Office.

## Criterios de aceptación

1. `apps/campos/urls.py` no registra rutas `/campos/documentos/*`.
2. No quedan imports, settings, dependencias ni pruebas ejecutables del mecanismo.
3. OpenAPI no publica las rutas retiradas.
4. `manage.py check` y `manage.py test apps.campos` aprueban con Python 3.11.
5. El despliegue se coordina con el cliente: publicar primero o simultáneamente el
   visor restaurado evita que un cliente antiguo reciba 404.

## Seguridad y compatibilidad

Los enlaces `v1_` antiguos dejan de funcionar porque se retiraron clave y
descifrado. El cliente vuelve a consultar directamente el Gestor por hash. La
inspección estática de ese servicio no demuestra una ACL usuario/documento ni uso
del Bearer, por lo que **producción queda bloqueada** hasta implementar autorización
efectiva y aprobar una prueba de denegación al sustituir el ID.

## Verificación

- `manage.py check`: aprobado.
- `manage.py test apps.campos`: 16/16 aprobadas.
- Suite global: 18 pruebas encontradas; 2 de `apps.observatorios` bloqueadas por
  Elasticsearch 403 al crear `test_observatorios`, no por este cambio.
- Sin prueba end-to-end con navegador, gateway, Elasticsearch y Gestor reales.
