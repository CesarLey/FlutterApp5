# 🚀 Next-Generation UI in Flutter

Una aplicación Flutter que demuestra técnicas avanzadas de UI con shaders de fragmentos, animaciones de partículas y efectos visuales interactivos.

## ✨ Características

- 🎨 **Shaders de Fragmentos**: Efectos visuales distópicos aplicados al título
- 🌟 **Orbe Interactivo**: Orbe central que responde al movimiento del mouse
- ✨ **Sistema de Partículas**: Animaciones de partículas dinámicas en tiempo real
- 🎭 **Iluminación Dinámica**: Sistema de iluminación que cambia según la dificultad
- 🎯 **Animaciones Fluidas**: Transiciones suaves con `flutter_animate`
- 🌐 **Multiplataforma**: Compatible con Windows, Web, macOS, Linux, iOS y Android
- 🎮 **Interfaz Interactiva**: Botones de dificultad y efectos de hover

## 🎥 Demo

La aplicación presenta:
- Título animado con efectos de distorsión
- Tres niveles de dificultad (Casual, Normal, Hardcore)
- Orbe central que cambia de color e intensidad
- Partículas que emergen del orbe con física realista
- Efectos de iluminación en tiempo real

## 🛠️ Tecnologías Utilizadas

- **Flutter 3.9+**
- **Dart 3.0+**
- **Fragment Shaders** (GLSL)
- **Particle Field** para animaciones de partículas
- **Provider** para gestión de estado
- **Flutter Animate** para animaciones
- **CanvasKit** para renderizado web avanzado

## 📦 Dependencias Principales

```yaml
dependencies:
  flutter_animate: ^4.5.2
  particle_field: ^1.0.0
  provider: ^6.1.5
  focusable_control_builder: ^1.1.0
  extra_alignments: ^1.0.0+1
```

## 🚀 Instalación y Ejecución

### Prerrequisitos
- Flutter SDK 3.9 o superior
- Dart 3.0 o superior

### Pasos de instalación

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/TU_USUARIO/flutter-next-gen-ui.git
   cd flutter-next-gen-ui
   ```

2. **Instalar dependencias**
   ```bash
   flutter pub get
   ```

3. **Ejecutar la aplicación**
   
   **En Windows:**
   ```bash
   flutter run -d windows
   ```
   
   **En Web:**
   ```bash
   flutter run -d chrome
   ```
   
   **En otros dispositivos:**
   ```bash
   flutter devices
   flutter run -d [device-id]
   ```

## 🎮 Cómo Usar

1. **Seleccionar Dificultad**: Haz clic en los botones Casual, Normal o Hardcore
2. **Interactuar con el Orbe**: Mueve el mouse sobre la pantalla para ver efectos
3. **Observar Efectos**: 
   - Los colores cambian según la dificultad
   - Las partículas responden a la energía del orbe
   - La iluminación se ajusta dinámicamente

## 🏗️ Estructura del Proyecto

```
lib/
├── main.dart                    # Punto de entrada de la aplicación
├── assets.dart                  # Gestión de recursos y shaders
├── styles.dart                  # Estilos y colores
├── common/                      # Utilidades compartidas
│   ├── shader_effect.dart       # Efectos de shader
│   ├── ticking_builder.dart     # Constructor de animaciones
│   └── ui_scaler.dart          # Escalado de UI
├── orb_shader/                  # Sistema del orbe
│   ├── orb_shader_config.dart   # Configuración del shader
│   └── orb_shader_widget.dart   # Widget del orbe
└── title_screen/                # Pantalla principal
    ├── title_screen.dart        # Lógica principal
    ├── title_screen_ui.dart     # Interfaz de usuario
    └── particle_overlay.dart    # Sistema de partículas

assets/
├── images/                      # Imágenes y texturas
├── fonts/                       # Fuentes personalizadas
└── shaders/                     # Shaders GLSL
    ├── orb_shader.frag         # Shader del orbe
    └── ui_glitch.frag          # Shader de distorsión
```

## 🌐 Configuración Web

Para que los shaders funcionen correctamente en web, el proyecto está configurado para usar **CanvasKit** en lugar del renderizador HTML DOM:

```javascript
engineInitializer.initializeEngine({
  renderer: 'canvaskit'
})
```

## 🎨 Características Técnicas

### Shaders de Fragmentos
- **UI Glitch Shader**: Aplica distorsión al título
- **Orb Shader**: Renderiza el orbe con efectos de iluminación

### Sistema de Partículas
- Generación procedural de partículas
- Física realista con aceleración y fade-out
- Colores dinámicos basados en el estado del orbe

### Animaciones
- Fade-in secuencial de elementos UI
- Transiciones de color suaves
- Efectos de hover interactivos
- Pulsos aleatorios de iluminación

## 🔧 Personalización

### Cambiar Colores
Edita `lib/styles.dart`:
```dart
static const orbColors = [
  Color(0xFF71FDBF),  // Verde
  Color(0xFFCE33FF),  // Morado
  Color(0xFFFF5033),  // Rojo
];
```

### Ajustar Partículas
Modifica `lib/title_screen/particle_overlay.dart`:
```dart
// Cambiar velocidad de partículas
double vel = rnd(1, 2) * (1 + energy * 1.8);

// Cambiar tiempo de vida
lifespan: rnd(1, 2) * 20 + energy * 15,
```

## 🐛 Solución de Problemas

### Los shaders no funcionan en web
- Asegúrate de que `web/index.html` esté configurado para usar CanvasKit
- Verifica que los archivos `.frag` estén en `assets/shaders/`

### Errores de compilación
```bash
flutter clean
flutter pub get
flutter run
```

### Problemas de rendimiento
- Los shaders requieren GPU compatible
- En dispositivos móviles, algunos efectos pueden ser limitados

## 📱 Compatibilidad

| Plataforma | Estado | Notas |
|------------|--------|-------|
| Windows    | ✅ Completo | Todos los efectos disponibles |
| Web        | ✅ Completo | Requiere CanvasKit |
| macOS      | ✅ Completo | Todos los efectos disponibles |
| Linux      | ✅ Completo | Todos los efectos disponibles |
| Android    | ⚠️ Limitado | Algunos shaders pueden no funcionar |
| iOS        | ⚠️ Limitado | Algunos shaders pueden no funcionar |

## 🤝 Contribuciones

Las contribuciones son bienvenidas! Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está basado en el codelab oficial de Flutter "Next-Generation UI" y está disponible bajo los términos de la licencia BSD-3-Clause.

## 🙏 Agradecimientos

- [Flutter Team](https://flutter.dev) por el codelab original
- [Google Fonts](https://fonts.google.com) por la fuente Exo
- Comunidad de Flutter por las librerías utilizadas

## 📞 Contacto

- GitHub: [@TU_USUARIO](https://github.com/TU_USUARIO)
- Email: tu.email@ejemplo.com

---

⭐ Si te gustó este proyecto, ¡dale una estrella en GitHub!