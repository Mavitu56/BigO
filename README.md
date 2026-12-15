# 📷 Big O Analyser

[![CI](https://github.com/Mavitu56/BigO/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mavitu56/BigO/actions/workflows/ci.yml)

Aplicativo mobile desenvolvido com **React Native** e **Expo** para reconhecimento de códigos pela câmera e classificação automática da complexidade de algoritmos (**notação Big-O**).

---

## Tecnologias

- **React Native** `0.76.9` & **Expo** `~52` (`expo-router`)
- **TypeScript**
- **react-native-vision-camera** & **react-native-vision-camera-text-recognition**
- **@react-native-ml-kit/text-recognition**
- **react-native-fast-opencv** & **react-native-image-crop-picker**

---

## Funcionalidades Principais

- Captura e reconhecimento de texto/código diretamente pela câmera ou galeria.
- Classificação automática da complexidade Big-O com modelos de IA treinados.

---

## Como Rodar Localmente

```bash
git clone https://github.com/Mavitu56/BigO.git
cd BigO
npm install
npx expo run:android
```

> **Nota sobre branches:** `master` é a branch padrão histórica (protegida). O desenvolvimento atualizado está nas branches **`main`** e **`front-model`** (mais recente).
