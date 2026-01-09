<h1 align="center">1337-Active Directory lab</h1>
<img width="1100" height="498" alt="image" src="https://github.com/user-attachments/assets/b012ed09-b7ac-4926-b899-1fdcbfa97c58" />


**From Beginner to Intermediate Attacks**

This repository contains the **Active Directory lab resources and screenshots** for the walkthrough published on Medium:👉 [Medium Article](https://medium.com/@nashra432/active-directory-lab-and-attacks-from-beginner-to-intermediate-d3234deb7c2d)


---

## 📌 Overview

This project documents an **Active Directory (AD)** security lab I built to practice common **offensive security techniques** starting from beginner level up to intermediate attack flows. The goal is to demonstrate each attack end-to-end, show commands, outputs, and mitigation notes where relevant. :contentReference[oaicite:2]{index=2}

---

## 🧰 Lab Environment Setup

My lab consists of the following machines:

| Machine | Role |
|--------|------|
| **Windows Server 2019** | Domain Controller (DC) |
| **Windows 11 (x2)** | User workstations |
| **Kali Linux** | Attacker machine |

Full details, tools used, and setup steps are documented in the Medium article : 👉 [Medium Article](https://medium.com/@nashra432/active-directory-lab-and-attacks-from-beginner-to-intermediate-d3234deb7c2d)


---

## 🛠 Tools Used

These tools are used in the lab to perform attacks:

- `Responder` — captures name-resolution hashes  
- `Impacket` — relay and attack tooling  
- `mitm6` — rogue IPv6 DNS server attack  
- `CrackMapExec` — AD enumeration & exploitation  
- `John the Ripper` — hash cracking  

More tools and links are provided in the write-up : 👉 [Medium Article](https://medium.com/@nashra432/active-directory-lab-and-attacks-from-beginner-to-intermediate-d3234deb7c2d)


---

## ⚔️ Attacks Covered

The following attacks were performed as part of the lab 

1. **LLMNR / NBT-NS Poisoning**  
2. **SMB Relay Attack**  
3. **Pass-the-Password**  
4. **Pass-the-Hash**  
5. **IPv6 DNS Takeover**  
6. **Kerberoasting**

---

## 📸 Screenshots 
1. **LLMNR / NBT-NS Poisoning**
   
<img width="1080" height="307" alt="image" src="https://github.com/user-attachments/assets/95ace463-ef6f-4869-bfce-01c604b09982" />
<img width="1001" height="332" alt="image" src="https://github.com/user-attachments/assets/ac04f4ae-4b1e-40a4-bb5b-17cc75c5c119" />

2. **SMB relay Attack**
   
<img width="1100" height="529" alt="image" src="https://github.com/user-attachments/assets/1695ed37-2e84-426d-b5ad-fa85f6afb6fe" />
<img width="1100" height="625" alt="image" src="https://github.com/user-attachments/assets/0a9c97b9-350e-4060-99c2-2599a91258d0" />
<img width="1100" height="511" alt="image" src="https://github.com/user-attachments/assets/558fa99b-138c-4bd4-9280-26fdf761c216" />
<img width="1100" height="505" alt="image" src="https://github.com/user-attachments/assets/ca069355-73db-4989-ac0c-ef8e236a697e" />
<img width="1100" height="488" alt="image" src="https://github.com/user-attachments/assets/c93ec691-8bc2-4df5-85f0-95ed88411e79" />
<img width="1100" height="494" alt="image" src="https://github.com/user-attachments/assets/552bc48c-f280-458a-8adc-0e8fdcb5fd66" />
<img width="1001" height="681" alt="image" src="https://github.com/user-attachments/assets/88ace4f0-5be5-4c36-8eae-bb1b67056d96" />

3. **Pass-the-Password and Pass-the-Hash**

<img width="1020" height="625" alt="image" src="https://github.com/user-attachments/assets/acd82b9c-81b8-41ad-85d4-356c546c153f" />
<img width="1100" height="498" alt="image" src="https://github.com/user-attachments/assets/5f868232-1870-430c-bff1-09beee2bf451" />
<img width="1100" height="207" alt="image" src="https://github.com/user-attachments/assets/c969aff9-a230-4df8-93b3-2579ec8a4a05" />

4. **Pv6 DNS Takeover**

<img width="1100" height="580" alt="image" src="https://github.com/user-attachments/assets/f52c85fd-1ff9-4320-8f71-8b27762ad1d5" />
<img width="886" height="309" alt="image" src="https://github.com/user-attachments/assets/76ef2e33-d1d7-4b70-bd9e-5bdb48031ff3" />
<img width="1100" height="579" alt="image" src="https://github.com/user-attachments/assets/c2489d02-cd3e-49aa-bd50-2761e38ad4d4" />
<img width="1100" height="582" alt="image" src="https://github.com/user-attachments/assets/6c30a43c-c01e-4f0c-b766-3bcfe5d9a292" />

5. **Kerberoasting**

<img width="1035" height="505" alt="image" src="https://github.com/user-attachments/assets/2d238577-5498-4c2d-872b-8aea96feb8ec" />



















