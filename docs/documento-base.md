# Lunara — Documento Base

**Versão:** 0.3

**Status:** Em desenvolvimento

**Natureza:** Projeto pessoal e educacional

## 1. Objetivo

Desenvolver o Lunara, uma aplicação desktop para auxiliar em atividades administrativas da saúde, automatizando processos de gestão de equipes CNES e conferência de faturamento de prestadores.

O projeto busca aplicar boas práticas de engenharia de software, segurança da informação, organização de dados e qualidade de código.

## 2. Escopo

### Módulo 1 — Gestão de Equipes CNES

- Importação de relatórios RTF exportados do CNES e planilhas XLSX.
- Identificação de estabelecimentos e equipes.
- Comparação entre competências.
- Identificação de equipes novas, alteradas ou ausentes.
- Consulta de profissionais, CBOs e cargas horárias.
- Verificação da composição das equipes conforme regras aplicáveis.
- Classificação administrativa das equipes.
- Identificação e acompanhamento de pendências.
- Revisão e confirmação de alterações antes da atualização da base interna.
- Exportação de planilhas com estrutura compatível com o modelo utilizado pelo setor.

### Módulo 2 — Conferência de Faturamento

- Importação de planilhas e documentos de faturamento.
- Leitura de faturas, relatórios e justificativas digitalizadas.
- Identificação e associação de registros de pacientes.
- Agrupamento de procedimentos por paciente.
- Comparação entre procedimentos e valores apresentados nos documentos.
- Identificação de procedimentos ausentes, excedentes ou divergentes.
- Revisão manual de correspondências duvidosas.
- Configuração de regras de conferência por prestador.
- Geração de relatórios com os resultados da conferência.

## 3. Limites do sistema

- Não realizar alterações diretamente nos sistemas oficiais.
- Não importar listas de exoneração para determinar a composição das equipes.
- Não substituir a análise e a decisão administrativa humana.
- Não presumir perda de financiamento exclusivamente pela classificação administrativa de uma equipe.
- Não considerar regras ainda não validadas como exigências normativas definitivas.
- Não realizar alterações automáticas nos dados internos sem possibilidade de revisão quando o processo exigir confirmação.
- Não utilizar dados pessoais reais em testes e demonstrações.

## 4. Funcionamento geral

O Lunara será uma aplicação desktop executada localmente em computadores Windows.

Cada computador terá sua própria instalação e base de dados, sem edição simultânea ou sincronização automática entre máquinas na primeira versão.

O funcionamento não dependerá de conexão permanente com a internet. As atualizações do sistema e a transferência de backups poderão exigir conexão.

O aplicativo deverá ser iniciado por um atalho convencional do Windows, sem exigir que os usuários iniciem manualmente servidores, bancos de dados ou terminais.

## 5. Fluxo operacional

### Gestão de Equipes CNES

1. Importar o relatório ou a planilha da competência.
2. Extrair e identificar os registros.
3. Comparar as informações com a base interna e competências anteriores.
4. Identificar equipes novas, alterações e ausências.
5. Aplicar as regras de validação disponíveis.
6. Apresentar resultados, diferenças e pendências.
7. Permitir revisão e confirmação das alterações.
8. Atualizar a base interna.
9. Exportar a planilha atualizada.

### Conferência de Faturamento

1. Importar os documentos do prestador.
2. Extrair informações das planilhas, faturas e justificativas.
3. Identificar pacientes e procedimentos.
4. Agrupar os registros correspondentes.
5. Aplicar as regras configuradas para o prestador.
6. Identificar divergências e correspondências duvidosas.
7. Permitir revisão manual.
8. Gerar o resultado da conferência.

## 6. Regras gerais

As regras administrativas e normativas da gestão CNES deverão ser avaliadas separadamente.

Classificações administrativas internas:

- Completa.
- Mínima.
- Incompleta.
- Inativa.
- A confirmar.

Na exportação administrativa, equipes classificadas como Mínimas ou Incompletas serão apresentadas como Mínimas, conforme o padrão utilizado pelo setor.

Licenças e afastamentos sem desligamento não deverão reduzir a carga horária administrativa.

CNES e INE serão utilizados na identificação de estabelecimentos e equipes.

A identificação de profissionais deverá considerar os identificadores disponíveis e possíveis ambiguidades.

