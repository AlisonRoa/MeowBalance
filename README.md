# 💰 Finanzas Personales — Aplicación Desktop

Aplicación de escritorio para la gestión integral de finanzas personales, incluyendo ingresos, gastos, deudas, ahorro y análisis basado en reglas financieras.

---

## 🎯 Propósito del Proyecto

Este proyecto fue diseñado para profundizar en:

* Arquitectura MVVM
* Manejo de estado local
* Representación clara de información financiera
* Experiencia de usuario orientada a toma de decisiones

---

## 🧠 Arquitectura

Se implementa el patrón **MVVM (Model-View-ViewModel)**:

* **Model** → Entidades de dominio (transacciones, deudas, categorías)
* **ViewModel** → Lógica de presentación y estado
* **View** → Interfaz en WPF

### Principios aplicados:

* Separación estricta UI / lógica
* Binding de datos reactivo
* Lógica desacoplada de la vista
* Persistencia local independiente

---

## ⚙️ Stack Tecnológico

* .NET 8
* WPF
* MVVM
* SQLite

---

## ✨ Características Clave

* Registro de ingresos y gastos por período (semana, quincena, mes)
* Gestión de deudas y seguimiento de pagos
* Objetivos de ahorro con progreso visual
* Aplicación de reglas financieras (ej: 40/30/30)
* Calculadora de arqueo basada en denominaciones

---

## 🧩 Decisiones Técnicas Relevantes

* Uso de MVVM para mantener mantenibilidad y escalabilidad
* Separación de categorías de ingresos y gastos para claridad contable
* Persistencia en SQLite para ejecución offline
* Representación visual de métricas para facilitar análisis

---

## 📈 Posibles Extensiones

* Visualización avanzada (gráficas)
* Exportación de datos (Excel/PDF)
* Sincronización multi-dispositivo

---

## 🧑‍💻 Enfoque de Aprendizaje

Este proyecto demuestra:

* Dominio de patrones de arquitectura en desktop
* Capacidad de modelar lógica financiera
* Diseño de interfaces orientadas a análisis

---
