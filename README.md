# CloakRDP

**Privacy-Focused Windows RDP Infrastructure**

CloakRDP provides Windows RDP virtual machines with
private VPN-based access and private IP connectivity.

> Private VPN → Private IP → Windows RDP

---

## 🇬🇧 English

### What is CloakRDP?

CloakRDP is a privacy-focused Windows RDP infrastructure
designed for organizations that need to separate their
employees' physical devices from their remote Windows
working environment.

Unlike a conventional public RDP/VDS setup, CloakRDP is
designed around private network access.

### Private RDP Access

Traditional RDP:

Employee Device
→ Internet
→ Public IP
→ RDP Server

CloakRDP:

Employee Device
→ CloakRDP VPN
→ Private IP
→ Windows RDP

The Windows RDP environment is not presented as a
conventional public RDP endpoint.

### Network Architecture

```text
Employee Device
       │
       ▼
CloakRDP VPN
       │
       ▼
Private IP
       │
       ▼
Windows RDP
       │
       ▼
VPN Egress
       │
       ▼
Internet
```

This architecture provides a separation between the
employee's physical device and the remote Windows
environment while using private network access for RDP
connectivity.

### Privacy-Focused Account Model

CloakRDP is designed with a privacy-focused registration
model.

The current service model does not require:

- KYC
- Customer name
- Phone verification
- Email address

Cryptocurrency payments are supported.

### Windows RDP Infrastructure

CloakRDP provisions Windows virtual machines and manages
the infrastructure lifecycle through its Core and Agent
architecture.

The platform includes:

- Windows virtual machines
- Private network allocation
- WireGuard VPN access
- RDP connectivity
- Automated provisioning
- Infrastructure orchestration
- Customer credential delivery

### Core & Agent Architecture

CloakRDP separates application orchestration from
node-level infrastructure execution.

```text
Customer / Admin
       │
       ▼
CloakRDP Core
       │
       │ HMAC-authenticated HTTPS
       ▼
CloakRDP Agent
       │
       ├── Compute
       ├── Network / DHCP
       ├── WireGuard
       ├── Firewall
       └── Windows provisioning
```

CloakRDP Core is responsible for commerce, customer
accounts, infrastructure inventory, provisioning
orchestration and delivery.

CloakRDP Agent performs authenticated infrastructure
operations on individual nodes.

### Who is CloakRDP for?

CloakRDP is designed for organizations that need:

- Remote Windows environments
- Private RDP access
- VPN-based remote desktop connectivity
- Separation between employee devices and remote
  Windows environments
- Privacy-focused infrastructure
- Controlled Windows workspace access

### 3-Day Test Environment

Organizations interested in evaluating the infrastructure
can request a 3-day test Windows RDP environment, subject
to available capacity.

### Learn More

Website: https://cloakrdp.com
Telegram: @cloakrdphq
Email: sales@cloakrdp.com

---

# 🇹🇷 Türkçe

## CloakRDP Nedir?

CloakRDP, çalışanların fiziksel cihazları ile uzaktaki
Windows çalışma ortamını birbirinden ayırmak isteyen
kurumlar için geliştirilmiş, gizlilik odaklı Windows RDP
altyapısıdır.

Geleneksel public RDP/VDS modelinden farklı olarak
erişim özel VPN katmanı ve private IP üzerinden
gerçekleştirilir.

### Private RDP Erişimi

Geleneksel RDP:

Çalışan Cihazı
→ İnternet
→ Public IP
→ RDP Sunucusu

CloakRDP:

Çalışan Cihazı
→ CloakRDP VPN
→ Private IP
→ Windows RDP

Windows RDP ortamı geleneksel bir public RDP endpoint'i
olarak sunulmaz.

### Ağ Mimarisi

```text
Çalışan Cihazı
       │
       ▼
CloakRDP VPN
       │
       ▼
Private IP
       │
       ▼
Windows RDP
       │
       ▼
VPN Çıkışı
       │
       ▼
İnternet
```

Bu yapı, çalışanın fiziksel cihazı ile uzaktaki Windows
ortamı arasında ayrım oluştururken RDP erişiminde private
network yaklaşımını kullanır.

### Gizlilik Odaklı Kayıt Modeli

CloakRDP'nin mevcut hizmet modelinde kayıt sırasında:

- KYC
- İsim
- Telefon doğrulaması
- E-posta adresi

zorunlu değildir.

Ödemelerde kripto para desteklenmektedir.

### Windows RDP Altyapısı

CloakRDP Windows sanal makinelerini otomatik provisioning
ve altyapı orkestrasyonu ile hazırlar.

Platform:

- Windows sanal makineleri
- Private network
- WireGuard VPN erişimi
- RDP bağlantısı
- Otomatik provisioning
- Altyapı orkestrasyonu
- Müşteri erişim bilgilerinin teslimi

gibi bileşenleri bir araya getirir.

### Core & Agent Mimarisi

CloakRDP, uygulama yönetimi ile node seviyesindeki
altyapı işlemlerini birbirinden ayırır.

```text
Müşteri / Yönetici
       │
       ▼
CloakRDP Core
       │
       │ HMAC doğrulamalı HTTPS
       ▼
CloakRDP Agent
       │
       ├── Compute
       ├── Network / DHCP
       ├── WireGuard
       ├── Firewall
       └── Windows provisioning
```

Core; müşteri hesapları, siparişler, ödemeler, altyapı
envanteri, provisioning orkestrasyonu ve teslimat
süreçlerini yönetir.

Agent ise node üzerindeki altyapı işlemlerini kontrollü
ve kimlik doğrulamalı şekilde gerçekleştirir.

### Kimler İçin?

CloakRDP özellikle:

- Uzaktan Windows ortamına ihtiyaç duyan
- Private RDP erişimi isteyen
- VPN üzerinden RDP kullanmak isteyen
- Çalışan cihazı ile Windows ortamını ayırmak isteyen
- Gizlilik odaklı altyapı arayan
- Kontrollü uzak Windows erişimine ihtiyaç duyan

kurumlar için tasarlanmıştır.

### 3 Günlük Test

Altyapıyı satın almadan önce değerlendirmek isteyen
kurumlara, mevcut kapasiteye bağlı olarak 3 günlük test
Windows RDP ortamı sağlanabilir.

### İletişim

Website: https://cloakrdp.com
Telegram: @cloakrdphq
Email: sales@cloakrdp.com
