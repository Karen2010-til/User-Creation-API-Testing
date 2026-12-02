# User Creation – API Testing Automation

## 🇪🇸 Español

### Descripción del proyecto
Proyecto de automatización de pruebas de API para validar la funcionalidad de creación de usuarios. Se utilizan solicitudes HTTP para comprobar el comportamiento del servicio y validar las respuestas de la API.

### Tecnologías y herramientas
- Python
- Requests
- Pytest
- API Testing

### Estructura del proyecto
- `configuration.py`: configuración de la URL del servidor y los endpoints.
- `data.py`: datos utilizados para las pruebas.
- `sender_stand_request.py`: funciones para enviar solicitudes HTTP.
- `create_user_test.py`: pruebas automatizadas para la creación de usuarios.
- `resources/`: carpeta de recursos del proyecto.
- `README.md`: documentación del proyecto.
- `.gitignore`: archivos y directorios excluidos del control de versiones.

### Ejecución de las pruebas

1. Instalar las dependencias:

   ```bash
   pip install requests pytest
   ```

2. Ejecutar las pruebas:

   ```bash
   pytest
   ```

---

## 🇬🇧 English

### Project Description
API testing automation project focused on validating the user creation functionality. HTTP requests are used to verify the service behavior and validate API responses.

### Technologies and Tools
- Python
- Requests
- Pytest
- API Testing

### Project Structure
- `configuration.py`: server URL and endpoint configuration.
- `data.py`: test data.
- `sender_stand_request.py`: functions for sending HTTP requests.
- `create_user_test.py`: automated tests for user creation.
- `resources/`: project resources folder.
- `README.md`: project documentation.
- `.gitignore`: files and directories excluded from version control.

### Running the Tests

1. Install the dependencies:

   ```bash
   pip install requests pytest
   ```

2. Run the tests:

   ```bash
   pytest
   ```
