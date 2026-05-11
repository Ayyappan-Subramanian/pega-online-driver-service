# Online Driver Hiring Service - Pega Application

## Overview
Roads and Rides (R&R) is a transportation company that provides car booking services. As a new business initiative, R&R introduced a driver hiring service where customers can request a driver through phone or online for their travel needs.

This project is a **Pega Case Management solution** developed to automate the complete driver hiring process, ensuring smooth request handling, driver allocation, approvals, and customer communication.

> Note: Roads and Rides (R&R) is a dummy organization used for academic project purposes.

---

## Business Objective
To implement a scalable and automated system that enables:
- Customers to request drivers quickly
- Operations team to assign available drivers efficiently
- Smooth workflow tracking from request creation to trip completion

Initially, the service is designed for **Chennai**, with the ability to expand to other cities in the future.

---

## Key Features
- Customer driver request creation (Online / Phone channel)
- Driver availability check and assignment workflow
- Case lifecycle management (Request → Allocation → Confirmation → Completion)
- SLA tracking and status monitoring
- Notifications and customer updates
- Role-based access for Customer Service, Operations, and Admin teams
- Audit trail and reporting support

---

## Technology Stack
- **Platform:** Pega PRPC / Pega Platform
- **Workflow Type:** Case Management
- **Database:** (Mention if used: PostgreSQL / Oracle / MySQL)
- **Integrations:** REST APIs (if applicable)
- **Other Concepts:** SLA, Work Queues, Routing, RBAC

---

## High Level Architecture
The application is designed using Pega best practices with:
- Standard case lifecycle stages
- Assignment-based routing
- Configurable rules for city expansion and future scalability

📌 Detailed design is available in the HLD document.

---

## Documentation
- 📄 **High Level Design (HLD):** `/docs/HLD.pdf`
- 🎥 **Demo Video:** *(Add your YouTube/Drive link here)*

---

## Screenshots
(Add screenshots here)

Example:
![Case Lifecycle](screenshots/case-lifecycle.png)

---

## Future Enhancements
- Multi-city support beyond Chennai
- Driver rating and feedback module
- Automated driver allocation using priority and distance logic
- Mobile-friendly customer interface

---

## Disclaimer
This project is created for academic/demo purposes.  
No real customer data or proprietary organization data is used.