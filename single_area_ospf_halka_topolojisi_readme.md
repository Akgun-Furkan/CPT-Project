# 🌐 Single-Area OSPF Dinamik Yönlendirme ve Halka Omurga Failover Simülasyonu

Bu proje, **Cisco Packet Tracer (CPT)** ortamında 4 router'ın **halka (ring)** topolojisi ile birbirine bağlandığı bir kurumsal omurgada **Tek Alanlı (Single-Area) OSPF** dinamik yönlendirme protokolünün yapılandırılmasını, komşuluk ilişkilerini ve herhangi bir ana hat kesintisinde otomatik yol yedekliliğini (**failover**) simüle eder.

---

## 🎯 Proje Hedefleri ve Öğrenilecekler

* **OSPF (Open Shortest Path First):** Link-State tabanlı dinamik yönlendirme protokolünün çalışma mantığını kavramak.
* **Process ID ve Router ID:** Yerel süreç kimliği (`router ospf 1`) ile benzersiz yönlendirici kimliklerinin (`1.1.1.1` – `4.4.4.4`) rolünü öğrenmek.
* **Wildcard Mask Kullanımı:** `/24` (`0.0.0.255`) ve `/30` (`0.0.0.3`) alt ağları için OSPF `network` tanımlarını doğru yapmak.
* **Dinamik Failover ve Yakınsama (Convergence):** Halka üzerindeki bir seri hat kesildiğinde OSPF'in SPF (Dijkstra) algoritmasıyla alternatif ve en kısa yolu otomatik seçmesini `tracert` ve **Simulation Mode** ile doğrulamak.

---

## 🛠️ Topoloji ve Donanım Listesi

