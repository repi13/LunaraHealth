# Lunara — Arquitetura do Sistema

**Versão:** 0.3

**Status:** Em desenvolvimento — arquitetura planejada

## 1. Objetivo

Este documento define a arquitetura técnica planejada para o Lunara, uma aplicação desktop local destinada ao uso em computadores Windows.

A arquitetura deverá permitir o funcionamento dos módulos de Gestão de Equipes CNES e Conferência de Faturamento, com armazenamento local, segurança, processamento de documentos e possibilidade de utilização sem conexão permanente com a internet.

As tecnologias e integrações descritas representam a estrutura planejada para o desenvolvimento do sistema. Os ajustes necessários serão realizados durante a implementação, conforme os testes e as necessidades identificadas.

## 2. Diretrizes da arquitetura

A arquitetura deverá respeitar os seguintes princípios:

- Aplicação desktop para Windows.
- Execução local, sem servidor central.
- Funcionamento sem conexão permanente com a internet.
- Banco de dados independente em cada computador.
- Ausência de sincronização automática entre computadores.
- Instalação convencional por meio de instalador `.exe`.
- Dependências necessárias incluídas ou disponibilizadas pelo instalador.
- Separação entre interface, regras de negócio, armazenamento e processamento documental.
- Segurança e privacidade desde o início do desenvolvimento.
- Facilidade de manutenção e evolução dos módulos.

## 3. Visão geral da arquitetura

A solução será organizada em quatro componentes principais:

1. Aplicação desktop e interface.
2. Back-end e regras de negócio.
3. Banco de dados local.
4. Serviço de processamento documental.

### 3.1. Fluxo de comunicação

A estrutura planejada é:

```text
             LUNARA — WINDOWS
                    |
                    v
             TAURI (DESKTOP)
                    |
                    v
          REACT + TYPESCRIPT
               INTERFACE
                    |
                    v
            BACK-END LOCAL
            JAVA + SPRING
                    |
          +---------+---------+
          |                   |
          v                   v
     SQLITE + FLYWAY     PROCESSAMENTO
                           PYTHON
                             |
                +------------+------------+
                |            |            |
                v            v            v
             PLANILHAS      PDFs       IMAGENS
```

Os componentes serão executados no próprio computador. A comunicação entre eles não deverá depender de um servidor externo.

## 4. Aplicação desktop e interface

### 4.1. Tauri

O Tauri será responsável pela estrutura desktop da aplicação.

Principais responsabilidades:

- Disponibilizar a aplicação como programa Windows.
- Abrir e controlar a janela principal.
- Integrar a interface React ao ambiente desktop.
- Gerenciar a inicialização e o encerramento dos processos auxiliares.
- Permitir o acesso controlado a recursos locais, como arquivos e diretórios.
- Participar do empacotamento e da distribuição da aplicação.

O Tauri será utilizado como estrutura da aplicação desktop, não como substituto das regras de negócio do back-end.

O back-end Java e o processamento Python serão integrados à aplicação como componentes auxiliares locais, com inicialização e encerramento controlados.

### 4.2. React, TypeScript, Vite e Tailwind CSS

Essas tecnologias serão utilizadas na construção da interface.

Responsabilidades:

- Apresentar as telas e funcionalidades dos módulos.
- Permitir navegação entre CNES e Faturamento.
- Apresentar dados, resultados, pendências e divergências.
- Disponibilizar formulários e configurações.
- Comunicar as solicitações ao back-end.
- Aplicar o padrão visual definido no Figma.

A interface não deverá acessar diretamente o banco de dados nem implementar regras de negócio críticas.

## 5. Back-end e regras de negócio

### 5.1. Java 21 e Spring Boot

O Java com Spring Boot será responsável pelo processamento principal do sistema.

Principais responsabilidades:

- Implementar as regras de negócio.
- Controlar autenticação e permissões.
- Gerenciar os módulos CNES e Faturamento.
- Validar informações importadas.
- Coordenar operações no banco de dados.
- Gerenciar histórico e auditoria.
- Controlar configurações e regras dos prestadores.
- Validar e aplicar atualizações de regras normativas.
- Gerenciar backups e restaurações.

### 5.2. Spring Security

Será utilizado para implementar os mecanismos de segurança do back-end.

Deverá contemplar:

- Autenticação dos usuários.
- Controle de acesso por perfil.
- Proteção das operações administrativas.
- Proteção contra tentativas repetidas de autenticação.
- Encerramento seguro das sessões.
- Validação de permissões diretamente no back-end.

As contas serão provisionadas durante a configuração do sistema, sem credenciais fixas no código-fonte.

### 5.3. Comunicação entre interface e back-end

A comunicação ocorrerá localmente no próprio computador.

A proposta é utilizar uma API HTTP disponibilizada pelo Spring Boot, acessível pela interface local.

A implementação deverá garantir:

- Serviço vinculado exclusivamente ao endereço local.
- Proteção e autenticação das requisições.
- Controle de origem das solicitações.
- Proteção contra acessos indevidos provenientes de páginas ou aplicações externas.
- Ausência de exposição do serviço à rede externa.
- Inicialização e encerramento controlados pelo aplicativo desktop.

A utilização de CORS, isoladamente, não será considerada mecanismo suficiente de segurança.

A porta de comunicação, o mecanismo de autenticação entre os componentes e as proteções adicionais serão definidos durante a implementação.

## 6. Banco de dados

### 6.1. SQLite

O SQLite será utilizado como banco de dados principal.

Características esperadas:

- Armazenamento em arquivo local.
- Não exige servidor de banco de dados separado.
- Funciona sem conexão com a internet.
- Mantém os dados independentes em cada computador.
- Permite armazenamento de informações dos dois módulos.

Cada instalação terá sua própria base de dados.

O acesso ao banco será centralizado no back-end Java, evitando acesso direto pela interface.

### 6.2. Flyway

O Flyway será responsável pelo controle das alterações estruturais do banco.

As migrações deverão:

- Ser versionadas junto ao código-fonte.
- Registrar alterações na estrutura do banco.
- Permitir evolução controlada da aplicação.
- Evitar alterações manuais e desorganizadas na estrutura de dados.

O Flyway será utilizado para organizar as migrações do SQLite. A configuração com a versão escolhida do Spring Boot e do driver SQLite será realizada durante a implementação.

Também deverão ser considerados os limites de