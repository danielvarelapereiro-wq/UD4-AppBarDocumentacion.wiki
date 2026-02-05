# Guía de Despliegue de MoMo´s Bar

Este documento detalla los procedimientos necesarios para desplegar la aplicación **MoMo´s Bar** en sus diferentes plataformas soportadas.

---

## 1. Modos de Compilación
Antes de generar cualquier paquete, es fundamental entender que Flutter maneja tres modos de ejecución. Para esta guía, nos centraremos exclusivamente en el modo **Release**.

* **Release:** Es el modo para usuarios finales.Utiliza compilación AOT (Ahead Of Time) para obtener código nativo optimizado, el menor tamaño posible y el máximo rendimiento.

---

## 2. Despliegue en Android (APK y AAB)
Para Android, existen dos formatos principales de distribución según el destino:

### A. Generación de APK (Instalación directa)
Ideal para instalar directamente en dispositivos físicos o distribuir mediante un servidor propio.
1. Ejecuta el comando:
   `flutter build apk --release`
2. El archivo se generará en: `build/app/outputs/flutter-apk/app-release.apk`.

### B. Generación de AAB (Google Play Store)
Es el formato recomendado para subir a la tienda oficial.
1. Ejecuta el comando:
   `flutter build appbundle --release`
2. El archivo resultante en `build/app/outputs/bundle/release/app-release.aab` debe subirse a Google Play Console.

> **Nota sobre la firma:** Para producción, la app debe estar firmada digitalmente con un archivo **keystore** para garantizar que las actualizaciones provienen del mismo desarrollador.

---

## 3. Despliegue en iOS (IPA)
El despliegue en iOS requiere obligatoriamente un ordenador **Mac con Xcode** y una cuenta de Apple Developer.

1.  **Configuración:** Es necesario registrar el *Bundle ID* en Apple Developer y configurar el *Signing & Capabilities* en Xcode.
2.  **Compilación:** Ejecuta el comando:
    `flutter build ipa --release` 
3.  **Distribución:** El archivo `.ipa` generado puede subirse a **TestFlight** para pruebas beta o directamente a la **App Store** para su publicación oficial.

---

## 4. Despliegue Web (PWA)
Flutter compila la aplicación a un conjunto de archivos estáticos (HTML, JS, CSS y assets).

1.  **Generar la build:**
    `flutter build web --release`
2.  **Archivos generados:** Todo el contenido de la carpeta `build/web` debe subirse a un servidor web (como Firebase Hosting, GitHub Pages o Nginx).
3.  **Experiencia PWA:** Gracias al `manifest.json` y el *Service Worker* generados, el usuario puede "instalar" la web en su móvil como si fuera una app nativa.

---

## 5. Despliegue en Escritorio (Windows)
Para distribuir la aplicación en sistemas de escritorio:

1.  **Compilación:**
    `flutter build windows --release`
2.  **Resultado:** Se genera un ejecutable `.exe` en `build/windows/runner/Release/`.
3.  **Instalador:** No basta con enviar el `.exe` suelto; se recomienda usar herramientas como **Inno Setup** para crear un instalador clásico que incluya las librerías DLL y los assets necesarios.