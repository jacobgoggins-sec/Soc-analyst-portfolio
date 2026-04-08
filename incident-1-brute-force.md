# 🚨 Incident Report: Brute Force Attack

**Platform:** LetsDefend  
**Date:** March 2026  

---

## 🧠 Summary
A potential brute force attack was detected after multiple failed login attempts were observed from a single external IP address targeting a user account.

---

## 🔍 Investigation Steps
- Reviewed authentication logs in the SIEM dashboard  
- Identified repeated failed login attempts within a short time frame  
- Correlated IP address across multiple login events  
- Checked for successful login attempts following failures  

---

## ⚠️ Findings
- High volume of failed login attempts from a single IP  
- Activity matched brute force attack patterns  
- No successful login detected during the attack window  

---

## 🛡️ Response
- Recommended blocking the suspicious IP address  
- Suggested enabling account lockout policies  
- Advised monitoring affected account for further activity  

---

## 🧰 Tools Used
- SIEM dashboard  
- Log analysis tools  

---

## 📸 Evidence
![Brute Force Screenshot](your-image-name.png)
