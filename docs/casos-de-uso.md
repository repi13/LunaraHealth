# Lunara — Casos de Uso



**Versão:** 0.2



**Status:** Em desenvolvimento



## 1. Atores



| Ator | Descrição |

| --- | --- |

| Administrador | Gerencia os módulos CNES e Faturamento, configura regras e consulta auditorias. |

| Usuário de Faturamento | Realiza conferências de faturamento e consulta seus resultados. |



## 2. Autenticação e acesso



| Código | Caso de uso | Ator |

| --- | --- | --- |

| UC-001 | Autenticar-se no sistema | Administrador / Usuário de Faturamento |

| UC-002 | Encerrar sessão | Administrador / Usuário de Faturamento |



## 3. Gestão de Equipes CNES



| Código | Caso de uso | Ator |

| --- | --- | --- |

| UC-003 | Importar relatórios RTF e planilhas XLSX | Administrador |

| UC-004 | Validar arquivos importados | Administrador |

| UC-005 | Comparar competências e identificar alterações | Administrador |

| UC-006 | Analisar equipes novas e aprovar ou rejeitar registros | Administrador |

| UC-007 | Consultar estabelecimentos e equipes | Administrador |

| UC-008 | Consultar profissionais, CBOs e cargas horárias | Administrador |

| UC-009 | Consultar histórico de equipes e alterações | Administrador |

| UC-010 | Analisar pendências de composição | Administrador |

| UC-011 | Editar informações internas | Administrador |

| UC-012 | Classificar administrativamente as equipes | Administrador |

| UC-013 | Exportar dados das equipes para Excel | Administrador |



## 4. Conferência de Faturamento



| Código | Caso de uso | Ator |

| --- | --- | --- |

| UC-014 | Criar uma conferência de faturamento | Administrador / Usuário de Faturamento |

| UC-015 | Importar planilhas, faturas, relatórios e justificativas | Administrador / Usuário de Faturamento |

| UC-016 | Identificar pacientes e associar registros | Administrador / Usuário de Faturamento |

| UC-017 | Identificar e agrupar procedimentos | Administrador / Usuário de Faturamento |

| UC-018 | Comparar procedimentos e valores | Administrador / Usuário de Faturamento |

| UC-019 | Identificar divergências e pendências | Administrador / Usuário de Faturamento |

| UC-020 | Revisar e confirmar correspondências duvidosas | Administrador / Usuário de Faturamento |

| UC-021 | Consultar resultados da conferência | Administrador / Usuário de Faturamento |

| UC-022 | Gerar relatórios e planilhas da conferência | Administrador / Usuário de Faturamento |

| UC-023 | Consultar histórico de conferências | Administrador / Usuário de Faturamento |



## 5. Administração



| Código | Caso de uso | Ator |

| --- | --- | --- |

| UC-024 | Configurar regras e valores por prestador | Administrador |

| UC-025 | Consultar registros de auditoria | Administrador |

| UC-026 | Gerenciar preferências e configurações do sistema | Administrador |



## 6. Backup e restauração



| Código | Caso de uso | Ator |

| --- | --- | --- |

| UC-027 | Gerar backup da base local | Administrador |

| UC-028 | Importar e restaurar backup | Administrador |

| UC-029 | Verificar integridade e compatibilidade do backup | Administrador |



## 7. Histórico de versões



| Versão | Descrição |

| --- | --- |

| 0.1 | Levantamento inicial dos casos de uso. |

| 0.2 | Organização dos casos de uso conforme os requisitos funcionais e regras de negócio definidos para o Lunara. |


