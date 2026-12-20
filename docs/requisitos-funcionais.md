# Lunara — Requisitos Funcionais



**Versão:** 0.2



**Status:** Em desenvolvimento



## 1. Autenticação e acesso



| Código | Requisito |

| --- | --- |

| RF-001 | Permitir a autenticação de usuários por seleção de perfil e senha. |

| RF-002 | Disponibilizar os perfis Administrador e Faturamento. |

| RF-003 | Restringir o acesso aos módulos conforme o perfil autenticado. |

| RF-004 | Permitir o encerramento seguro da sessão. |

| RF-005 | Registrar operações relevantes realizadas pelos usuários. |



## 2. Gestão de Equipes CNES



### Importação e identificação



| Código | Requisito |

| --- | --- |

| RF-006 | Permitir a importação de relatórios RTF exportados do CNES. |

| RF-007 | Permitir a importação de planilhas XLSX utilizadas como fonte de dados. |

| RF-008 | Identificar estabelecimentos, equipes, profissionais, CBOs e cargas horárias presentes nos arquivos. |

| RF-009 | Validar os arquivos importados e apresentar erros quando não puderem ser processados. |



### Comparação e histórico



| Código | Requisito |

| --- | --- |

| RF-010 | Comparar os dados importados com as informações armazenadas e competências anteriores. |

| RF-011 | Identificar equipes novas, alteradas ou ausentes em uma competência. |

| RF-012 | Apresentar as diferenças encontradas durante a comparação. |

| RF-013 | Manter histórico das alterações relevantes entre competências. |

| RF-014 | Permitir consultar informações históricas de estabelecimentos e equipes. |

| RF-015 | Permitir aprovar ou rejeitar novas equipes antes de inseri-las na base interna. |



### Consulta e gerenciamento



| Código | Requisito |

| --- | --- |

| RF-016 | Permitir consultar estabelecimentos e suas equipes. |

| RF-017 | Permitir consultar profissionais vinculados às equipes. |

| RF-018 | Apresentar CBOs e cargas horárias dos profissionais. |

| RF-019 | Identificar e apresentar pendências relacionadas aos registros e à composição das equipes. |

| RF-020 | Permitir editar informações internas conforme as permissões do usuário. |

| RF-021 | Permitir classificar administrativamente as equipes conforme as regras configuradas. |

| RF-022 | Apresentar separadamente a situação cadastral e a situação da composição da equipe. |



### Exportação



| Código | Requisito |

| --- | --- |

| RF-023 | Permitir exportar os dados das equipes para planilhas Excel. |

| RF-024 | Preservar a estrutura e a organização visual do modelo de planilha utilizado pelo setor. |

| RF-025 | Apresentar as classificações Mínima e Incompleta como Mínima na exportação administrativa. |



## 3. Conferência de Faturamento



### Importação e leitura de documentos



| Código | Requisito |

| --- | --- |

| RF-026 | Permitir importar planilhas de faturamento. |

| RF-027 | Permitir importar faturas e relatórios em PDF. |

| RF-028 | Permitir importar justificativas digitalizadas e imagens. |

| RF-029 | Extrair informações dos documentos importados para utilização na conferência. |

| RF-030 | Permitir organizar documentos importados em uma conferência. |



### Identificação e cruzamento de informações



| Código | Requisito |

| --- | --- |

| RF-031 | Identificar pacientes nos documentos importados. |

| RF-032 | Permitir associar registros de pacientes mesmo quando houver pequenas diferenças na escrita dos nomes. |

| RF-033 | Identificar procedimentos e respectivas informações nos documentos. |

| RF-034 | Agrupar procedimentos por paciente. |

| RF-035 | Agrupar e somar lançamentos correspondentes quando necessário. |

| RF-036 | Comparar os procedimentos encontrados nas diferentes fontes importadas. |

| RF-037 | Comparar os valores apresentados nos documentos com os valores esperados conforme as regras do prestador. |



### Regras e divergências



| Código | Requisito |

| --- | --- |

| RF-038 | Permitir configurar critérios e valores de conferência individualmente por prestador. |

| RF-039 | Permitir configurar regras baseadas em quantidade, volume e outros critérios aplicáveis ao prestador. |

| RF-040 | Identificar procedimentos ausentes ou excedentes. |

| RF-041 | Identificar divergências entre procedimentos e valores. |

| RF-042 | Apresentar correspondências duvidosas para revisão manual. |

| RF-043 | Permitir corrigir ou confirmar associações identificadas durante a conferência. |

| RF-044 | Apresentar os resultados e as divergências de forma organizada por paciente e procedimento. |



### Resultados e histórico



| Código | Requisito |

| --- | --- |

| RF-045 | Permitir consultar os resultados de uma conferência. |

| RF-046 | Permitir gerar relatórios e planilhas com os resultados e divergências encontrados. |

| RF-047 | Manter histórico das conferências realizadas. |



## 4. Administração



| Código | Requisito |

| --- | --- |

| RF-048 | Permitir ao Administrador acessar os módulos CNES e Faturamento. |

| RF-049 | Permitir configurar regras de conferência dos prestadores. |

| RF-050 | Permitir consultar registros de auditoria. |

| RF-051 | Permitir acessar preferências e configurações administrativas do sistema. |



## 5. Backup e restauração



| Código | Requisito |

| --- | --- |

| RF-052 | Permitir gerar backups da base de dados local. |

| RF-053 | Permitir importar backups previamente gerados. |

| RF-054 | Verificar a integridade e a compatibilidade do backup antes da restauração. |

| RF-055 | Preservar uma cópia preventiva dos dados existentes antes de restaurar um backup. |

| RF-056 | Apresentar informações de identificação e data dos backups disponíveis. |



## 6. Histórico de versões



| Versão | Descrição |

| --- | --- |

| 0.1 | Levantamento inicial das funcionalidades. |

| 0.2 | Atualização dos requisitos para os módulos CNES e Faturamento e inclusão das funcionalidades administrativas e de backup. |



