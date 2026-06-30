# Actualizar [Componente]

> Copia este archivo como `docs/actualizaciones/[componente].md` y completa cada sección **antes** de ejecutar la actualización en producción, no después como registro de lo que ya se hizo.

## Objetivo

¿Por qué se actualiza? (seguridad, nueva feature, fin de soporte de la versión actual, compatibilidad con otro componente)

- Versión actual: `vX.Y.Z`
- Versión objetivo: `vX.Y.Z`
- Motivo:

## Requisitos previos

- [ ] Espacio en disco disponible:
- [ ] Ventana de mantenimiento acordada:
- [ ] Dependencias compatibles con la nueva versión:
- [ ] Acceso/credenciales necesarias verificadas

## Backup obligatorio

Sin esto no hay rollback real.

```bash
# Comando de backup específico de este componente
```

- [ ] Backup ejecutado y **verificado** (no solo "ejecutado")
- [ ] Ubicación del backup: `backups/...`

## Pasos de actualización

1.
2.
3.

> Si el paso es repetible, referencia el playbook de Ansible en vez de duplicar el comando aquí: `ansible/playbooks/actualizar-[componente].yml`

## Validaciones posteriores

¿Cómo sabes que funcionó? No es "se ve bien", es algo verificable:

- [ ] `[comando de healthcheck]` devuelve el estado esperado
- [ ] Logs sin errores nuevos en los primeros `[N]` minutos
- [ ] Servicios dependientes siguen funcionando:

## Procedimiento de rollback

> Debe estar probado, no solo descrito. Si nunca se ejecutó, no se puede confiar en él.

1.
2.
3.

## Tiempo estimado de indisponibilidad

- Estimado: `[X minutos]`
- Real (completar después de ejecutar): `[X minutos]`

---

**Última actualización de este procedimiento:** `YYYY-MM-DD` · **Responsable:** `[nombre]`