A carga horária cadastrada para um estabelecimento não deverá ser presumida como exclusiva de uma equipe.

As regras específicas dos módulos serão detalhadas em `regras-de-negocio.md`.

## 7. Dados e armazenamento

O armazenamento principal será realizado localmente, utilizando SQLite.

As alterações estruturais do banco de dados serão controladas por migrações versionadas com Flyway.

O sistema deverá manter histórico das informações relevantes para comparação entre competências e rastreabilidade das alterações.

A retenção de dados e os mecanismos de backup deverão considerar a necessidade operacional, a integridade das informações e as políticas institucionais aplicáveis.

Os backups destinados à transferência entre computadores deverão ser protegidos por criptografia e transferidos manualmente, sem utilizar serviços de armazenamento em nuvem como banco de dados ou mecanismo de sincronização em tempo real.

## 8. Segurança e perfis de acesso

O sistema deverá possuir autenticação individual e controle de acesso por perfil.

Perfis previstos:

| Perfil | Acesso |
| --- | --- |
| Administrador | Acesso aos módulos e configurações administrativas. |
| Faturamento | Acesso ao módulo de conferência de faturamento. |

As permissões deverão ser verificadas no back-end.

As senhas deverão ser armazenadas utilizando mecanismos seguros de hash, sem credenciais fixas no código-fonte.

O sistema deverá registrar operações relevantes para auditoria e proteger informações pessoais e documentos importados.

Não haverá cadastro público de usuários.

## 9. Tecnologias definidas

### Aplicação desktop e interface

- Tauri.
- React.
- TypeScript.
- Vite.
- Tailwind CSS.

### Back-end

- Java 21.
- Spring Boot.
- Spring Security.
- Maven.

### Banco de dados

- SQLite.
- Flyway.

### Processamento de documentos

- Python.
- Pandas.
- OpenPyXL.
- PyMuPDF.
- OpenCV.
- Tesseract.
- RapidFuzz.

### Testes e qualidade

- JUnit.
- Mockito.
- JaCoCo.
- SonarCloud.
- GitHub Actions.

### Ferramentas de desenvolvimento

- Git e GitHub.
- IntelliJ IDEA.
- Visual Studio Code.
- PowerShell.
- Figma.

A integração e o empacotamento dos componentes serão validados durante a implementação.

## 10. Metodologia de desenvolvimento

- Documentação versionada no repositório.
- Organização das atividades por GitHub Issues.
- Commits seguindo Conventional Commits.
- Desenvolvimento em branches por funcionalidade.
- Pull Requests para integração das alterações.
- Proteção da branch principal.
- Integração contínua com GitHub Actions.
- Testes automatizados.
- Meta de cobertura mínima de 80% do código novo.
- Verificação do Quality Gate antes dos Pull Requests.
- Registro de evidências visuais em marcos relevantes.

O desenvolvimento será incremental, priorizando simplicidade, segurança, manutenção e validação de cada etapa.

## 11. Roadmap

1. Planejamento e levantamento de requisitos.
2. Documentação e organização do repositório.
3. Prototipação e identidade visual.
4. Definição e validação da arquitetura.
5. Preparação do ambiente de desenvolvimento.
6. Implementação da estrutura inicial do aplicativo.
7. Desenvolvimento do módulo CNES.
8. Desenvolvimento do módulo de faturamento.
9. Segurança, testes e controle de qualidade.
10. Empacotamento, instalação e validação no Windows.
11. Documentação final e conclusão do projeto.

## 12. Pendências

- Validação das regras normativas aplicáveis às modalidades de equipes.
- Consolidação dos CBOs e respectivas exigências.
- Confirmação de exceções e critérios específicos de composição.
- Validação dos critérios relacionados à elegibilidade de financiamento.
- Definição final da identificação de profissionais.
- Definição dos prazos de retenção e rotação de backups.
- Validação da integração entre Tauri, Java e Python.
- Validação do empacotamento e da instalação no Windows.
- Definição das metas quantitativas de desempenho.

## 13. Histórico de versões

| Versão | Descrição |
| --- | --- |
| 0.1 | Levantamento inicial de requisitos. |
| 0.2 | Inclusão da gestão de normativas, prototipação e reorganização do planejamento. |
| 0.3 | Atualização do nome, escopo, funcionamento desktop local, tecnologias e planejamento do Lunara. |