# Lunara — Regras de Negócio



**Versão:** 0.2



**Status:** Em desenvolvimento



## 1. Regras gerais



- **RN-001:** O sistema deverá manter os dados de cada computador em uma base local independente.

- **RN-002:** As informações importadas deverão ser preservadas para permitir consultas e comparações históricas.

- **RN-003:** Alterações relevantes deverão ser registradas para fins de auditoria.

- **RN-004:** O acesso às funcionalidades deverá respeitar as permissões do perfil autenticado.

- **RN-005:** Dados pessoais reais não deverão ser utilizados nos testes de desenvolvimento.



## 2. Gestão de Equipes CNES



### Importação e comparação



- **RN-006:** A comparação deverá considerar a competência dos arquivos importados.

- **RN-007:** Os registros importados deverão ser comparados com a base interna e com competências anteriores.

- **RN-008:** Equipes identificadas como novas deverão aguardar aprovação antes de serem inseridas definitivamente na base interna.

- **RN-009:** Equipes alteradas deverão apresentar as diferenças identificadas em relação aos dados anteriores.

- **RN-010:** A ausência de uma equipe em uma nova importação deverá ser apresentada para análise, sem exclusão automática do histórico.

- **RN-011:** Os identificadores CNES e INE deverão ser utilizados para auxiliar a identificação e o relacionamento dos registros.



### Composição e classificação



- **RN-012:** A situação cadastral e a situação da composição da equipe deverão ser avaliadas separadamente.

- **RN-013:** A classificação administrativa poderá considerar as categorias Completa, Mínima, Incompleta, Inativa e Aguardando confirmação.

- **RN-014:** Equipes classificadas como Mínima ou Incompleta deverão ser apresentadas como Mínima na exportação administrativa.

- **RN-015:** A classificação deverá considerar as regras aplicáveis ao tipo de equipe.

- **RN-016:** A ausência de um profissional ou de uma informação deverá ser apresentada como pendência quando impedir a confirmação da composição.

- **RN-017:** Profissionais com afastamento ou licença, sem desligamento do vínculo, não deverão ser considerados automaticamente excluídos da composição administrativa.

- **RN-018:** A carga horária vinculada a um estabelecimento não deverá ser presumida como exclusiva de uma única equipe sem confirmação dessa informação.



### Regras normativas pendentes de validação



- **RN-019:** Os critérios de composição, CBO e carga horária deverão respeitar as normas aplicáveis a cada modalidade de equipe.

- **RN-020:** A obrigatoriedade de ACS deverá ser avaliada conforme a modalidade e as regras aplicáveis, não sendo considerada universal.

- **RN-021:** Critérios de carga horária mínima, aproveitamento de horas e composição profissional deverão ser confirmados antes de serem implementados como regras definitivas.

- **RN-022:** Regras específicas de eSF, eSB, eMulti, EMAD e EMAP deverão ser validadas conforme documentação oficial vigente.

- **RN-023:** A classificação administrativa interna não deverá ser apresentada automaticamente como confirmação de elegibilidade para financiamento.

- **RN-024:** Situações sem regra confirmada deverão permanecer disponíveis para análise e confirmação administrativa.



## 3. Conferência de Faturamento



### Identificação e associação



- **RN-025:** Os documentos importados para uma conferência deverão ser relacionados à mesma competência e ao prestador correspondente.

- **RN-026:** A associação de pacientes poderá considerar pequenas diferenças na escrita dos nomes.

- **RN-027:** Correspondências com baixo grau de confiança deverão ser encaminhadas para revisão manual.

- **RN-028:** Associações corrigidas ou confirmadas manualmente deverão ser consideradas na apresentação dos resultados da conferência.



### Procedimentos e valores



- **RN-029:** Os procedimentos deverão ser agrupados por paciente e conforme os critérios definidos para o prestador.

- **RN-030:** Lançamentos correspondentes deverão ser somados quando a fonte documental apresentar os procedimentos individualmente.

- **RN-031:** Os critérios de cálculo e os valores esperados deverão ser configuráveis individualmente por prestador.

- **RN-032:** As regras poderão considerar quantidade, volume, procedimento ou outros critérios necessários à conferência.

- **RN-033:** A conferência deverá identificar procedimentos ausentes, excedentes e divergências de valores.

- **RN-034:** As regras de um prestador não deverão ser aplicadas automaticamente a outro prestador.

- **RN-035:** A identificação de uma divergência deverá permitir revisão humana antes de qualquer conclusão administrativa.



### Regras específicas dos prestadores



- **RN-036:** Os valores e critérios de conferência do prestador São Lucas deverão seguir a configuração cadastrada para esse prestador.

- **RN-037:** A configuração inicial de referência do São Lucas considera os valores de R$ 150 para 10 ml, R$ 300 para 20 ml, R$ 450 para 30 ml e R$ 150 para sedação.

- **RN-038:** Quando aplicável, a conferência deverá considerar a quantidade de procedimentos, e não somente o volume informado.

- **RN-039:** As regras específicas deverão permitir ajustes futuros sem exigir alterações no código-fonte.



## 4. Segurança e permissões



- **RN-040:** O perfil Administrador poderá acessar os módulos CNES e Faturamento e suas configurações administrativas.

- **RN-041:** O perfil Faturamento deverá ter acesso às funcionalidades de conferência de faturamento, respeitando as permissões definidas.

- **RN-042:** As senhas deverão ser armazenadas utilizando mecanismo seguro de hash, nunca em texto puro.

- **RN-043:** As permissões deverão ser verificadas pelo backend, não dependendo apenas dos controles apresentados na interface.

- **RN-044:** Operações relevantes deverão manter registro de auditoria, identificando o usuário e a ação realizada.



## 5. Backup e restauração



- **RN-045:** Os backups deverão ser gerados em formato protegido por criptografia.

- **RN-046:** A transferência de backups entre computadores deverá ocorrer manualmente.

- **RN-047:** O Google Drive institucional poderá ser utilizado como local de armazenamento dos arquivos, conforme as políticas institucionais aplicáveis.

- **RN-048:** O Google Drive não deverá funcionar como banco de dados ou mecanismo de sincronização em tempo real.

- **RN-049:** Antes da restauração, o sistema deverá verificar a integridade e a compatibilidade do arquivo.

- **RN-050:** Uma cópia preventiva dos dados atuais deverá ser preservada antes de qualquer restauração.

- **RN-051:** O sistema deverá informar a identificação e a data do backup para auxiliar na escolha do arquivo correto.



## 6. Histórico de versões



| Versão | Descrição |

| --- | --- |

| 0.1 | Levantamento inicial das regras de negócio. |

| 0.2 | Organização das regras gerais, CNES, faturamento, segurança e backup, com identificação das regras normativas pendentes. |


