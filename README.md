# Everlink 🎧

**Conectando fans**

Everlink es una aplicación web inspirada en los fandoms musicales y la creatividad de los friendship bracelets (pulseras de la amistad). Combina el descubrimiento musical con la creatividad de los fans, ofreciendo inspiración para crear freebies personalizados y diseños de pulseras para conciertos.

Inspirado originalmente en la cultura de los fandoms de K-pop, el proyecto explora cómo la música puede conectar a las personas a través de pequeñas experiencias creativas.

## ✨ Funcionalidades

- **Descubrimiento musical:** Explorar canciones y contenido relacionado con la música.
- **Inspiración para pulseras:** Generar ideas para crear friendship bracelets inspiradas en canciones.
- **Favoritos:** Guardar ideas interesantes para volver a consultarlas.
- **Experiencia para fans:** Una interfaz visual diseñada alrededor de las comunidades musicales y sus fandoms.

## 🛠️ Tecnologías utilizadas

**Frontend**
- React
- JavaScript
- Styled Components

**Backend**
- Python
- Flask
- REST APIs

**Base de datos**
- SQLite

**Servicios externos**
- MusicBrainz

## 🚀 Demo

[Probar Everlink](https://everlinkproject.netlify.app/)

## 👩‍💻 Desarrollado por

**Belén Ferreira**

[GitHub](https://github.com/ferreirabelen)

## 🚀 Instalación y ejecución local

### 1. Clonar el repositorio

Abrir una terminal y ejecutar:

```bash
git clone https://github.com/ferreirabelen/everlink.git
```
```

### 1. Configurar el frontend

Desde la carpeta raíz del proyecto:

```bash
cd frontend
npm install
npm run dev
```

### 2. Configurar el backend

volver a la carpeta raíz del proyecto e ingresar a `backend`:

```bash
cd everlink/backend
```

Crear un entorno virtual:

```bash
python -m venv venv
```

Activarlo en Windows:

```bash
venv\Scripts\activate
```

En Linux/macOS:

```bash
source venv/bin/activate
```

Instalar las dependencias:

```bash
pip install -r requirements.txt
```

Iniciar el servidor:

```bash
python app.py
```

Una vez iniciados ambos servidores, el frontend y el backend estarán disponibles para trabajar localmente.