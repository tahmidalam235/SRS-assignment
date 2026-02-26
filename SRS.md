# Software Requirements Specification (SRS)

# Study Group Finder System

---

## 1. Introduction

### 1.1 Purpose
The purpose of this document is to define the software requirements for the Study Group Finder System. This system is designed to help students create, search, and join study groups efficiently.

### 1.2 Scope
The Study Group Finder System is a web-based application that enables students to connect for academic collaboration. The system allows users to create study groups, search for relevant groups, and join groups based on subjects and interests.

### 1.3 Intended Audience
This document is intended for developers, instructors, project evaluators, and stakeholders.

### 1.4 Definitions
User – A student using the system  
Admin – The person responsible for managing the system  

---

## 2. Overall Description

### 2.1 Product Perspective
The Study Group Finder System is a standalone web application designed to improve student collaboration and academic interaction.

### 2.2 User Classes
- Student (Regular User)
- Admin

### 2.3 Operating Environment
The system will operate on modern web browsers with internet connectivity.

### 2.4 Constraints
- Internet connection is required  
- System depends on browser compatibility  

---

## 3. Functional Requirements

### FR1 – User Registration  
The system shall allow students to create an account using email and password.

### FR2 – User Login  
The system shall allow registered users to log into the system.

### FR3 – User Profile Management  
The system shall allow users to update their profile information.

### FR4 – Create Study Group  
The system shall allow users to create study groups by specifying subject, description, and schedule.

### FR5 – Search Study Group  
The system shall allow users to search study groups based on subject or keywords.

### FR6 – Join Study Group  
The system shall allow users to join available study groups.

### FR7 – Leave Study Group  
The system shall allow users to leave joined study groups.

### FR8 – View Group Details  
The system shall display detailed information about study groups.

### FR9 – Notification System  
The system shall notify users about group updates or activities.

### FR10 – Admin Management  
The system shall allow the admin to manage users and study groups.

---

## 4. Non-Functional Requirements

### Performance  
The system shall respond within 3 seconds for user actions.

### Security  
The system shall ensure secure authentication and data protection.

### Usability  
The system interface shall be simple, intuitive, and user-friendly.

### Reliability  
The system shall operate with minimal failures.

### Availability  
The system shall be accessible 24/7.

---

## 5. Assumptions and Dependencies

- Users have internet access  
- Users possess basic technical knowledge  
- The system depends on web browser compatibility
