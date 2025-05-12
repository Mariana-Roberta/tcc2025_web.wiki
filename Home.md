

# Plano de Gerenciamento de Configuração  
**Projeto:** Sistema de Otimização de Carga  
**Versão:** 1.0  
**Data:** 08/05/2025  
**Responsável:** Equipe de Desenvolvimento


---


## Sumário

1. [Introdução](#1-introdução)  
2. [Itens de Configuração](#2-itens-de-configuração)  
3. [Ferramentas de Apoio](#3-ferramentas-de-apoio)  
4. [Organização do Repositório de Código](#4-organização-do-repositório-de-código)  
   - [4.1 Política de Commits](#41-política-de-commits)  
   - [4.2 Política de Branches](#42-política-de-branches)  
   - [4.3 Integração de Código](#43-integração-de-código)  
5. [Gerenciamento da Documentação](#5-gerenciamento-da-documentação)  
   - [5.1 Versionamento de Documentos](#51-versionamento-de-documentos)  
6. [Monitoramento e Responsabilidades](#6-monitoramento-e-responsabilidades)  
7. [Referências](#7-referências)


---



## 1. Introdução  
Este documento tem como objetivo estabelecer diretrizes para o controle e gerenciamento de configuração do projeto *Sistema de Otimização de Carga*. Busca-se garantir organização, rastreabilidade e consistência nos artefatos produzidos ao longo do desenvolvimento, promovendo a colaboração eficaz entre os membros da equipe.


---


## 2. Itens de Configuração  
Serão considerados itens de configuração:


- **Código-fonte:** arquivos referentes à implementação (backend e frontend).  
- **Documentação:** atas, especificações, manuais e relatórios.  
- **Arquivos auxiliares:** configurações e scripts.


---


## 3. Ferramentas de Apoio  


| Ferramenta       | Finalidade                                     |
|------------------|------------------------------------------------|
| Git + GitHub     | Controle de versão e colaboração               |
| Google Drive     | Armazenamento e edição de documentos           |


---


## 4. Organização do Repositório de Código  


### 4.1. Política de Commits  
- Mensagens **claras e objetivas**, em **português**.  
- Iniciar com **verbo no infinitivo**.  
- Exemplo:  
  ```bash
  git commit -m "Adicionar validação no formulário de cadastro"
  ```


### 4.2. Política de Branches  
- `main`: versão estável.  
- Branches específicas devem seguir padrão:  


  - `nome-do-desenvolvedor`  


### 4.3. Integração de Código  
1. Criar branch específica.  
2. Realizar commits com boas práticas.  
3. Abrir um *Pull Request* para `nome-do-desenvolvedor`.  
4. Outro membro revisa e aprova o PR antes do merge.


---


## 5. Gerenciamento da Documentação  
A documentação estará organizada no Google Drive do projeto, por pastas.


### 5.1. Versionamento de Documentos  
- Nome dos arquivos com versão no padrão `vX.Y`.  
  - Correções pequenas → incrementar **Y**.  
  - Conteúdo novo ou mudanças grandes → incrementar **X**.  
- Exemplo:  
  - `especificacao-funcional-v1.2.docx`  
  - `manual-do-usuario-v2.0.docx`


---


## 6. Monitoramento e Responsabilidades  
Todos os membros são responsáveis por seguir este plano.  
Um membro poderá ser designado para revisar *Pull Requests* e verificar a conformidade dos artefatos.


---


## 7. Referências  
- [Documentação do GitHub](https://docs.github.com/pt)
