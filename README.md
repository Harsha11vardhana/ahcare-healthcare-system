# AH Care v5.0
## AI-Powered Hospital Management & Healthcare Administration Platform

**Developed for Adichunchanagiri Institute of Medical Sciences (AIMS)**

Adichunchanagiri Institute of Medical Sciences, Bellur Cross, B.G. Nagar, Nagamangala Taluk, Mandya District – 571448, Karnataka, India.

**Emergency Contact:** 08234-287800  
**Ambulance Services:** 108  
**Location:** [View Hospital on Google Maps](https://maps.app.goo.gl/SFzDhcJvJX1iuxh68)

---

## 1. Project Overview

AH Care v5.0 is a full-stack, AI-enabled Hospital Management System designed to streamline hospital operations, improve patient care coordination, and support efficient healthcare administration.

The platform integrates intelligent patient allocation, real-time bed management, digital patient records, appointment pre-booking, billing, emergency response coordination, and multilingual AI assistance into a unified healthcare management environment.

Designed around the operational requirements of a multi-specialty healthcare institution, AH Care aims to enhance administrative efficiency, resource utilization, and patient experience through technology-driven workflows.

## 2. Core Features

### Intelligent Healthcare Management
- **AI-Assisted Ward Allocation:** Severity-based patient assessment and recommended allocation across ICU, General, Private, Pediatric, Maternity, and Oncology wards.
- **Patient Management:** Patient registration, medical record tracking, admission management, and discharge workflows with backend persistence.
- **Live Bed Management:** Real-time monitoring of 300 beds distributed across six hospital wards.
- **Emergency Coordination:** Emergency patient prioritization, ICU allocation recommendations, and Code Blue alert management.

### Appointment & Clinical Services
- **Online Pre-Booking:** Priority-based appointment management using Urgent, High, Normal, and Routine classifications.
- **Multi-Specialty Support:** Centralized appointment and patient management across 22 medical departments.
- **Oncology & Cancer Care:** Dedicated cancer centre management, screening camp coordination, and specialized patient services.

### Financial & Administrative Operations
- **Integrated Billing:** Digital invoice generation and payment management.
- **Multiple Payment Methods:** UPI, credit/debit cards, net banking, cash, QR payments, and PayPal.
- **Healthcare Scheme Integration:** Support for PM-JAY, Arogya Karnataka, Vajpayee Arogyashree, and e-Sanjeevani workflows.
- **Reports & Analytics:** Operational dashboards, hospital statistics, and resource utilization insights.

### AI & Digital Experience
- **Bilingual AI Chatbot:** Conversational assistance in English and Kannada.
- **Backend AI Integration:** Dedicated API endpoints for AI-powered patient assistance and ward allocation.
- **Progressive Web Application:** Installable PWA experience with responsive support across desktop and mobile devices.
- **Dark Mode:** User interface with theme customization.
- **Hospital Location Integration:** Google Maps integration for hospital navigation.

## 3. Technology Architecture

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js |
| API Architecture | RESTful APIs |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JWT |
| Application Type | Progressive Web Application |
| AI Services | AI-powered allocation and chatbot APIs |

## 4. Project Structure

```text
ahcare5/
│
├── frontend/
│   ├── index.html
│   ├── assets/
│   ├── css/
│   ├── js/
│   └── manifest.json
│
└── backend/
    ├── server.js
    ├── routes/
    │   ├── auth.js
    │   ├── patients.js
    │   ├── beds.js
    │   ├── billing.js
    │   ├── ai.js
    │   └── prebooking.js
    │
    ├── models/
    │   └── Mongoose schemas
    │
    ├── utils/
    │   ├── demoStore.js
    │   └── seed.js
    │
    ├── .env.example
    └── package.json
```

## 5. Installation & Setup

### Prerequisites
- Node.js and npm
- MongoDB instance
- Git

### Backend Installation

```bash
# Navigate to the backend directory
cd backend

# Install dependencies
npm install

# Create environment configuration
cp .env.example .env

# Configure database and application credentials
```

### Start the Application

```bash
npm start
```

**Backend Server:** `http://localhost:5000`

Configure and launch the frontend separately according to its deployment configuration.

## 6. REST API Reference

| HTTP Method | Endpoint | Functionality |
|---|---|---|
| POST | `/api/auth/login` | User authentication and JWT generation |
| GET | `/api/patients` | Retrieve patient records |
| POST | `/api/patients` | Register a new patient |
| GET | `/api/beds/summary` | Retrieve ward occupancy statistics |
| GET | `/api/prebooking` | Retrieve appointment queue |
| POST | `/api/prebooking` | Create a pre-booking |
| POST | `/api/ai/allocate` | AI-assisted ward allocation |
| POST | `/api/ai/chat` | English and Kannada chatbot interaction |
| POST | `/api/billing` | Generate patient invoices |
| GET | `/api/dashboard/stats` | Retrieve hospital dashboard statistics |

## 7. Healthcare Service Coverage

The platform supports 22 medical departments, including:

- General Medicine
- General Surgery
- Orthopedics
- Pediatrics
- Obstetrics & Gynecology
- Cardiology
- Neurology
- Oncology
- Urology
- Psychiatry
- Dermatology
- Ophthalmology
- ENT
- Pulmonology
- Nephrology
- Gastroenterology
- Emergency Medicine
- And additional specialty services.

## 8. Project Objectives

1. Digitize essential hospital administration and patient management workflows.
2. Improve hospital resource utilization through intelligent allocation assistance.
3. Provide centralized visibility into bed availability and occupancy.
4. Streamline appointment scheduling and patient prioritization.
5. Improve access to healthcare information through multilingual AI assistance.
6. Support integration with government healthcare schemes.
7. Establish a scalable foundation for technology-enabled hospital operations.

## 9. Future Scope

- Electronic Health Record (EHR) integration.
- Predictive patient admission and bed-demand analytics.
- Medical report processing using AI.
- Advanced clinical decision-support capabilities.
- Hospital-wide interoperability and third-party healthcare integrations.
- Enhanced role-based access control and audit logging.

---

**AH Care v5.0 | Intelligent Healthcare. Connected Operations. Better Patient Experiences.**

*An AI-enabled healthcare management platform developed for academic innovation and demonstration purposes.*
