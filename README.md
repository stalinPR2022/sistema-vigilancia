# Sistema de vigilancia con análisis de eventos

Prototipo web que simula la apertura de una puerta, evalúa si ocurre dentro del horario permitido y, cuando detecta una apertura fuera de horario, genera una alerta, activa una alarma simulada y notifica el incidente por **correo electrónico (SMTP)** y **Telegram**.

> Proyecto académico, Ingeniería de Software (IGF115), Ciclo II-2026, Universidad de El Salvador.
> Desarrollado con el Proceso Unificado (PU).

---

## Funcionalidades

- Configuración de los días y horas en que se permite abrir la puerta.
- Simulación de aperturas sin sensores físicos.
- Registro de cada apertura con fecha y hora.
- Clasificación automática de cada apertura como **AUTORIZADO** o **ANOMALO**.
- Generación de alertas y activación de una alarma visual simulada ante aperturas anómalas.
- Notificación por dos canales independientes: correo (SMTP) y Telegram Bot API. El fallo de un canal no impide el envío por el otro.
- Historial de eventos, alertas y resultados de cada notificación.

## Tecnologías

| Tecnología | Versión | Uso |
|---|---|---|
| PHP | 8.5 | Lenguaje del servidor |
| Laravel | 13 | Framework principal |
| PostgreSQL | 17 | Base de datos |
| Blade + Bootstrap 5 | — | Interfaz de usuario (Bootstrap mediante CDN) |
| Laravel Herd | 2.2 | Entorno de ejecución local (opcional) |
| Composer | 2.x | Dependencias de PHP |
| Mailtrap Email Sandbox | — | Servicio SMTP de pruebas |
| Telegram Bot API | — | Segundo canal de notificación |

---

## Requisitos previos

- PHP 8.5 o superior, con las extensiones `pdo_pgsql` y `pgsql` habilitadas.
- Composer 2.x.
- PostgreSQL 17.
- Git.
- [Laravel Herd](https://herd.laravel.com/) (recomendado en Windows) o, en su defecto, el servidor integrado de Laravel (`php artisan serve`).
- Una cuenta en [Mailtrap](https://mailtrap.io/) (gratuita).
- Una cuenta de Telegram.

---

## Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/stalinPR2022/sistema-vigilancia.git
cd sistema-vigilancia
```

Si usa Laravel Herd, clone el proyecto dentro de la carpeta que Herd supervisa (por defecto `%USERPROFILE%\Herd`). Así quedará disponible automáticamente en `http://sistema-vigilancia.test`.

### 2. Instalar las dependencias

```bash
composer install
```

### 3. Crear el archivo de configuración

```bash
cp .env.example .env
php artisan key:generate
```

En Windows (PowerShell), use `copy .env.example .env` en lugar de `cp`.

El archivo `.env.example` ya incluye todas las variables que utiliza el prototipo, con valores de ejemplo y sin credenciales reales. En los pasos siguientes solo se reemplazan esos valores por los propios:

| Variable | Descripción | Se configura en |
|---|---|---|
| `DB_*` | Conexión a PostgreSQL | Paso 4 |
| `MAIL_*` | Conexión al servidor SMTP (Mailtrap) | Paso 6 |
| `MAIL_TIMEOUT` | Tiempo máximo de espera del envío por SMTP, en segundos | Paso 6 |
| `NOTIFICACION_SMTP_DESTINATARIO` | Correo que recibe las alertas | Paso 6 |
| `TELEGRAM_BOT_TOKEN` | Token del bot de Telegram | Paso 7 |
| `TELEGRAM_CHAT_ID` | Chat que recibe las alertas | Paso 7 |
| `TELEGRAM_TIMEOUT` | Tiempo máximo de espera del envío por Telegram, en segundos | Paso 7 |

### 4. Crear la base de datos

En PostgreSQL, cree una base de datos vacía:

```sql
CREATE DATABASE sistema_vigilancia;
```

Luego configure la conexión en el archivo `.env`:

```env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=sistema_vigilancia
DB_USERNAME=postgres
DB_PASSWORD=su_contraseña
```

### 5. Crear las tablas y registrar la puerta principal

```bash
php artisan migrate
```

El sistema necesita que exista la **Puerta principal** activa en la tabla `puertas`. Regístrela con Tinker:

```bash
php artisan tinker
```

```php
\App\Models\Puerta::create([
    'nombre' => 'Puerta principal',
    'descripcion' => 'Acceso principal de la instalación',
    'activa' => true
]);
exit
```

### 6. Configurar el canal de correo (Mailtrap)

1. Inicie sesión en Mailtrap y abra **Email Testing → Inboxes**.
2. Seleccione (o cree) una bandeja y abra la pestaña **SMTP Settings**.
3. Copie el usuario y la contraseña en el archivo `.env`:

```env
MAIL_MAILER=smtp
MAIL_HOST=sandbox.smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=usuario_de_mailtrap
MAIL_PASSWORD=contraseña_de_mailtrap
MAIL_TIMEOUT=5
MAIL_FROM_ADDRESS=vigilancia@ejemplo.com
MAIL_FROM_NAME="Sistema de Vigilancia"

NOTIFICACION_SMTP_DESTINATARIO=operador@ejemplo.com
```

Mailtrap Sandbox no entrega los mensajes a destinatarios reales: todos los correos quedan en la bandeja de pruebas, donde pueden revisarse.

### 7. Configurar el canal de Telegram

**a) Crear el bot y registrar el token**

1. En Telegram, abra una conversación con **@BotFather** y envíe `/newbot`.
2. Asigne un nombre y un usuario al bot. BotFather devolverá el **token** del bot.
3. Registre el token en el archivo `.env` y limpie la configuración en caché:

```env
TELEGRAM_BOT_TOKEN=token_del_bot
TELEGRAM_TIMEOUT=5
```

```bash
php artisan config:clear
```

**b) Obtener el Chat ID**

