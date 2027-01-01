# Arquitectura de Cifrado y Seguridad en Portátil

Bienvenido al proyecto: **ARQUITECTURA CIFRADO**. Este proyecto tiene como fin proporcionar una explicación asertiva de los conceptos de la encriptación, cifrado y privacidad del usuario.

Documento técnico principal: **[GUIA_DE_CIFRADO.md](GUIA_DE_CIFRADO.md)**

Aquí vemos a continuación una tabla de contenidos de este proyecto (lo que ya está y lo que falta):

| Bloque | Contenido | Estado |
| :--- | :--- | :--- |
| 1. Modelo de amenaza | Alcance físico/remoto, activos, partición principal y sistema señuelo, riesgos asumidos | Completado |
| 2. Arquitectura física del SSD | Celdas `NAND` (`SLC`/`MLC`/`TLC`/`QLC`), controlador, `FTL` (`LBA`) y recolección de basura | Completado |
| 3. `TRIM` en Dual-Boot | Funcionamiento en el `FTL`, fuga de bloques libres en volúmenes cifrados y decisión por partición | Completado |
| 4. Remanencia y ruido (`CSPRNG`) | Bloques jubilados, límites de sobreescritura (`NIST SP 800-88`) y llenado con `BLAKE2s` + `ChaCha20` | Completado |
| 5. Cifrado `AES-256` | Jerarquía de claves, `key schedule`, transformaciones de las 14 rondas y aceleración `AES-NI` | Completado |
| 6. Modos `ECB` vs. `XTS` | Fuga de patrones en `ECB`, *sector tweak* en `XTS`, maleabilidad y decisión sobre integridad | Completado |
| 7. Cabecera `LUKS2` y `--header` | Zona 1 (cabecera binaria), Zona 2 (metadatos `JSON`), Zona 3 (`Keyslots Area`, `Argon2id` y `AF-Splitter`) y cabecera separada en `USB` | Completado |
| 8. Tabla `GPT` y Dual-Boot | Estructura `LBA` de `GPT`, `Type GUIDs`, banderas de atributos y convivencia con Windows 11 | Pendiente |
| 9. Memoria `RAM`, `Swap` y energía | Remanencia en `DRAM` (*Cold Boot*), riesgos de suspensión, `swap` e `IOMMU` | Pendiente |
| 10. Cadena de arranque (`UEFI`) | `Secure Boot`, firmado con `sbctl`, imagen `UKI` en el `USB`, `TPM 2.0` y procesador de seguridad | Pendiente |
| 11. Guía de instalación y respaldos | Procedimiento paso a paso Día 0, clonado del segundo `USB`, `restic`/`rclone` y pruebas en `QEMU/KVM` | Pendiente |
| 12. Conclusión | Cierre arquitectónico, verificación final y revisión de seguridad | Pendiente |
| Versión `PDF` | Exportación maquetada de la documentación completa | Pendiente |
| Blog técnico | Publicación web de la documentación y demás proyectos | Pendiente |
| Script y manual de usuario | Automatización asistida de instalación/auditoría junto con su manual de uso | Pendiente |

## Licencia

Este proyecto está bajo la licencia [MIT](LICENSE).
