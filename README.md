# Simulador Discovery GE - Angiografo

## Despliegue en Netlify

### Opción 1: Drag & Drop (Más fácil)
1. Comprime esta carpeta en un archivo ZIP
2. Ve a https://app.netlify.com/drop
3. Arrastra el ZIP allí
4. ¡Listo! Tu simulador estará online en segundos

### Opción 2: GitHub + Netlify
1. Sube esta carpeta a un repositorio de GitHub
2. Conecta el repo en Netlify
3. Configura:
   - Build command: (dejar vacío)
   - Publish directory: /
4. Deploy automático

### Opción 3: Netlify CLI
```bash
npm install -g netlify-cli
netlify login
netlify deploy --prod --dir=.
```

## Características
- Sala de Comando completa (monitor principal)
- Sala de Procedimientos (panel táctil)
- Login de usuario
- Registro de pacientes
- Configuración de adquisición (Dynamic, DSA, Chase, Bolus, 3D, 3D TC)
- Simulación de fluoroscopía
- Control de dosis en tiempo real
- Lista de trabajo de pacientes

## Acceso
Usuario por defecto: Tecnologo
Contraseña: 1234
