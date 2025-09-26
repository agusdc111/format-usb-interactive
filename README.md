# DiskPart USB Pro — Formateador Interactivo (Batch)

Script batch para Windows que **deja tu USB como nuevo** con `diskpart`, en modo **Simple** o **Avanzado**.  
Incluye: limpieza (`clean` / `clean all`), **MBR/GPT**, **exFAT/FAT32/NTFS**, **rápido/completo**, etiqueta, letra de unidad, tamaño de partición (todo o MB), **tamaño de cluster**, y **fix de solo lectura**.  
Genera **logs** en el Escritorio.

> ⚠️ **Advertencia**: este script puede **borrar completamente** un disco. Úsalo con mucho cuidado y confirma siempre el **número de disco** correcto.

---

## ✨ Características

- **Modo Simple**: MBR + exFAT + formateo **rápido** usando todo el disco (lo más compatible y veloz).
- **Modo Avanzado**:
  - Limpieza: `clean` (rápido) o `clean all` (escribe ceros a todo el disco; **muy lento**).
  - Esquema: **MBR** (compatibilidad) o **GPT** (UEFI/moderno).
  - Sistema de archivos: **exFAT / FAT32 / NTFS**.
  - Tipo de formateo: **Rápido** (no verifica sectores) o **Completo** (verifica sectores).
  - **Etiqueta** del volumen (nombre).
  - **Letra de unidad** opcional (o automática).
  - **Tamaño de partición**: 100% o tamaño en **MB**.
  - **Tamaño de cluster** (unidad de asignación): automático o manual.
  - **Quitar atributo de solo lectura** del disco (si quedó bloqueado).
- **Confirmación fuerte**: muestra `list disk` y `detail disk` antes de proceder.
- **Logging**: guarda un log detallado en el Escritorio.

---

## 🧰 Requisitos

- Windows 10 u 11.
- Ejecutar el `.bat` con **permisos de Administrador**.
- `diskpart` (incluido en Windows).

---

## 🚀 Uso rápido

1. Descargá `formatear_usb_pro.bat`.
2. Clic derecho → **Ejecutar como administrador**.
3. Elegí **[1] Modo SIMPLE** o **[2] Modo AVANZADO**.
4. Revisá la salida de `list disk`, ingresá el **número de disco** de tu USB.
5. Confirmá con `detail disk` (S/N).
6. En avanzado, elegí opciones (MBR/GPT, exFAT/FAT32/NTFS, rápido/completo, etc.).
7. Confirmá el **resumen** y procedé.

> 📄 El script guarda un **log** en tu Escritorio con el nombre `usb_format_log_YYYY-MM-DD_HHMMSS.txt`.

---

## 🧭 Modos

### Simple (recomendado para la mayoría)
- **MBR** + **exFAT** + **formateo rápido** + **todo el disco** + **letra automática**.

### Avanzado (control total)
- Podés elegir:
  - **MBR** o **GPT**
  - **exFAT / FAT32 / NTFS**
  - **Rápido** o **Completo**
  - `clean` o `clean all`
  - **Etiqueta**, **letra**, **tamaño** y **cluster**
  - Quitar **solo lectura**

---

## 🔎 Explicación de opciones

- **MBR vs GPT**  
  - **MBR**: máxima compatibilidad (pendrives, BIOS antiguos, dispositivos variados).  
  - **GPT**: estándar moderno (UEFI); útil si lo pedís explícitamente.

- **exFAT / FAT32 / NTFS**  
  - **exFAT**: ideal para archivos **>4GB**; compatible con Windows/macOS/Linux.  
  - **FAT32**: súper compatible pero archivos **máx. 4GB**; en Windows puede fallar si el volumen es **>32GB**.  
  - **NTFS**: Windows, soporta archivos grandes, permisos y compresión.

- **Rápido vs Completo**  
  - **Rápido**: reescribe estructuras del sistema de archivos (**muy veloz**), **no** verifica sectores.  
  - **Completo**: verifica sectores (**muy lento** en USB grandes/lentos).

- **clean vs clean all**  
  - `clean`: borra la tabla de particiones (rápido).  
  - `clean all`: escribe **ceros en TODO** el dispositivo (elimina persistencias; puede tardar **horas**).

---

## 🧪 Ejemplos típicos

- **USB universal, listo ya**: Modo **Simple**.  
- **Borrado “a fondo” antes de vender/donar**: Avanzado → `clean all` + **exFAT** + **MBR**.  
- **Boot media UEFI-only**: Avanzado → **GPT** + **FAT32** (si el tamaño lo permite).  
- **Backups grandes solo en Windows**: Avanzado → **NTFS** + **Completo** (para chequear sectores).

---

## ❗ Limitaciones conocidas

- **FAT32**: Windows no suele formatear volúmenes **>32GB** en FAT32; si falla, usá **exFAT**.  
- **Múltiples particiones** en dispositivos extraíbles: Windows suele montar **solo la primera**.  
- **`clean all`**: extremadamente lento (proporcional al tamaño/velocidad del USB).

---

## 🆘 Troubleshooting

- **“Read-only: Yes”** en `detail disk` → elegí la opción para **quitar solo lectura** y reintentá.  
- **No aparece letra al finalizar** → desconectá y reconectá el USB; o asigná letra en `diskmgmt.msc`.  
- **Falla FAT32 grande** → probá **exFAT** o **NTFS**.  
- **Permisos** → asegurate de ejecutar como **Administrador**.

---

## 🔐 Seguridad y datos

- Este script puede **destruir datos** si seleccionás el disco equivocado.  
- Leé con atención la salida de `list disk` y **confirmá** con `detail disk`.  
- Usá `clean all` únicamente cuando realmente necesites **borrado completo**.

---

## 📦 Archivos

- `formatear_usb_pro.bat` — script principal
- (Opcional) `LICENSE` — MIT

---

## 📄 Licencia

MIT License. Podés usar, modificar y distribuir con atribución.

---

## 🤝 Contribuir

- Sugerencias y PRs son bienvenidos (nuevos presets, mejoras UX, validaciones extra).
- Ideas: **perfil Bootable (EFI + data)**, validación de letra libre, autodetección de tamaño para FAT32.

---

## ✍️ Autor

Hecho con 💻 y cuidado para no brickear discos por error 😅.
