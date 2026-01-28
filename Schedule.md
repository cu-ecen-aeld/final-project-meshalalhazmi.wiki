# Schedule

This project will be completed over three sprints with approximately equal effort per sprint.

---

## Sprint 1 – System Bring-Up and Base Image

**Goal:**  
Boot a custom Buildroot Linux image on Raspberry Pi 5 and verify basic hardware support.

**Planned Tasks:**
- Configure Buildroot for Raspberry Pi 5
- Build and boot Linux image from microSD
- Enable SPI and I²C in the kernel
- Verify SPI and RTC device nodes
- Capture boot logs for documentation

**Estimated Effort:**  
10–15 hours

**Definition of Done (DoD):**
- Buildroot build completes successfully
- System boots to shell on Raspberry Pi 5



**Issues:**
- Sprint 1: Boot Buildroot image on Raspberry Pi 5 (#1) – **Completed**
- Sprint 1: Enable SPI and I2C support for external peripherals (#2) – **Completed**
---

## Sprint 2 – Hardware Integration and Display Output

**Goal:**  
Display the current time on the e-paper screen using the hardware RTC.

**Planned Tasks:**
- Integrate DS3231 RTC over I²C
- Implement e-paper display control over SPI
- Develop clock application in C
- Display time immediately at boot
- Limit display refresh to once per minute

**Estimated Effort:**  
10–15 hours

**Definition of Done (DoD):**
- RTC provides correct time after reboot
- Time is displayed on the e-paper screen
- Display refreshes once per minute
- Application runs automatically at boot

**Issues:**

- Issue 3: Sprint 2 - Integrate DS3231 for RTC and Verify Time Persistence #4  **Completed**
- Issue 4: Sprint 2 - Display Time on E-Paper at Boot  **Completed** 


---

## Sprint 3 – Networking, NTP, and System Finalization

**Goal:**  
Add Wi-Fi connectivity, NTP synchronization, and finalize the system.

**Planned Tasks:**
- Add Wi-Fi support using pre-configured credentials
- Load Wi-Fi configuration from boot partition
- Enable NTP synchronization
- Refresh display after NTP sync
- Finalize documentation

**Estimated Effort:**  
10–15 hours

**Definition of Done (DoD):**
- Wi-Fi connects automatically at boot
- NTP successfully synchronizes system time
- Display updates after time synchronization
- Project documentation completed

**Issues:**
- Issue 5: Sprint 3 – Wi-Fi and NTP Support #6  -- not started --
- Issue 6: Sprint 3 – System Integration and Finalization #7 -- in progress-- 

