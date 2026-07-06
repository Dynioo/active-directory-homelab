# Active Directory Home Lab

## Opis projektu
Projekt przedstawia środowisko laboratoryjne symulujące infrastrukturę małej firmy opartej o Active Directory Domain Services (AD DS) w systemie Windows Server.

Celem projektu było odwzorowanie typowego środowiska firmowego oraz rozwój praktycznych umiejętności z zakresu administracji systemami Windows Server, zarządzania domeną oraz podstawowej diagnostyki infrastruktury IT.

---

## Wykorzystane technologie
- Windows Server (Active Directory Domain Services)
- Active Directory
- DNS (integracja z AD DS)
- DHCP Server
- Group Policy (GPO)
- Print Server (Windows Print Management)
- Windows 11 (stacja kliencka)
- VirtualBox (środowisko wirtualne)

---

## Zakres prac

- Instalacja i konfiguracja kontrolera domeny (AD DS)
- Projekt struktury OU, użytkowników i grup
- Integracja DNS z Active Directory
- Konfiguracja DHCP i autoryzacja w domenie
- Konfiguracja DNS Forwarders
- Dołączenie stacji Windows 11 do domeny
- Implementacja Group Policy (GPO):
  - mapowanie dysków sieciowych
  - udostępnianie drukarek
- Konfiguracja Print Server
- Zarządzanie uprawnieniami (Least Privilege)
- Blokada kont po błędnych logowaniach
- Delegacja uprawnień (helpdesk: reset haseł, odblokowanie kont)
- Backup i odtwarzanie System State (AD)
- Diagnostyka problemów (DNS, domain join)

---

## Zdobyte umiejętności

- Administracja Windows Server i Active Directory
- Projektowanie i zarządzanie strukturą domeny (OU, GPO, grupy)
- Konfiguracja usług DHCP oraz DNS Forwarders
- Zarządzanie adresacją IP w środowisku domenowym
- Integracja usług sieciowych z Active Directory
- Implementacja polityk bezpieczeństwa w środowisku domenowym
- Delegowanie uprawnień (model least privilege)
- Administracja usługą Print Server w środowisku Windows Server
- Tworzenie kopii zapasowych Active Directory (System State)
- Konfiguracja środowiska firmowego (file sharing, drive mapping)
- Diagnostyka i rozwiązywanie problemów infrastruktury IT
- Praktyczne zrozumienie pracy w środowisku enterprise IT

---

## Cel projektu
Projekt wykonany w celach edukacyjnych, jako część budowy własnego portfolio IT / przygotowania do pracy na stanowisku Junior IT Support.

---

# Prezentacja projektu.


## Konfiguracja kontrolera domeny
<img width="1024" height="768" alt="server-manager1" src="https://github.com/user-attachments/assets/bdfb77a7-4e71-4c9d-be02-f3be49f2cc8f" />



## Struktura domeny Active Directory
<img width="1024" height="768" alt="ad-structure" src="https://github.com/user-attachments/assets/8fedea26-ef19-4c5b-ba07-67b4f43164a0" />
<img width="1024" height="768" alt="ou_users" src="https://github.com/user-attachments/assets/a472605c-7fc1-4ad2-8d77-d59369d261f5" />


## Konfiguracja usługi DNS
<img width="1024" height="768" alt="DNS" src="https://github.com/user-attachments/assets/1dfa26d1-ede0-4592-8009-7c0d3390c2d1" />

## Konfiguracja usługi DHCP
<img width="1024" height="768" alt="DHCP" src="https://github.com/user-attachments/assets/a01e4eb4-93bc-4f00-96b1-78e2583cfb32" />

## Konfiguracja Group Policy (GPO) obejmująca mapowanie dysków sieciowych oraz udostępnianie drukarki.
<img width="1024" height="768" alt="gpo" src="https://github.com/user-attachments/assets/2e23e4fb-e887-41d8-9814-4e1f89ee268c" />
<img width="1024" height="768" alt="gpo1" src="https://github.com/user-attachments/assets/4353dda2-b041-47be-806f-0afb10f50737" />
<img width="1024" height="768" alt="network_drive1" src="https://github.com/user-attachments/assets/df05ae45-e1f1-4f82-98b6-984544fe0d29" />

## Logowanie użytkownika domenowego
<img width="1024" height="768" alt="win11_domain" src="https://github.com/user-attachments/assets/7eaa595d-5fe7-43b1-93e2-e650081d3d2f" />









