# ⚙️ Kyver AnyDesk Manager

<img width="897" height="722" alt="image" src="https://github.com/user-attachments/assets/a962991c-ecc5-43e8-b1b8-97d3a3c9b1b1" />


**Uma solução corporativa projetada exclusivamente para facilitar a instalação, configuração padronizada e manutenção do AnyDesk em ambientes Windows.**

O **Kyver AnyDesk Manager** é um utilitário de infraestrutura portátil desenvolvido para otimizar o fluxo de trabalho de administradores de redes, técnicos e equipes de suporte. Ele centraliza a gestão legítima do AnyDesk, permitindo implantações rápidas, limpas e seguras através de uma interface moderna e minimalista.

> ⚠️ **Aviso:** Este repositório é utilizado apenas para a distribuição oficial da versão compilada (Executável Portátil). O código-fonte deste software é proprietário e fechado. **Este projeto tem finalidade estritamente administrativa e não possui ferramentas para burlar licenciamentos, limites de conexões ou regras de uso impostas pela AnyDesk.**

---

## 🚀 Principais Funcionalidades

### ⚡ Instalação Ágil e Migração
* **Instalação Automatizada:** Realiza o download e a implantação padronizada da versão oficial do AnyDesk em poucos cliques.
* **Preservação de Dados:** Permite formatar a máquina ou reinstalar o software mantendo o ID original da máquina e a lista de favoritos intactos.
* **Desinstalação Limpa:** Remove o software e efetua a limpeza profunda de pastas de cache e registros, garantindo que não haja resíduos ou conflitos.

<img width="898" height="714" alt="image" src="https://github.com/user-attachments/assets/d7f9d387-7e0a-47d7-b39c-72ca952c0477" />


### 🔒 Configuração de Acesso e Políticas
* **Injeção de Senha:** Defina ou altere a senha de acesso não supervisionado rapidamente para homologar o computador na rede.
* **Padronização de Políticas:** Trava configurações críticas via Registro do Windows (Policies), bloqueando atualizações indesejadas pelo usuário final.

### 🛠 Manutenção e Diagnóstico
* **Gestão de Serviço:** Inicie, pare ou reinicie o serviço `AnyDesk` (modo SYSTEM) com um clique.
* **Manutenção de ID:** Utilitário para resetar a identidade do dispositivo em cenários de corrupção de arquivos de configuração.
* **Diagnóstico em Tempo Real:** Monitora status de serviço e versão instalada.

---

## 💻 Especificações Técnicas

O **Kyver AnyDesk Manager** foi construído com foco em performance, portabilidade e compatibilidade, utilizando uma arquitetura de alta eficiência:

* **Linguagem Base:** Desenvolvido em **Python**, garantindo legibilidade, robustez e estabilidade para automação de tarefas.
* **Interface Gráfica:** Utiliza a biblioteca `CustomTkinter`, que proporciona uma experiência visual moderna e profissional, com suporte nativo ao Modo Escuro (Dark Mode).
* **Compilação:** O projeto é compilado via **PyInstaller**, transformando o código em um binário executável (`.exe`) nativo e autônomo. Esta abordagem permite que a ferramenta funcione de forma rápida e portátil, sem a necessidade de instalar Python ou qualquer dependência adicional nas máquinas clientes.
* **Comunicação com Sistema:** Integração direta com APIs nativas do Windows, gerenciamento de registro (`winreg`) e controle de serviços (`sc.exe`), permitindo que a ferramenta gerencie o AnyDesk com privilégios de administrador de forma precisa e eficiente.

---

## 📥 Como Baixar e Usar

Este é um utilitário **Portátil (Portable)**, ou seja, **não precisa ser instalado** no seu computador. Pode ser executado diretamente de uma pasta ou pendrive.

1. Navegue até a seção **[Releases](../../releases)** na barra lateral direita desta página.
2. Baixe o executável mais recente (ex: `Kyver_AnyDesk_Manager.exe`).
3. Dê um duplo clique para abrir. O aplicativo abrirá instantaneamente e só solicitará elevação de privilégios de Administrador (UAC) nos momentos em que precisar aplicar alguma configuração no sistema operacional.

---

## 💻 Requisitos do Sistema
* **Sistema Operacional:** Windows 7, Windows 8, Windows 10 ou Windows 11 (32/64-bits).
* **Dependências:** O software é totalmente autônomo (Standalone). Não exige a instalação do Python ou de bibliotecas adicionais na máquina do cliente.
* **Privilégios:** Requer permissões de Administrador local exclusivamente para ações de serviço (reiniciar/parar) e escrita no registro do Windows.

---

## 🏢 Sobre a Kyver

Fundada por **Pedro Ti**, um grande entusiasta da tecnologia que está sempre em busca de criar soluções práticas e eficientes para problemas de uso geral. A **Kyver** desenvolve ferramentas com foco na experiência do usuário e na eficiência técnica, unindo um design moderno a aplicações diretas que facilitam a rotina.

© 2026 Kyver. Todos os direitos reservados.
