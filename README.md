# 📚 Programadores Por La Paz - Semana 12

## 🎯 Reto Final: Petición en 3 Clics

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![PDF](https://img.shields.io/badge/PDF-FF0000?style=for-the-badge&logo=adobe&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## 📖 Objetivo

Integrar todos los componentes trabajados durante el curso en una solución sencilla llamada **"Petición en 3 Clics"**, permitiendo que una comunidad pueda registrar apoyos a una causa y generar un documento formal.

---

## 📁 Estructura del Proyecto

```
semana12/
├── 📄 preguntas-semana12.txt           # Respuestas de selección múltiple
├── 🔄 flujo-sistema.txt                # Flujo del sistema en pasos
├── 📊 modelo-datos.txt                 # Modelo de datos con Causa y Apoyo
├── ⚡ automatizacion.txt                # Automatización con n8n/Telegram
└── 📄 reflexion-semana12.txt           # Reflexión final del curso
```

---

## ✅ Contenido

### 📝 Preguntas de Selección Múltiple

| Pregunta | Tema | Respuesta |
|----------|------|-----------|
| 1 | ¿Qué representa Petición en 3 Clics? | Herramienta para registrar apoyos y generar petición formal |
| 2 | Propósito del PDF automático | Convertir información en documento formal para compartir |
| 3 | ¿Por qué minimizar datos personales? | Para evitar almacenar información innecesaria o sensible |
| 4 | Función de n8n/Telegram | Enviar notificaciones automáticas ante eventos del sistema |

### 🔄 Flujo del Sistema

```
1. Ciudadano crea una causa
   ↓
2. Causa queda registrada en la base de datos
   ↓
3. Otros ciudadanos apoyan la causa
   ↓
4. Sistema cuenta los apoyos
   ↓
5. Sistema genera documento PDF con la petición
```

### 📊 Modelo de Datos

**Entidad: Causa** — id, titulo, descripcion, fecha
**Entidad: Apoyo** — id, causa_id, nombre, fecha

### ⚡ Automatización

- Evento: nueva causa registrada
- Mensaje: "Nueva causa creada en la plataforma"
- Restricción: no enviar cédulas, teléfonos, direcciones

### 🤔 Reflexión

> *"La tecnología tiene sentido cuando está al servicio de la comunidad y genera herramientas que fortalecen la participación ciudadana."*

---

## 🛠️ Herramientas Utilizadas

- **Node.js + Express** - Backend del sistema
- **SQLite** - Base de datos
- **n8n / Telegram** - Automatización
- **PDFKit** - Generación de documentos

---

## 👨‍💻 Autor

**Devin Polanco Romero**

Programa: *Programadores Por La Paz*

Universidad de Cartagena

---

## 📅 Fecha de Entrega

Semana 12 - Julio 2026

---

## 📚 Referencias

- [Node.js Documentation](https://nodejs.org/en/docs/)
- [Express Documentation](https://expressjs.com/)
- [n8n Documentation](https://docs.n8n.io/)
