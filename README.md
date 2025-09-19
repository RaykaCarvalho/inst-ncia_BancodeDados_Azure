# instância de Banco de Dados na Azure 
 Processo de configuração de uma instância de Banco de Dados **SQL Server** na plataforma Microsoft Azure. O projeto é parte do bootcamp de Cloud com Inteligência Artificial da Digital Innovation One (DIO) e tem como objetivo principal praticar a criação e configuração de um serviço de PaaS (Platform as a Service) na nuvem.
# Desafio: Configurando uma Instância de Banco de Dados na Azure

### **Descrição do Projeto**

Este repositório documenta o processo de configuração de uma instância de Banco de Dados **SQL Server** na plataforma Microsoft Azure. O projeto é parte do bootcamp de Cloud com Inteligência Artificial da Digital Innovation One (DIO) e tem como objetivo principal praticar a criação e configuração de um serviço de PaaS (Platform as a Service) na nuvem.

O conteúdo foi criado para servir como um guia prático, com o passo a passo completo, desde a criação do recurso no portal do Azure até a conexão com o banco de dados.

---

### **Objetivos do Aprendizado**

* Aplicar os conceitos de cloud em um ambiente prático.
* Compreender o processo de provisionamento de recursos no Azure.
* Documentar um projeto técnico de forma clara e estruturada.
* Utilizar o GitHub como ferramenta para compartilhamento e colaboração.

---

### **Passo a Passo da Configuração do Azure SQL Server**

Siga as instruções abaixo para completar o desafio.

#### **1. Acesso ao Portal do Azure**

1.  Acesse o [Portal do Azure](https://portal.azure.com/).
2.  Na barra de pesquisa superior, digite `SQL Server`.
3.  Selecione a opção **Bancos de Dados SQL** e clique em **+ Criar**.

#### **2. Configuração do Banco de Dados**

Na tela de criação, preencha os campos da guia **Básico**:

* **Grupo de Recursos (Resource Group):**
    * Crie um novo grupo para organizar os recursos do projeto, por exemplo: `rg-desafio-dio`.
* **Detalhes do Banco de Dados:**
    * **Nome do Banco de Dados:** `db-dio-projeto` (ou um nome de sua escolha).
* **Servidor:**
    * Clique em **Criar novo**.
    * **Nome do Servidor:** Escolha um nome único globalmente, como `servidor-dio-projeto`.
    * **Localização:** Selecione a região do Azure mais próxima de você.
    * **Método de Autenticação:** `Autenticação do SQL Server`.
    * Crie um **Nome de usuário administrador do servidor** e uma **Senha**. **Lembre-se dessas credenciais!**
* **Carga de Trabalho:**
    * Em **Ambiente de carga de trabalho**, selecione `Desenvolvimento` para otimizar os custos.
* **Configuração de Computação + Armazenamento:**
    * Clique em **Configurar banco de dados**.
    * Selecione a camada de serviço **Básico** para manter o projeto de baixo custo.

#### **3. Configuração da Rede (Networking)**

1.  Vá para a guia **Rede**.
2.  Em **Regras de firewall**, selecione a opção `Adicionar o seu endereço IPv4 atual`. Isso permitirá que você se conecte ao banco de dados a partir da sua máquina.

#### **4. Revisão e Criação**

1.  Clique em **Revisar + criar**.
2.  Revise todas as configurações para garantir que estão corretas.
3.  Clique em **Criar** para iniciar o provisionamento do seu banco de dados.

#### **5. Conexão com o Banco de Dados**

Após o provisionamento, você pode se conectar usando o **SQL Server Management Studio (SSMS)** ou o **Azure Data Studio**.

1.  No Portal do Azure, vá até a página do recurso do seu banco de dados.
2.  Em **Visão Geral**, copie o **Nome do servidor**.
3.  Abra o **SSMS**.
4.  Clique em **Conectar > Mecanismo de Banco de Dados**.
5.  Cole o nome do servidor.
6.  Em **Autenticação**, selecione `Autenticação do SQL Server`.
7.  Insira o nome de usuário e a senha que você definiu na **etapa 2**.
8.  Clique em **Conectar**.

---

### Projeto para DIO.me
Documentado passo a passo do processo.
Documentado por Rayka Carvalho


