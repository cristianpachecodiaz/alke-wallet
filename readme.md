# Alke Wallet 💳

Alke Wallet es una aplicación de billetera digital diseñada para una empresa fintech. Su objetivo principal es brindar a los usuarios una solución segura, dinámica y fácil de usar para administrar sus activos financieros de manera completamente digital.

Este proyecto corresponde a la Evaluación Integradora del **Módulo 2: Fundamentos del desarrollo Front-end**.

## 🚀 Funcionalidades Principales

- **Registro e Inicio de Sesión:** Acceso mediante credenciales (simuladas) y asignación de saldo inicial.
- **Administración de Fondos:** Visualización de saldo disponible en tiempo real.
- **Depósitos:** Interfaz validada para la carga de saldo a la cuenta.
- **Envío de Dinero:** Transferencia de fondos a terceros con gestión de agenda (RUT y Número de Cuenta para estándar chileno).
- **Historial de Transacciones:** Registro y filtrado de los últimos movimientos realizados en la cuenta (depósitos, compras y transferencias).

## 🛠️ Tecnologías Utilizadas

La interfaz de usuario responsive fue construida con el siguiente stack tecnológico:

- **HTML5:** Estructuración semántica.
- **CSS3:** Estilos base y responsividad.
- **Bootstrap 5:** Sistema de grillas, modales, tarjetas y utilidades de diseño.
- **JavaScript (Vanilla):** Lógica de negocio, validaciones y manejo del `localStorage` para simular la persistencia de datos (Back-end simulado).
- **jQuery:** Manipulación ágil del DOM y manejo de eventos.

## 📂 Estructura del Proyecto

El flujo de navegación está dividido en las siguientes pantallas:

1. `index.html` - Landing page y punto de entrada.
2. `login.html` - Pantalla de autenticación de usuarios.
3. `menu.html` - Dashboard principal y resumen financiero.
4. `deposit.html` - Interfaz para el ingreso de fondos.
5. `sendmoney.html` - Módulo de transferencias y gestión de agenda de contactos.
6. `transactions.html` - Historial de últimos movimientos con filtros dinámicos.

## ⚙️ Instalación y Uso

Al ser un proyecto estrictamente Front-end, no requiere instalación de dependencias, servidores ni bases de datos. 

1. Clona este repositorio:
   ```bash
   git clone [https://github.com/cristianpachecodiaz/alke-wallet](https://github.com/cristianpachecodiaz/alke-wallet)