1. Abra una conversación con su nuevo bot en Telegram y envíele cualquier mensaje (por ejemplo, `Hola`). Sin este paso, Telegram no devuelve ningún chat.
2. Abra Tinker:

```bash
php artisan tinker
```

3. Ejecute las siguientes instrucciones, una línea a la vez. El token se lee desde la configuración de la aplicación, por lo que no se escribe en la consola ni queda en el historial del navegador:

```php
$token = config('vigilancia.telegram_token');

$respuesta = \Illuminate\Support\Facades\Http::timeout(5)->get("https://api.telegram.org/bot{$token}/getUpdates");

collect($respuesta->json('result', []))->pluck('message.chat.id')->filter()->unique()->values();

exit
```

4. El resultado muestra el o los Chat ID que han escrito al bot, por ejemplo `[123456789]`. Si el resultado está vacío (`[]`), envíe otro mensaje al bot y repita la consulta.

**c) Registrar el Chat ID**

Copie el número obtenido en el archivo `.env`:

```env
TELEGRAM_CHAT_ID=id_del_chat
```

> **Nota de seguridad:** evite consultar `https://api.telegram.org/bot<TOKEN>/...` directamente desde el navegador, porque el token quedaría guardado en el historial.

### 8. Aplicar la configuración

Cada vez que modifique el archivo `.env`, limpie la configuración en caché:

```bash
php artisan config:clear
```

---

## Ejecución

**Con Laravel Herd:** abra `http://sistema-vigilancia.test` en el navegador.

**Sin Laravel Herd:**

```bash
php artisan serve
```

Luego abra `http://127.0.0.1:8000`.

| Ruta | Pantalla |
|---|---|
| `/horarios` | Configuración de horarios permitidos |
| `/simulacion` | Simulación de aperturas |
| `/historial` | Historial de eventos |
| `/historial/{id}` | Detalle de un evento, su alerta y sus notificaciones |

---

## Verificación de la instalación

