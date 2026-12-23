# Conecta Company — Atención al Cliente en la Nube con AWS

![Amazon S3](https://img.shields.io/badge/Amazon_S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white)
![Amazon Lex V2](https://img.shields.io/badge/Amazon_Lex_V2-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Amazon Connect](https://img.shields.io/badge/Amazon_Connect-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Idioma](https://img.shields.io/badge/Locale-es--419-blue?style=for-the-badge)
![AWS Free Tier](https://img.shields.io/badge/FinOps-AWS_Free_Tier-success?style=for-the-badge)

![Portada Amazon Connect Developer Academy - Judith Grau](./evidence/portada-conecta-company.jpeg)

**Autora:** Judith Grau — AWS Certified Cloud Practitioner | Estudiante de Desarrollo de Software (IFTS N° 29) | AWS Women in Cloud  
**Programa:** Amazon Connect Developer Academy (LATAM)  
**Repositorio base de referencia:** [In2clouds-Brazil/aws-connect-challenge-latam](https://github.com/In2clouds-Brazil/aws-connect-challenge-latam)

---

## 📊 1. Impacto y Arquitectura de la Solución

### 🏗️ Arquitectura General de la Solución

![Arquitectura de la solución: Conecta Company](./evidence/arquitectura-conecta-company.svg)

| Dimensión | Implementación y Resultado |
| :--- | :--- |
| **Frontend (Amazon S3)** | Sitio web estático público alojado en el bucket `conecta-company-judith-grau-2026` (`us-east-1`) con el widget de chat de Amazon Connect embebido. |
| **Bot Conversacional (Amazon Lex V2)** | `ConectaCompanyBot` (`es-419`) con **10 intenciones en español natural** (sin depender de números iniciales de menú), alineado desde Connect mediante `LanguageCode = es-419`. |
| **Flujo de Contacto (Amazon Connect)** | `ConectaCompany-Chat-Bot` integrando bienvenida, submenús, transferencia a `BasicQueue`, atención en vivo en CCP (`agente01`) y cierre controlado. |
| **Casos de Borde Validados en Vivo** | • **`Default` + `Loop`:** 2 iteraciones con aviso de aclaración y derivación automática a `BasicQueue`.<br>• **`Timeout`:** Límite de 1 minuto con mensaje de espera agotada y `Disconnect` sin ocupar agentes.<br>• **`At capacity` / `Error`:** Contingencia controlada comprobada al saturar temporalmente la cola. |
| **Trazabilidad y FinOps** | Datos verificados en *Contact search* e *Historical metrics* (`BasicQueue`), operando íntegramente en cuenta personal dentro del **AWS Free Tier**. |

---

## 📂 2. Estructura del Repositorio

```text
amazon-connect-lab/
├── sitio-s3/                 # Sitio estático final (index.html + styles.css) con el widget de chat integrado
├── evidence/                 # Capturas de evidencia (flujo, sitio S3, pruebas en vivo, métricas y casos de borde)
├── badges/                   # Insignias AWS Knowledge obtenidas en la Amazon Connect Developer Academy
└── README.md                 # Documentación principal del proyecto
```

---

## 🖼️ 3. Evidencias Visuales

### 🏗️ Arquitectura y Sitio en S3

**Flujo de contacto `ConectaCompany-Chat-Bot` en Amazon Connect**

![Flujo de contacto ConectaCompany-Chat-Bot en Amazon Connect](./evidence/00-flujo-contact-flow.png)

**Sitio estático en Amazon S3 con el widget de chat Conecta Support**

![Sitio estático en Amazon S3 con el widget de chat](./evidence/01-sitio-s3-widget.png)

### 💬 Pruebas en Vivo (Sitio → CCP)

**Prueba 1 — Consulta al Equipo Comercial**

![Prueba 1: consulta comercial desde el sitio y atención en CCP](./evidence/05-prueba1-comercial-sitio-ccp.png)

**Prueba 2 — Consulta de Soporte Técnico**

![Prueba 2: consulta de soporte técnico desde el sitio y atención en CCP](./evidence/06-prueba2-soporte-sitio-ccp.png)

**Panel del agente (`agente01`) en CCP**

![Panel del agente en CCP con las interacciones atendidas](./evidence/06b-panel-agente-ccp-interacciones.png)

### 📈 Métricas y Trazabilidad

**Historical metrics — Colas (`BasicQueue`)**

![Historical metrics de la cola BasicQueue](./evidence/07-historical-metrics-queues.png)

**Contact search — Listado de contactos**

![Contact search: listado de contactos](./evidence/08-contact-search-lista.png)

**Contact search — Detalle de un contacto**

![Contact search: detalle de un contacto](./evidence/09-contact-search-detalle.png)

### 🧪 Casos de Borde Validados

**`Default` + `Loop` — 2 intentos y derivación a `BasicQueue`**

![Prueba de Default con Loop de 2 intentos](./evidence/10-prueba-default-loop-2-intentos.png)

**`Timeout` — 1 minuto sin respuesta y `Disconnect`**

![Prueba de Timeout de 1 minuto](./evidence/11-prueba-timeout-1-minuto.png)

**`At capacity` — Contingencia por cola saturada**

![Prueba de At capacity con cola saturada](./evidence/12-prueba-at-capacity.png)

---

## 🤖 4. Intenciones de ConectaCompanyBot (es-419)

El bot reconoce las consultas en **español natural**, sin obligar al cliente a elegir números de menú:

| # | Intención | Ámbito |
| :---: | :--- | :--- |
| 1 | `Inscripciones` | Menú principal |
| 2 | `CursosCapacitaciones` | Menú principal |
| 3 | `SoporteTecnico` | Menú principal |
| 4 | `InformacionFinanciera` | Menú principal |
| 5 | `EquipoComercial` | Menú principal |
| 6 | `HablarConAgente` | Menú principal |
| 7 | `CursosDisponibles` | Submenú Inscripciones |
| 8 | `ProcesoInscripcion` | Submenú Inscripciones |
| 9 | `DuracionContenido` | Submenú Cursos |
| 10 | `CertificadosFinalizacion` | Submenú Cursos |

---

## 🔒 5. Seguridad y Privacidad

Este repositorio tiene **fines educativos y de portafolio profesional**. No contiene credenciales, llaves de acceso (*access keys*), tokens ni configuraciones sensibles del entorno AWS. Las capturas corresponden a pruebas realizadas en un entorno de laboratorio personal dentro del AWS Free Tier.

---

## 🌐 6. Sitio en Vivo y Demo

- **Sitio público (S3):** [http://conecta-company-judith-grau-2026.s3-website-us-east-1.amazonaws.com](http://conecta-company-judith-grau-2026.s3-website-us-east-1.amazonaws.com)
- **Video de demostración:** [![Ver Demo en Video](https://img.shields.io/badge/Ver_Demo-Google_Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1bD1O0ZeAQxSS48R6Doe4rnbCPUHktlYf/view?usp=drive_link)

---

## 🏅 Insignias Obtenidas

<p align="center">
  <img src="./badges/1-aws-knowledge-amazon-connect-fundamentals-training-.png" alt="AWS Knowledge: Amazon Connect Fundamentals" width="135" />
  <img src="./badges/2-aws-knowledge-amazon-connect-ai-fundamentals-traini.png" alt="AWS Knowledge: Amazon Connect AI Fundamentals" width="135" />
  <img src="./badges/3-aws-knowledge-amazon-connect-reporting-analytics-tr.png" alt="AWS Knowledge: Amazon Connect Reporting & Analytics" width="135" />
  <img src="./badges/4-aws-knowledge-amazon-connect-communications-special.png" alt="AWS Knowledge: Amazon Connect Communications Specialist" width="135" />
  <img src="./badges/5-aws-knowledge-amazon-connect-developer-training-bad.png" alt="AWS Knowledge: Amazon Connect Developer" width="135" />
</p>
