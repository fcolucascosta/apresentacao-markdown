
# 🌐 Resumo de Redes de Computadores

Olá! Este repositório contém um resumo dos principais tópicos estudados em Redes de Computadores, abordando desde os modelos teóricos (OSI/TCP-IP) até os dispositivos e protocolos essenciais.

---

## 1. Modelos de Referência (A Fundação)

Os modelos de referência definem como os dados devem viajar de um ponto a outro na rede, dividindo o processo em etapas lógicas.

### 🔗 Modelo OSI (Open Systems Interconnection)

| Camada | Função Principal | Exemplos |
| :--- | :--- | :--- |
| **7. Aplicação** | Interface com o usuário. | HTTP, SMTP, FTP |
| **6. Apresentação** | Formato e criptografia de dados. | ASCII, JPEG, TLS/SSL |
| **5. Sessão** | Gerenciamento de conexões (início/fim). | NetBIOS, RPC |
| **4. Transporte** | Controle de fluxo e erro, segmentação. | **TCP** (confiável), **UDP** (não confiável) |
| **3. Rede** | Endereçamento lógico e Roteamento. | **IP** (Internet Protocol) |
| **2. Enlace** | Endereçamento físico (MAC) e controle de acesso ao meio. | Ethernet, Wi-Fi |
| **1. Física** | Transmissão de bits em meio físico. | Cabos, Rádio, Fibra Ótica |

### 🧠 Modelo TCP/IP (O Modelo Prático)

Este é o modelo usado na Internet e é uma versão consolidada do OSI.

* **Camada de Aplicação:** (OSI 5, 6, 7) - HTTP, DNS.
* **Camada de Transporte:** (OSI 4) - TCP e UDP.
* **Camada de Internet:** (OSI 3) - O coração do roteamento (IP).
* **Camada de Acesso à Rede/Link:** (OSI 1, 2) - Interface física e lógica.

---

## 2. Endereçamento e Roteamento

### 📍 Endereçamento IP

O endereço IP é a identidade lógica de um dispositivo na rede.

* **IPv4:** 32 bits, representado em formato decimal pontuado (Ex: `192.168.1.1`).
* **Máscara de Sub-rede:** Define qual parte do endereço é a rede e qual é o host. Essencial para o cálculo de *Subnetting*.

### 🗺️ Roteamento

* **Roteador (Router):** Dispositivo da **Camada 3 (Rede)**. Sua principal função é conectar redes diferentes (rotear pacotes entre *subnets*).
* **Protocolos de Roteamento:** Algoritmos usados pelos roteadores para encontrar o melhor caminho. Ex: OSPF, BGP.

---

## 3. Principais Protocolos (Camada de Aplicação)

| Protocolo | Porta Padrão | Função |
| :--- | :--- | :--- |
| **HTTP/HTTPS** | 80 / 443 | Transferência de páginas Web. |
| **DNS** | 53 (UDP/TCP) | Traduz nomes de domínio (Ex: google.com) para endereços IP. |
| **FTP** | 20, 21 | Transferência de arquivos. |
| **DHCP** | 67, 68 | Distribuição dinâmica de endereços IP aos clientes. |

---

## 4. Dispositivos de Rede

* **Switch:** Opera na **Camada 2 (Enlace)**. Conecta dispositivos na mesma rede local (LAN). Toma decisões baseadas no **Endereço MAC**.
* **Hub:** Dispositivo obsoleto da **Camada 1 (Física)**. Apenas repete o sinal para todas as portas, criando grande colisão.
* **Firewall:** Dispositivo de segurança que controla o tráfego de entrada e saída com base em regras predefinidas (geralmente filtrando por endereços IP e portas).

---
