# Meshal Alhazmi Final Project Video

This page provides an overview of Meshal Alhazmi's contribution to the ECEA 5307 Final Project
---

## Video link
- **Video:**  https://youtu.be/vJmyrYo-2sA

## Project Overview (My Contribution)

This video demonstrates my final project for the course **ECEA 5305 – Embedded Linux**.  
This is a **single-student project**, and I was responsible for the full system design, implementation, and integration.

It demonstrates the following:

- A **custom Linux image built with Buildroot** successfully booting on the Raspberry Pi 5  
- The **DS3231 RTC** connected over **I²C**, used as the system time source  
- The **e-paper display** connected over **SPI**  
- The **clock application running on Linux**, reading the time from the RTC and displaying it on the e-paper screen  
- The display **updates once per minute**, demonstrating correct timing, application logic, and peripheral integration




 
---
## Challenges
- Building embedded Linux systems on Raspberry Pi requires understanding both **kernel configuration** and **firmware device-tree overlays**
- Peripheral issues can appear as driver problems when the real cause is **missing or misapplied device-tree overlays**

---

## Lessons Learned

- **SPI, I²C, and NTP** were topics not covered in the course, requiring the use of **external resources** such as documentation, online tutorials, community forums (e.g., Stack Overflow), and AI tools to understand and implement them correctly
- This project demonstrates a complete embedded Linux workflow, from Buildroot image creation to hardware startup and application execution. 
