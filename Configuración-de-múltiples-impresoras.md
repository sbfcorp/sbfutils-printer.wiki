# Configuración de múltiples impresoras

**Documentación técnica · Servicio de impresión**

| | |
|---|---|
| **Stack** | XAMPP · Apache 2.4.58 · PHP 8.2.12 · Win64 |
| **Modelo** | un puerto = una impresora = una carpeta |
| **Puerto 80** | se mantiene como predeterminado |

---

## Arquitectura

| Impresora | Puerto | Carpeta |
|---|---|---|
| Predeterminada | 80 | `sbfutils-printer` |
| Nueva empresa | 5580 | `sbfutils-printer-nueva-empresa` |
| siguiente | 5581 | `sbfutils-printer-<nombre>` |

El puerto 80 conserva la carpeta en la URL porque no tiene un *virtual host* propio: sirve directamente desde `htdocs`. Cada puerto nuevo sí lleva un vhost cuyo DocumentRoot **es** la carpeta del proyecto, por lo que el nombre de la carpeta **no** aparece en la URL.

```
localhost/sbfutils-printer?data=...
localhost:5580?data=...
```

---

## Agregar una impresora

Seis pasos, en orden.

### 01 — Copiar la carpeta del proyecto

```
C:\xampp\htdocs\sbfutils-printer-nueva-empresa
```

### 02 — Definir su archivo `.env`

```
PRINTER=\\DESKTOP-XXXXX\<recurso>\printme.txt
MAX_CARACTERS=40
OPEN_CASHBOX=0
```

Las barras invertidas en el `.env` son literales: dos al inicio es lo correcto. Verifique que el archivo se llame `.env` y no `.env.txt` — Windows oculta las extensiones conocidas.

```
dir /a C:\xampp\htdocs\sbfutils-printer-nueva-empresa\.env
```

### 03 — Abrir el puerto

En `C:\xampp\apache\conf\httpd.conf`:

```
Listen 80
Listen 5580
```

En el mismo archivo, confirme que la inclusión de vhosts no esté comentada:

```
Include conf/extra/httpd-vhosts.conf
```

### 04 — Agregar el virtual host

En `C:\xampp\apache\conf\extra\httpd-vhosts.conf`:

```apache
<VirtualHost *:5580>
    DocumentRoot "C:/xampp/htdocs/sbfutils-printer-nueva-empresa"
    <Directory "C:/xampp/htdocs/sbfutils-printer-nueva-empresa">
        AllowOverride All
        Require local
    </Directory>
</VirtualHost>
```

Barras inclinadas en las rutas, incluso en Windows. `Require local` limita el acceso a la misma máquina; use `Require all granted` solo si el navegador que llama al endpoint está en otro equipo.

### 05 — Reiniciar Apache

Detener e iniciar por completo desde el Panel de Control de XAMPP, no una recarga de configuración.

### 06 — Apuntar el origen de la llamada

En Salesforce, la URL lleva solo el puerto, sin segmento de ruta:

```
http://localhost:5580?data=<url-codificada>
```

---

## Cambios necesarios en el código

El `index.php` original falla bajo un vhost. Dos correcciones lo vuelven independiente del puerto.

### Resolver `.env` respecto al script

```php
// INCORRECTO bajo vhost — duplica el nombre de la carpeta
$root = $_SERVER['DOCUMENT_ROOT'];
$envFilePath = "$root/sbfutils-printer-nueva-empresa/.env";
```

```php
// CORRECTO — funciona en cualquier puerto y DocumentRoot
$envFilePath = __DIR__ . '/.env';
```

En el puerto 80, `DOCUMENT_ROOT` es `htdocs` y la línea anterior funcionaba. Bajo un vhost, el DocumentRoot ya es la carpeta del proyecto, así que resuelve a `.../sbfutils-printer-nueva-empresa/sbfutils-printer-nueva-empresa/.env`: no existe, `is_file()` devuelve false, el bucle de `putenv` se omite y `PRINTER` queda vacío.

### Fallar de forma visible si `PRINTER` no está definida

```php
// INCORRECTO — el 2º parámetro es $local_only (bool), no un valor por defecto
$dataPrinter = getenv('PRINTER', 'default value');
```

```php
// CORRECTO
$dataPrinter = getenv('PRINTER') ?: '';
if ($dataPrinter === '') {
    exit("PRINTER sin definir — revise .env en $envFilePath\n");
}
```

`getenv()` devuelve `false` cuando la variable no existe; eso se convierte en cadena vacía y hace que `copy($file, "")` lance `ValueError: Path cannot be empty`.

### Exponer los fallos de copia

```php
if (!copy($file, $dataPrinter)) {
    echo "Copy failed to: $dataPrinter\n";
}
```

---

## Puntos críticos

### Barras invertidas UNC en el código PHP

Si escribe la ruta directamente en lugar de usar el `.env`, `'\\HOST\recurso\archivo.txt'` colapsa a **una sola** barra inicial: Windows lo interpreta como la raíz de la unidad actual y escribe en `C:\HOST\recurso\archivo.txt`. Use `'\\\\HOST\recurso\archivo.txt'` o evítelo con barras inclinadas: `'//HOST/recurso/archivo.txt'`. Preferible usar el `.env`, donde no aplica el escapado.

### Cuenta de servicio de Apache

Arrastrar el archivo manualmente al recurso compartido funciona con su sesión; el servicio de Apache suele correr como `Local System`, que no tiene identidad de red y no alcanza `\\HOST\recurso`. El síntoma es «Acceso denegado» en `copy()`. Se corrige en `services.msc` → Apache → pestaña Iniciar sesión → usuario con acceso al recurso → reiniciar.

### El `.env` es legible desde la web

Está dentro del DocumentRoot, por lo que `http://localhost:5580/.env` lo entrega en texto plano a cualquiera en la red local. Agregue al `.htaccess`:

```apache
<Files ".env">
    Require all denied
</Files>
```

Al recargar la URL debe responder 403. Si sigue entregándolo, `AllowOverride All` no está surtiendo efecto, lo que también implica que sus reglas de reescritura no se están aplicando.

### 404 con el nombre de la carpeta en la URL

Significa que el origen de la llamada está combinando el puerto nuevo con la ruta antigua. Lo correcto es corregir el origen. Como medida temporal, en el `.htaccess`:

```apache
RewriteEngine On
RewriteRule ^sbfutils-printer/?$ index.php [QSA,L]
```

`QSA` conserva `?data=...`. Aun así, una regla que oculta una URL mal escrita en el origen es justo lo que confunde a quien depure esto después.

### Los puertos no entran en conflicto

Cada puerto coincide con su propio vhost de forma independiente. El puerto 80 no se ve afectado por nada de esto.

---

## Verificación

| # | Verificación |
|---|---|
| 01 | `netstat -ano \| findstr :5580` — Apache está escuchando |
| 02 | `http://localhost:5580/.env` — responde 403 (confirma vhost y AllowOverride) |
| 03 | `http://localhost:5580?data=<url-prueba>` — debe mostrar *File downloaded successfully* y una línea `Data:` con contenido |
| 04 | Revisar el recurso compartido en busca de `printme.txt` |
| 05 | Ante cualquier fallo, leer `C:\xampp\apache\logs\error.log` |

> **Nota:** Una línea `Data:` vacía significa que no se encontró el `.env`. Revise de nuevo la corrección con `__DIR__`.

---

*Fin del documento*
