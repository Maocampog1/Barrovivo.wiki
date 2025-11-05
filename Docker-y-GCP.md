<html>
<body>

<blockquote>
<p><strong>GitHub → GitHub Actions (Workflow) → Docker Hub → GCP VM con Docker</strong></p>
</blockquote>
<hr>
<h1> Documentación de Despliegue — Proyecto BarroVivo</h1>
<h2>Flujo de despliegue automatizado</h2>
<pre><code>Desarrollo local → Push a GitHub → Build &amp; Push Automático a Docker Hub → Pull en GCP → Deploy con Docker Compose
</code></pre>
<hr>
<h2> Repositorio y CI/CD</h2>
<p>El proyecto está alojado en GitHub y configurado con un <strong>Workflow de GitHub Actions</strong>, responsable de:</p>
<p> Construir la imagen Docker del proyecto<br>
 Etiquetarla como <code inline="">latest</code><br>
 Subirla automáticamente a Docker Hub</p>
<p>Esto ocurre <strong>cada vez que se hace push a la rama main</strong> </p>
<p>Ejemplo de archivo del workflow (<code inline="">.github/workflows/docker.yml</code>):</p>
<pre><code class="language-yaml">name: Build and Push to Docker Hub

on:
  push:
    branches: ["main"]

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to DockerHub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USER }}
          password: ${{ secrets.DOCKERHUB_PASS }}

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: luisnp10/barrovivo:latest
</code></pre>
<hr>
<img width="1919" height="819" alt="image" src="https://github.com/user-attachments/assets/bcca142d-5a72-4d22-b08a-496af0d2317e" />

<h2> Docker y GCP</h2>
<p>Se utiliza una VM de Google Cloud con Docker instalado como servidor de producción.</p>
<p>Cada despliegue requiere:</p>
<p> Ingresar a la VM vía SSH<br>
 Descargar la última imagen desde Docker Hub<br>
 Reconstruir los contenedores</p>
<h3> Comandos de despliegue</h3>
<pre><code class="language-bash">cd ~/barrovivo_project
docker pull luisnp10/barrovivo:latest
docker run -d --restart=always -p 80:8080 --name barrovivo_app luisnp10/barrovivo:latest
</code></pre>
<hr>
<img width="1915" height="863" alt="image" src="https://github.com/user-attachments/assets/da6c3dea-704c-4f81-8fdd-145de02ef842" />

<h2> Sistema de Contenedores</h2>
<p>El despliegue está compuesto por <strong>dos contenedores</strong>:</p>

Contenedor | Función | Puerto
-- | -- | --
barrovivo_app | Django + Gunicorn | 8080 interno



<p> Se usa Nginx para servir <strong>staticfiles</strong> correctamente</p>
<p> Se usa Google Cloud Storage para <strong>MEDIA</strong> (imágenes de productos)</p>
<hr>
<h2> Configuración multimedia — Google Cloud Storage</h2>
<p>Los archivos multimedia están almacenados en un bucket:</p>
<p> Permisos públicos solo de lectura<br>
 Acceso mediante Service Account + JSON key<br>
 Django usa <code inline="">django-storages</code></p>
<p>Ejemplo de configuración en <code inline="">settings.py</code>:</p>
<pre><code class="language-python">DEFAULT_FILE_STORAGE = "storages.backends.gcloud.GoogleCloudStorage"
GS_BUCKET_NAME = "barrovivo-media"
MEDIA_URL = f"https://storage.googleapis.com/{GS_BUCKET_NAME}/"
</code></pre>
<p>Y se monta la clave dentro del contenedor:</p>
<pre><code class="language-yaml">environment:
  - GOOGLE_APPLICATION_CREDENTIALS=/app/gcp-storage.json

volumes:
  - ./gcp-storage.json:/app/gcp-storage.json
</code></pre>
<hr>
<img width="1919" height="861" alt="image" src="https://github.com/user-attachments/assets/77544e27-c682-4fe3-aa29-dcda1ca17e61" />

<h2> Archivo .env en Producción</h2>
<p>El archivo <code inline="">.env</code> contiene claves privadas y <strong>NO se sube a GitHub</strong> <br>
Se copia manualmente al contenedor:</p>
<pre><code class="language-bash">docker cp .env barrovivo_app:/app/.env
docker restart barrovivo_app
</code></pre>
<hr>
<h2> Mantenimiento del Servidor</h2>
<p>Cada tanto, liberar espacio en la VM:</p>
<pre><code class="language-bash">docker system prune -a -f --volumes
</code></pre>
<p>Y verificar estado:</p>
<pre><code class="language-bash">docker ps -a
df -h
</code></pre>
<hr>
<h2> Verificación del despliegue</h2>
<p>En el navegador:</p>
<pre><code>http://&lt;IP-Pública-de-GCP&gt; 
</code></pre>
<p> Imágenes cargan desde bucket GCP<br>
 Static sirve con Nginx<br>
 Backend activo<br>
 Django con Gunicorn en producción</p>
<hr>
<h2>Arquitectura Final</h2>
<pre><code>Usuario → Internet → Nginx (VM) → Gunicorn + Django (contenedor)
                                     ↓
                                 Cloud Storage
</code></pre>
<hr>
<h3> Resultado</h3>
<p>Despliegue <strong>automatizado, seguro, escalable y sin downtime</strong> </p>
<hr>

</body>
</html>