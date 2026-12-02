-- -
# Resumen TP — Clínica del Parque

> [!abstract] De qué va
> Protección de la **historia clínica digital** en una clínica privada. Una revisión interna detectó **tres hechos**; para cada uno hay que distinguir el **hecho observado** de la **consecuencia posible**, y proponer un **control**, un **responsable** y una **evidencia**.

> [!important] La idea que atraviesa todo el TP
> Un **hecho** no es una **consecuencia**. Que una cuenta figure habilitada **no prueba** que alguien accedió: es una *posibilidad* de acceso. Para saber si se usó, hay que revisar los **registros de actividad**.

---

## 1. El caso

La **Clínica del Parque** usa un sistema de historia clínica digital.

- **Admisión** registra turnos y datos de contacto.
- **Profesionales de salud** consultan y cargan diagnósticos, indicaciones y resultados.
- **RR.HH.** comunica altas y bajas del personal.
- **Sistemas** administra cuentas, perfiles de acceso y backups.

**Los tres hechos detectados:**

1. **Permisos de Admisión** — una cuenta de ese perfil pudo abrir diagnósticos y resultados de laboratorio, funciones que exceden sus tareas.
2. **Cuenta activa tras una desvinculación** — una médica terminó su vínculo hace 10 días y su cuenta sigue habilitada.
3. **Restauración sin evidencia** — hay backups diarios, pero nunca se documentó una prueba de restauración que demuestre que se puede recuperar una historia clínica.

---

## 2. Qué pedía la consigna vs. qué quedó en el TP

| # | Qué pedía | Qué entregué |
|---|---|---|
| 1 | Tabla con leyes e ISO 27001, diferencia ley/estándar/política, regla interna de permisos y fuentes | Tabla de 3 referencias + distinción + regla de **mínimo privilegio** + materiales |
| 2 | Matriz: una fila por hecho con consecuencia, propiedad CID, control, responsable y evidencia | Matriz de los 3 hechos + el ejemplo resuelto del enunciado |
| 3 | Procedimiento de baja (4–6 pasos) + registro de baja en anexo | Procedimiento de **6 pasos** con plazos y verificación + registro en anexo |
| 4 | Diseño escrito de una prueba de restauración con criterios de éxito | Prueba completa: copia, comparación, acceso, evidencia y criterios |
| 5 | Mensaje a Dirección (≤120 palabras) priorizando una situación | Mensaje de **119 palabras** priorizando la cuenta habilitada |

**Entrega:** informe de hasta 5 páginas + anexo, con datos ficticios. → Quedó en **6 páginas** (carátula + 4 de desarrollo + anexo), dentro del límite.

---

## 3. Los tres hechos (tabla para memorizar)

| Hecho | Propiedad afectada | Control | Responsable | Evidencia |
|---|---|---|---|---|
| Admisión ve diagnósticos/resultados | **Confidencialidad** | Perfil por mínimo privilegio: solo turnos y contacto | Sistemas + resp. de Admisión | Captura del perfil antes/después |
| Cuenta de médica desvinculada sigue activa | **Confidencialidad** | Deshabilitar + revisar logs + procedimiento de baja | Sistemas (aviso de RR.HH.) | Registro de baja (anexo) |
| Backups diarios sin prueba de restauración | **Disponibilidad** (e integridad) | Prueba de restauración periódica con criterios | Sistemas (backups) | Acta de la prueba |

> [!tip] Tríada CID
> **C**onfidencialidad = quién *ve* 
> **I**ntegridad = que no se *altere*
>  **D**isponibilidad = que esté *cuando se necesita*.

---

## 4. Consigna 1 — Marco normativo

> [!note] La diferencia, de memoria
> **La ley obliga, el estándar orienta, la política interna aplica.**
> - **Ley** → obliga (la fija el Estado; se incumple → sanción).
> - **Estándar** → orienta (voluntario; certificable si tiene requisitos + controles + registros).
> - **Política interna** → aplica (la clínica baja a tierra ley + estándar en su operación).

**Las tres referencias:**

- **Ley 25.326** (Protección de Datos Personales) — *obligación legal*. Clasifica la **salud como dato sensible** → protección reforzada y medidas de seguridad exigibles.
- **Ley 26.529** (Derechos del Paciente) — *obligación legal*. **Confidencialidad** de la documentación clínica, historia clínica informatizada y asientos obligatorios.
- **ISO/IEC 27001** — *estándar técnico*. Controles de **gestión de accesos** (altas, perfiles por función, bajas) y de **respaldo/recuperación**.

> [!quote] Regla interna de permisos
> Todo acceso se otorga por **mínimo privilegio**; se autoriza solo si corresponde a una **tarea documentada** del puesto, y lo aprueba el **responsable del área** junto con **Sistemas**.

---

## 5. Consignas 3, 4 y 5 — en una línea cada una

- **Baja de cuentas (C3):** RR.HH. avisa → Sistemas deshabilita en **24 h** → revisa logs → un **segundo responsable** verifica que no entra → queda registrado.
- **Prueba de restauración (C4):** tomo la última copia válida → restauro en entorno de prueba → comparo con datos esperados → confirmo que el perfil autorizado la abre y el no autorizado no.
	- **Éxito** = restaura sin errores + completa + accesos correctos + evidencia guardada.
- **Mensaje a Dirección (C5):** prioricé la **cuenta habilitada** por ser el **mayor riesgo inmediato a la privacidad** (acceso posible en curso sobre datos sensibles). Los otros dos importan, pero uno se acota por configuración y el otro no implica acceso indebido *ahora*.

---

## 6. Preguntas de defensa (y respuesta corta)

> [!question] ¿Por qué priorizaste la cuenta y no los permisos de Admisión?
> Porque la cuenta activa es un acceso *posible en curso* de alguien externo; los permisos de Admisión son un riesgo interno y acotable por configuración.

> [!question] ¿Por qué deshabilitar y no borrar la cuenta?
> Para no perder trazabilidad: si borro, pierdo los registros de qué hizo esa cuenta. Deshabilitar corta el acceso y conserva la evidencia.

> [!question] ¿La salud es dato sensible por qué?
> La Ley 25.326 la define como dato sensible y regula su tratamiento especial.

> [!question] ¿Por qué una prueba de restauración si ya hay backups?
> Un backup que no se probó no garantiza nada: recién sabés que podés recuperar cuando restauraste y verificaste. Disponibilidad = poder recuperar, no solo copiar.

> [!question] ¿Qué norma es certificable?
> ISO 27001, porque tiene requisitos, controles y registros. Las leyes obligan pero no se "certifican".

---

## 7. Para no quedar desprevenido

- [ ] Confirmar que la carátula diga la **facultad correcta** (el template traía "Facultad de Ingeniería").
- [ ] Si preguntan por controles ISO puntuales → nombrar los de **accesos** y **respaldo** del Anexo A (ISO 27001:2022: A.5.18 accesos, A.8.13 respaldo).
- [ ] Recordar: todos los datos de ejemplos, pruebas y registro son **ficticios**.

---

## 8. Guion de arranque (primeros 30 segundos)

> "El trabajo analiza la protección de la historia clínica digital en la Clínica del Parque. Una revisión interna detectó tres hechos; para cada uno distinguí el hecho observado de la consecuencia posible, y propuse un control, un responsable y una evidencia. El criterio que atraviesa todo el trabajo es que un hecho no es una consecuencia: que una cuenta esté habilitada es una posibilidad de acceso, no una prueba de que se usó."