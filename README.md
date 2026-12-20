# Lunara

> Aplicação desktop para apoio à gestão administrativa em saúde.

# Sobre o projeto

O Lunara é um projeto de desenvolvimento de software voltado à organização e automação de processos administrativos em saúde.

A aplicação será executada localmente em computadores Windows, com foco na gestão de equipes CNES e na conferência de faturamento de prestadores.

O projeto possui caráter pessoal e educacional, buscando aplicar boas práticas de engenharia de software na resolução de necessidades reais do setor.

# Módulos

## Gestão de Equipes CNES

- Importação de relatórios e planilhas.
- Comparação entre competências.
- Identificação de alterações nas equipes.
- Análise da composição e carga horária.
- Identificação de pendências e inconsistências.
- Consulta ao histórico das equipes.
- Atualização das regras de composição conforme novas normativas, com apoio de IA e importação de regras estruturadas.
- Exportação de relatórios.

## Conferência de Faturamento

- Importação de planilhas, PDFs e imagens.
- Cruzamento de informações de faturamento e justificativas.
- Identificação e associação de pacientes e procedimentos.
- Validação de valores e regras por prestador.
- Identificação e revisão de divergências.
- Geração de relatórios de conferência.

# Tecnologias previstas

## Aplicação desktop e interface

- Tauri
- React
- TypeScript
- Vite
- Tailwind CSS

## Back-end

- Java 21
- Spring Boot
- Spring Security
- Maven

## Banco de dados

- SQLite
- Flyway

## Processamento documental

- Python
- Pandas
- OpenPyXL
- PyMuPDF
- OpenCV
- Tesseract
- RapidFuzz

## DevOps e qualidade

- GitHub Actions
- SonarCloud
- JUnit
- Mockito
- JaCoCo

## Design

- Figma

# Segurança e privacidade

O projeto considera princípios de segurança e privacidade alinhados à LGPD.

Os dados serão armazenados localmente em cada computador, com bancos independentes e sem sincronização automática entre máquinas.

Estão previstos controle de acesso por perfil, auditoria e backups criptografados, com transferência manual entre computadores.

Todos os dados utilizados no repositório, nas demonstrações e nos testes serão fictícios.

# Documentação

A documentação do projeto está disponível na pasta `docs/`, incluindo documento-base, requisitos funcionais e não funcionais, regras de negócio e casos de uso.

A documentação de arquitetura será incluída conforme a definição e validação da solução técnica.

# Status do projeto

Em desenvolvimento — fase de planejamento e documentação.

# Aviso

O Lunara é um projeto independente, sem vínculo oficial com o Ministério da Saúde ou com o DATASUS.

Não substitui os sistemas oficiais nem a conferência das normativas vigentes.

