# 🧩 Pokémon REST Client – PHP Web Application

Aplicación web desarrollada en PHP que consume un servicio web REST público para obtener información de Pokémon y mostrarla en una interfaz web sencilla y funcional.

El proyecto demuestra el consumo de APIs externas, procesamiento de datos en formato JSON y presentación dinámica en una página web.

---

## 🌐 API Utilizada

Se utiliza la API pública:

https://pokeapi.co/

Ejemplo de endpoint consumido:

https://pokeapi.co/api/v2/pokemon/pikachu

La API devuelve información en formato JSON.

---

## 🚀 Características

- Consumo de servicio web REST público.
- Peticiones HTTP mediante `file_get_contents()`.
- Procesamiento de respuesta JSON con `json_decode()`.
- Interfaz web desarrollada con HTML y CSS.
- Control básico de errores.
- Documentación automática con PHPDoc.
- Pruebas de carga incluidas.

---

## 🛠 Tecnologías utilizadas

- PHP
- HTML5
- CSS3
- Apache (XAMPP)
- Apache JMeter
- phpDocumentor
- Git

---

## 📂 Estructura del proyecto

```plaintext

tarea09/
│
├── index.php
├── menu.php
├── style.css
├── .gitignore
├── README.md
├── bzm - Concurrency Thread Group - Tarea 9.jmx
│
└── doc/

```

---

## ⚙️ Funcionamiento

1. El usuario introduce el nombre de un Pokémon.
2. Se realiza una petición HTTP al servicio REST.
3. Se recibe una respuesta en formato JSON.
4. Se decodifica el JSON a un array PHP.
5. Se muestran los datos en una tarjeta visual.

---

## ▶ Ejecución local

1. Clonar el repositorio:
```bash
git clone https://github.com/martinapm/DWES-T09.git
```

2. Copiar la carpeta dentro de `htdocs` (XAMPP).

3. Iniciar Apache.

4. Acceder desde el navegador:

```bash
http://localhost/tarea09/menu.php
```

---

## 🧪 Pruebas de carga

Se incluye un archivo de prueba para Apache JMeter:
```bash
bzm - Concurrency Thread Group - Tarea 9.jmx
```
Configuración utilizada:

- 200 usuarios concurrentes
- Incremento progresivo durante 10 minutos
- 5 minutos de carga sostenida

---

## 📚 Documentación

El código está documentado utilizando sintaxis PHPDoc.

La documentación HTML generada automáticamente se encuentra en:
```bash
/doc
```

Puede generarse mediante:
```bash
php phpDocumentor.phar -d tarea09 -t doc
```
---

## 📌 Objetivo del proyecto

Demostrar la integración de un servicio web REST externo en una aplicación PHP, procesando datos JSON y presentándolos en una interfaz web funcional.

---

## 👩‍💻 Autora

**Martina Pérez**
<br>Documentalista y Desarrolladora Web<br>

---

<p align="center">
  ✨<i>“MPM”</i>✨
</p>
