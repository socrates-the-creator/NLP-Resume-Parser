<center>

# **Resume Parser Using NLP**

</center>

## **Table of Contents**

* [Overview](#overview)
* [Key Features](#key-features)
* [Technologies Used](#technologies-used)
* [Functionalities](#functionalities)

  * [User](#user)
  * [Recruiters](#recruiters)
  * [Feedback](#feedback)
  * [Admin](#admin)
* [Future Enhancements](#future-enhancements)

---

## **Overview**

The **Resume NLP Parser** is an intelligent recruitment automation tool that leverages advanced **Natural Language Processing (NLP)** techniques to simplify and accelerate the hiring process. It automatically extracts, analyzes, and visualizes critical information from resumes, empowering recruiters to make data-driven decisions. Designed to assist both applicants and recruiters, this system enhances the hiring experience with accurate parsing and insightful analytics.

---

## **Key Features**

* **Comprehensive Resume Parsing**: Extracts essential details such as personal information, education, work experience, and skills from PDF resumes.

* **Intelligent NLP Processing**: Uses libraries like **NLTK** and **spaCy** to identify key phrases, entities, and skill patterns for evaluating candidates effectively.

* **Interactive Data Visualization**: Displays analyzed data through clear and interactive visualizations for quick interpretation.

* **Advanced Search and Filtering**: Allows recruiters to search and filter resumes efficiently based on specific skills or criteria.

---

## **Technologies Used**

This project is built using the following tools and technologies:

* **Python** – Core programming language for backend logic, NLP processing, and data handling.
* **NLP Libraries** – NLTK and spaCy for tokenization, named entity recognition (NER), and text analysis.
* **Streamlit** – For creating an intuitive and responsive web-based interface.
* **Matplotlib & Plotly** – For generating visual and interactive representations of extracted data.
* **SQLite** – For storing and managing parsed resume information efficiently.
* **spaCy NER Pipeline** – For training customized models focused on skill extraction.

---

## **Functionalities**

### **User**

Users can upload their resumes in PDF format. The system parses and displays extracted data such as education, skills, experience, and contact details in an organized layout.

### **Recruiters**

Recruiters can upload multiple resumes and specify target skills. The system performs keyword-based searches and returns structured results, allowing recruiters to identify suitable candidates efficiently.

### **Feedback**

This section allows users to share feedback or suggestions for improving parsing accuracy, interface usability, and additional features. It helps in continuously refining the system.

### **Admin**

Admins have authenticated access to manage uploaded resumes and user feedback. They can review parsed results, download stored files, and oversee overall system maintenance.

---

## **Future Enhancements**

Planned upgrades for the project include:

* **Integration of Machine Learning** – Incorporating ML algorithms to improve accuracy in candidate categorization and scoring.
* **Customizable Parsing Options** – Allowing users to tailor the parsing model for specific job roles or industries.
* **Enhanced Database Architecture** – Implementing a more scalable and secure database for better long-term data management.