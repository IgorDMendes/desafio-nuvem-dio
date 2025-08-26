# 📘 Desafio de Projeto - Configuração de Banco de Dados no Azure

Este repositório foi criado como parte do desafio proposto no curso da DIO sobre **Microsoft Azure**.  
Aqui estão reunidos **resumos, anotações e dicas** que servem como material de apoio para estudos futuros.

---

## 🚀 Objetivos de Aprendizagem

- Aplicar na prática os conceitos aprendidos sobre nuvem.
- Entender os diferentes **modelos de serviço em nuvem** (IaaS, PaaS, SaaS).
- Compreender o **modelo de responsabilidade compartilhada**.
- Criar e configurar uma **instância de banco de dados no Azure**.
- Documentar o processo e compartilhar conhecimento.

---

## ☁️ Modelos de Serviço em Nuvem

### 🔹 IaaS (Infrastructure as a Service)
- Fornece infraestrutura básica: **máquinas virtuais, redes, armazenamento**.
- Usuário gerencia sistema operacional, aplicativos e dados.
- Exemplo no Azure: **Máquinas Virtuais (VMs)**.
- 📌 Caso de uso: quando preciso de controle total do ambiente (SO, rede, apps).

### 🔹 PaaS (Platform as a Service)
- Fornece **plataforma pronta** para desenvolver, hospedar e escalar aplicações.
- Usuário gerencia apenas os aplicativos e dados; provedor cuida do resto.
- Exemplo no Azure: **Azure App Service, Azure SQL Database**.
- 📌 Caso de uso: ideal para desenvolvedores que querem focar no código sem se preocupar com infraestrutura.

### 🔹 SaaS (Software as a Service)
- Serviço completo entregue ao usuário final via internet.
- Usuário só consome o software, sem precisar instalar nem gerenciar servidores.
- Exemplo: **Microsoft 365, Teams, OneDrive**.
- 📌 Caso de uso: quando quero apenas usar a aplicação pronta (ex: e-mail, armazenamento).

---

## 🔒 Modelo de Responsabilidade Compartilhada

- **Provedor (Azure)**: cuida da infraestrutura física, segurança do datacenter, hardware, rede e serviços principais.  
- **Cliente (nós)**: responsável por **configurações, identidades, dados e acesso**.  
- A responsabilidade varia conforme o modelo:
  - Em **IaaS** → maior responsabilidade do cliente.  
  - Em **PaaS** → equilíbrio entre cliente e provedor.  
  - Em **SaaS** → maior parte sob responsabilidade do provedor.  

![Comparação entre as responsabilidades](https://i.imgur.com/nYcKnLM_d.webp?maxwidth=760&fidelity=grand)

---

## 🛠️ Passo a Passo (Resumo do Desafio)

1. Acessar o **portal do Azure**.
2. Criar uma **instância de Banco de Dados SQL**.
3. Definir parâmetros (nome, login, senha, região, recursos).
4. Testar a conexão ao banco de dados.
5. Documentar todo o processo

---

## 📚 Recursos Úteis

- [Início Rápido: criar Instância de SQL no Azure](https://learn.microsoft.com/pt-br/azure/azure-sql/database/single-database-create-quickstart)
- [Modelos de Nuvem - Microsoft Docs](https://learn.microsoft.com/pt-br/azure/architecture/cloud-adoption/getting-started/azure-setup)
- [Responsabilidade Compartilhada - Azure Security](https://learn.microsoft.com/pt-br/azure/security/fundamentals/shared-responsibility)

---

✍️ Autor: *Igor Dotalli*  
📅 Data: *26/Agosto/2025*

