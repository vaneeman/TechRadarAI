# 🛰️ TechRadar AI

> Plataforma de inteligencia tecnológica en tiempo real desarrollada con **Flask**, **NewsAPI** y **Spotify API**.

---

## Descripción

**TechRadar AI** es una aplicación web que permite analizar tendencias tecnológicas en tiempo real. El usuario ingresa una palabra clave (ej: *Artificial Intelligence*, *Python*, *Blockchain*) y la aplicación consulta dos APIs externas para mostrar un dashboard completo con noticias recientes y podcasts relacionados, además de un indicador de tendencia.

---

##  Funcionalidades

-  Búsqueda por palabra clave tecnológica
-  Noticias recientes con fuente, fecha y enlace (NewsAPI)
-  Podcasts y episodios relacionados con enlace directo a Spotify
-  Indicador de tendencia: Alta actividad 🔥 / Actividad media ⚡ / Baja actividad 📉
-  Dashboard visual estilo cyberpunk con diseño responsive

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| Python 3 | Lenguaje principal |
| Flask | Framework web |
| Requests | Peticiones HTTP a APIs externas |
| NewsAPI | API de noticias tecnológicas |
| Spotify Web API | API de podcasts y episodios |
| Jinja2 | Motor de plantillas HTML |
| HTML / CSS | Interfaz de usuario (tema cyberpunk) |

---

## Estructura del proyecto

```
TechRadarAI/
│
├── app.py                  # Lógica principal de la aplicación
├── templates/
│   └── index.html          # Dashboard principal (Jinja2)
├── static/
│   └── style.css           # Estilos cyberpunk
└── venv/                   # Entorno virtual (no se sube al repo)
```

> <img width="347" height="244" alt="image" src="https://github.com/user-attachments/assets/36216aa0-a723-42bd-9465-f5d27e6e3557" />


---

## APIs utilizadas

### API 1 — NewsAPI
| Campo | Detalle |
|---|---|
| Tipo | REST API |
| Método | GET |
| Endpoint | `https://newsapi.org/v2/everything` |
| Autenticación | API Key |
| Formato | JSON |

**Parámetros utilizados:**
| Parámetro | Descripción |
|---|---|
| `q` | Palabra clave a buscar |
| `language` | Idioma de las noticias (`en`) |
| `sortBy` | Ordenar por fecha de publicación |
| `pageSize` | Número de resultados (6) |
| `apiKey` | Clave de autenticación |

---

### API 2 — Spotify Web API
| Campo | Detalle |
|---|---|
| Tipo | REST API |
| Método | GET |
| Endpoint | `https://api.spotify.com/v1/search` |
| Autenticación | OAuth 2.0 (Client Credentials) |
| Formato | JSON |

**Parámetros utilizados:**
| Parámetro | Descripción |
|---|---|
| `q` | Palabra clave a buscar |
| `type` | Tipo de contenido (`episode`) |
| `market` | Mercado (`US`) |
| `limit` | Número de resultados (6) |

>  Spotify usa **Client ID + Client Secret** para generar un token de acceso temporal mediante el flujo *Client Credentials*.

---

---

##  Cómo ejecutar

```bash
python app.py
```

Abre tu navegador en: **http://127.0.0.1:5000**

---

##  Explicación del código principal

> <img width="1009" height="646" alt="image" src="https://github.com/user-attachments/assets/a5f02e4b-ea93-4d0a-b6c5-dc124cff0fed" />


### Obtener token de Spotify
```python
def get_spotify_token():
    credentials = f"{SPOTIFY_CLIENT_ID}:{SPOTIFY_CLIENT_SECRET}"
    encoded = base64.b64encode(credentials.encode()).decode()
    headers = {"Authorization": f"Basic {encoded}"}
    data = {"grant_type": "client_credentials"}
    response = requests.post("https://accounts.spotify.com/api/token", headers=headers, data=data)
    return response.json().get("access_token")
```
Genera un token temporal usando las credenciales de Spotify con el flujo **Client Credentials**. No requiere que el usuario inicie sesión.

### Calcular indicador de tendencia
```python
def calculate_trend(articles):
    if len(articles) >= 5:
        return {"label": "Alta actividad 🔥", "level": "high"}
    elif len(articles) >= 3:
        return {"label": "Actividad media ⚡", "level": "medium"}
    else:
        return {"label": "Baja actividad 📉", "level": "low"}
```
Determina el nivel de tendencia basándose en el número de noticias encontradas para la palabra clave.

---

##  Capturas de pantalla y Evidencia de Funcionamiento

### Página de inicio
> <img width="1365" height="671" alt="image" src="https://github.com/user-attachments/assets/490d9c9c-083f-4775-8f92-79acf773e8db" />


---

### Búsqueda en acción
> <img width="1365" height="638" alt="image" src="https://github.com/user-attachments/assets/d2e9001a-1132-4966-900e-1387f3634a07" />


---

### Dashboard con resultados
> <img width="1362" height="673" alt="image" src="https://github.com/user-attachments/assets/e6e0b49c-d9ec-4a3c-959f-235d736ce760" />


---

### Indicador de tendencia
> <img width="1365" height="450" alt="image" src="https://github.com/user-attachments/assets/ab660a45-bb90-4142-b8b9-e505ccd092ca" />



##  Autor

**Vanesa Monserrat Medrano Hernández**  
Materia: Desarrollo Web Profesional  