* **4 adet Router:** Cisco 2911 (`R1` – `R4`, her birinde **HWIC-2T** seri modülü takılı)
* **4 adet Switch:** Cisco 2960 (`Sw1` – `Sw4`, varsayılan VLAN 1 — ek switch yapılandırması gerekmez)
* **4 adet PC:** Her router'ın LAN ağında 1'er adet istemci (`PC1` – `PC4`)
* **Kablolama:**
  * **4 adet Serial DCE/DTE Kablo** (Router'lar arası halka bağlantısı)
  * **8 adet Copper Straight-Through (Düz) Kablo** (PC–Switch ve Switch–Router bağlantıları)

---

## 📊 IP Adresleme ve Topoloji Tablosu

Tüm yönlendiriciler **Area 0 (Backbone Area)** içerisinde yer alır. Router'lar arası bağlantılarda verimli IP kullanımı için `/30` (`255.255.255.252`) nokta-nokta (point-to-point) alt ağları kullanılmıştır.

| Cihaz | Router ID | LAN Ağı (`Gi0/0`) | Seri Bağlantı 1 (`Se0/0/0`) | Seri Bağlantı 2 (`Se0/0/1`) | Bağlı PC & IP |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1 (Merkez)** | `1.1.1.1` | `192.168.1.1/24` | `10.0.12.1/30` (DCE → `R2`) | `10.0.14.2/30` (DTE → `R4`) | `PC1`: `192.168.1.10/24` |
| **R2 (Doğu)** | `2.2.2.2` | `192.168.2.1/24` | `10.0.12.2/30` (DTE → `R1`) | `10.0.23.1/30` (DCE → `R3`) | `PC2`: `192.168.2.10/24` |
| **R3 (Güney)** | `3.3.3.3` | `192.168.3.1/24` | `10.0.23.2/30` (DTE → `R2`) | `10.0.34.1/30` (DCE → `R4`) | `PC3`: `192.168.3.10/24` |
| **R4 (Batı)** | `4.4.4.4` | `192.168.4.1/24` | `10.0.34.2/30` (DTE → `R3`) | `10.0.14.1/30` (DCE → `R1`) | `PC4`: `192.168.4.10/24` |

> **Not:** Tüm PC'lerin Default Gateway adresi, kendi bağlı oldukları router'ın `Gi0/0` IP adresidir (`192.168.x.1`).

---

## ⚙️ Router CLI Konfigürasyonları

### R1 (Merkez)
```text
enable
configure terminal
hostname R1
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit
interface Serial0/0/0
 ip address 10.0.12.1 255.255.255.252
 clock rate 64000
 no shutdown
exit
interface Serial0/0/1
 ip address 10.0.14.2 255.255.255.252
 no shutdown
exit
router ospf 1
 router-id 1.1.1.1
 network 192.168.1.0 0.0.0.255 area 0
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.14.0 0.0.0.3 area 0
end
write memory
```

### R2 (Doğu)
```text
enable
configure terminal
hostname R2
interface GigabitEthernet0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown
exit
interface Serial0/0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
exit
interface Serial0/0/1
 ip address 10.0.23.1 255.255.255.252
 clock rate 64000
 no shutdown
exit
router ospf 1
 router-id 2.2.2.2
 network 192.168.2.0 0.0.0.255 area 0
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
end
write memory
```

### R3 (Güney)
```text
enable
configure terminal
hostname R3
interface GigabitEthernet0/0
 ip address 192.168.3.1 255.255.255.0
 no shutdown
exit
interface Serial0/0/0
 ip address 10.0.23.2 255.255.255.252
 no shutdown
exit
interface Serial0/0/1
 ip address 10.0.34.1 255.255.255.252
 clock rate 64000
 no shutdown
exit
router ospf 1
 router-id 3.3.3.3
 network 192.168.3.0 0.0.0.255 area 0
 network 10.0.23.0 0.0.0.3 area 0
 network 10.0.34.0 0.0.0.3 area 0
end
write memory
```

### R4 (Batı)
```text
enable
configure terminal
hostname R4
interface GigabitEthernet0/0
 ip address 192.168.4.1 255.255.255.0
 no shutdown
exit
interface Serial0/0/0
 ip address 10.0.34.2 255.255.255.252
 no shutdown
exit
interface Serial0/0/1
 ip address 10.0.14.1 255.255.255.252
 clock rate 64000
 no shutdown
exit
router ospf 1
 router-id 4.4.4.4
 network 192.168.4.0 0.0.0.255 area 0
 network 10.0.34.0 0.0.0.3 area 0
 network 10.0.14.0 0.0.0.3 area 0
end
write memory
```

---

## ✅ Doğrulama ve Test Adımları

1. **OSPF Komşuluk Kontrolü:**
   Her router'da aşağıdaki komutu çalıştırarak her iki komşunun da `FULL` durumda olduğunu doğrulayın:
   ```text
   show ip ospf neighbor
   ```

2. **Yönlendirme Tablosu Kontrolü:**
   Diğer router'ların LAN ağlarının başında **`O`** (OSPF) etiketi ile göründüğünü teyit edin:
   ```text
   show ip route
   ```

3. **Normal Çalışma (`tracert`) Testi:**
   `PC1` komut satırından `PC3` adresine izleme başlatın:
   ```text
   tracert 192.168.3.10
   ```
   *(Varsayılan olarak `R1 -> R2 -> R3` veya eşit maliyetli alternatif yol üzerinden hedefe ulaşır.)*

4. **Failover (Hat Kesintisi) Simülasyonu:**
   `R1` üzerinde `R1–R2` bağlantısını kapatın:
   ```text
   configure terminal
   interface Serial0/0/0
    shutdown
   end
   ```
   Birkaç saniye (OSPF yakınsaması) bekledikten sonra `PC1` üzerinden tekrar `tracert 192.168.3.10` komutunu çalıştırın. Trafiğin otomatik olarak **`R1 -> R4 -> R3`** yedek hattına yönlendirildiğini gözlemleyin.

---

## 🛠️ Sorun Giderme (Troubleshooting) İpuçları

* **Tek yönlü ping / dönüş paketi düşmesi:** Hedef PC'nin Default Gateway adresini ve dönüş yolundaki router'larda `show ip route` çıktısında hedef ağın **`O`** ile görünüp görünmediğini kontrol edin.
* **Yanlış `network` satırını silme:**
  ```text
  configure terminal
  router ospf 1
   no network <yanlis_ip> <wildcard> area 0
  end
  ```
* **Arayüz ve OSPF özeti:** `show ip interface brief` ile portların `up/up` olduğunu, `show ip ospf interface brief` ile arayüzlerin `Area 0` altında aktif olduğunu doğrulayın.