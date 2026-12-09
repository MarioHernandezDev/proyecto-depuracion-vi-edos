# calidad_suelo · Guía de desarrollador

Este README lo voy completando según avanzo en la práctica. Los apartados que todavía no están hechos aparecen como "pendiente" y los termino en la parte F.

## Qué problema resuelve

Una cooperativa vitivinícola tiene sensores en el suelo de sus parcelas (humedad, pH, temperatura, conductividad, materia orgánica, nitrógeno y radiación) y toma una foto de cada muestra. Este componente calcula un índice de calidad del suelo entre 0 y 100 a partir de esas lecturas, para decidir dónde regar o fertilizar. Lo he convertido de un prototipo en un cuaderno a un paquete de Python con su entorno, sus pruebas y su documentación, de forma que cualquier compañero pueda instalarlo y mantenerlo.

Versión actual: **0.1.0** · Python 3.10 o superior

## Uso de herramientas de IA

Para hacer esta práctica utilizo Claude Code, un asistente de inteligencia artificial, para resolver dudas y ayudarme a generar contenido. El trabajo lo reviso y lo entrego yo.

## 1. Entorno y dependencias

Todos los comandos se ejecutan desde la raíz del repositorio (donde está `pyproject.toml`).

### Con venv y pip

```bash
python -m venv venv
source venv/bin/activate          # Windows (cmd): venv\Scripts\activate
python -m pip install -r requirements.txt
python -m pip install -e .        # instala el propio paquete en modo editable
python scripts/verificar_entorno.py
```

Si todo va bien, el último comando termina con `Entorno correcto.`. Para reproducir exactamente las versiones que uso yo, existe `requirements.lock.txt`.

### Con uv

```bash
uv sync                                          # crea .venv e instala las dependencias y el grupo dev
uv run python scripts/verificar_entorno.py
```

Para añadir una librería nueva uso `uv add <librería>`, que actualiza `pyproject.toml` y `uv.lock` por mí.

### Dependencias opcionales

Solo hacen falta en partes concretas:

| Para qué | Con pip | Con uv |
|---|---|---|
| Pruebas E2E (Playwright) | `python -m pip install pytest-playwright` y luego `python -m playwright install chromium` | `uv sync --group e2e` |
| Pruebas con base de datos real (Testcontainers, necesita Docker) | `python -m pip install testcontainers psycopg2-binary` | `uv sync --group contenedores` |
| Construir y publicar el paquete | `python -m pip install build twine` | `uv sync --group publicacion` |
| Generar el PDF del informe | `python -m pip install markdown xhtml2pdf` | |

## 2. Arquitectura

Pendiente: diagrama de clases en Mermaid y tabla con la responsabilidad de cada módulo.

## 3. API pública

Pendiente: tabla con las funciones y clases públicas.

## 4. Ejemplos de uso

Pendiente: tres ejemplos que comprobaré ejecutándolos antes de escribirlos.

## 5. Pruebas

Pendiente: un comando por tipo de prueba y el resultado de la última ejecución.

## 6. Instalación y distribución

Pendiente: instalación desde el wheel, desde una etiqueta de Git y cómo se numeran las versiones.

## 7. Historial de cambios

Se mantiene en [`CHANGELOG.md`](CHANGELOG.md).