```bash
php artisan --version      # Debe mostrar Laravel Framework 13.x
php artisan db:show        # Debe mostrar la conexión a sistema_vigilancia
php artisan migrate:status # Todas las migraciones deben estar en estado "Ran"
php artisan route:list     # Deben aparecer las rutas de horarios, simulación e historial
```

Prueba rápida de funcionamiento:

1. En `/horarios`, configure un horario que **no** incluya la hora actual.
2. En `/simulacion`, presione **Simular apertura**.
3. El resultado debe mostrar la clasificación **ANOMALO**, la alarma **ACTIVADA** y ambos canales con estado **ENVIADO**.
4. Compruebe que el correo aparece en la bandeja de Mailtrap y el mensaje en Telegram.

---

## Estructura principal del proyecto

```
app/
├── Http/Controllers/
│   ├── HorarioController.php          # Configuración de horarios
│   ├── SimulacionController.php       # Coordinación de la simulación
│   └── HistorialController.php        # Consulta del historial
├── Models/
│   ├── Puerta.php
│   ├── HorarioPermitido.php
│   ├── Evento.php
│   ├── Alerta.php
│   └── Notificacion.php
└── Services/
    ├── SensorPuertaSimulado.php       # C-11 Simulador de sensor
    ├── GestorEventos.php              # C-07 Gestor de eventos
    ├── EvaluadorHorarios.php          # C-08 Evaluador de horarios
    ├── GeneradorAlertas.php           # C-09 Generador de alertas
    ├── ControladorActuadorSimulado.php# C-12 Controlador de actuador
    ├── GestorNotificaciones.php       # C-10 Gestor de notificaciones
    ├── NotificadorSMTP.php            # C-15 Notificador A
    └── NotificadorTelegram.php        # C-16 Notificador B
```

---

## Solución de problemas

| Problema | Causa probable | Solución |
|---|---|---|
| `could not find driver` al migrar | Extensión de PostgreSQL deshabilitada | Habilite `pdo_pgsql` y `pgsql` en `php.ini` (en Herd, desde la configuración de PHP). |
| `SQLSTATE[08006] Connection refused` | PostgreSQL no está en ejecución o los datos del `.env` son incorrectos | Inicie el servicio de PostgreSQL y revise `DB_HOST`, `DB_PORT`, `DB_USERNAME` y `DB_PASSWORD`. |
| Error 404 al simular una apertura | No existe la Puerta principal activa | Registre la puerta (paso 5). |
| La notificación SMTP aparece como FALLIDO | Credenciales o puerto de Mailtrap incorrectos | Revise los datos de `MAIL_*` y ejecute `php artisan config:clear`. |
| La notificación de Telegram aparece como FALLIDO | Token o Chat ID incorrectos, o no se ha escrito al bot | Revise `TELEGRAM_*`, envíe un mensaje al bot y ejecute `php artisan config:clear`. |
| Los cambios del `.env` no se aplican | Configuración en caché | Ejecute `php artisan config:clear`. |

---

## Seguridad

- El archivo `.env` contiene credenciales y **no debe subirse al repositorio**. Ya está incluido en `.gitignore`.
- No comparta el token del bot de Telegram. Si se expone, revóquelo desde @BotFather con `/revoke` y genere uno nuevo.

## Alcance y limitaciones

- Se supervisa una sola puerta y un solo tipo de evento (apertura).
- Los sensores y el actuador son simulados por software.
- Cada día admite un único intervalo permitido, y los horarios no pueden cruzar la medianoche.
- Las notificaciones se envían de forma secuencial y sin reintentos automáticos.
- El estado ENVIADO indica que el servicio externo aceptó el mensaje, no que el destinatario lo haya leído.

## Documentación

- [Manual de usuario](docs/MANUAL_USUARIO.md)

## Autor

**Braian Stalin Pineda Reyes** (PR17013)
Docente: Ing. Rudy Wilfredo Chicas Villegas
