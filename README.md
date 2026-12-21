# Domino VIP App

Aplicación web y móvil de gestión de partidas, torneos VIP, sistema de puntos / apuestas virtuales, medallas y estadísticas de Dominó.

## Funcionalidades principales
- Marcador y gestión de partidas en tiempo real con **Supabase**.
- Sistema de puntos virtuales (`betting_points`) para torneos y tienda de cosméticos.
- Feedback háptico (`expo-haptics`), efectos de sonido (`expo-av`) y animaciones de celebración (`react-native-confetti-cannon`).
- Lectura y generación de códigos QR (`jsqr`, `qrcode-generator`).
- Captura de pantalla y compartido de resultados (`react-native-view-shot`, `expo-sharing`).
- Soporte multiplataforma: iOS, Android y Web (`react-native-web`).

## Stack
- React Native (`0.81`) + Expo SDK `54` + React `19`
- TypeScript (`5.9`)
- Supabase (`@supabase/supabase-js`)
- AsyncStorage (`@react-native-async-storage/async-storage`)

## Variables de entorno (opcionales)
- `EXPO_PUBLIC_SUPABASE_URL`
- `EXPO_PUBLIC_SUPABASE_ANON_KEY`

## Ejecución local
```bash
npm install
npm start          # Expo Go / Dev Client
npm run web        # Versión Web
npm run build      # Exportación Web
```
