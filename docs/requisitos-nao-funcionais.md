# Lunara — Requisitos Não Funcionais



**Versão:** 0.2



**Status:** Em desenvolvimento



## 1. Segurança e privacidade



| Código | Requisito |

| --- | --- |

| RNF-001 | Respeitar os princípios da LGPD e proteger os dados tratados pelo sistema. |

| RNF-002 | Implementar autenticação e gerenciamento de sessões de forma segura. |

| RNF-003 | Garantir controle de acesso por perfil nas operações do sistema. |

| RNF-004 | Armazenar senhas utilizando mecanismos seguros de hash. |

| RNF-005 | Proteger a comunicação entre os componentes locais do sistema. |



## 2. Confiabilidade e integridade



| Código | Requisito |

| --- | --- |

| RNF-006 | Disponibilizar mecanismos seguros de backup e restauração. |

| RNF-007 | Preservar o histórico conforme a política de retenção definida. |

| RNF-008 | Prevenir duplicidade indevida de registros. |

| RNF-009 | Garantir a integridade dos dados armazenados localmente. |

| RNF-010 | Apresentar mensagens de erro claras e orientar o usuário quando necessário. |

| RNF-011 | Impedir que falhas durante importações ou restaurações comprometam os dados existentes. |



## 3. Usabilidade e interface



| Código | Requisito |

| --- | --- |

| RNF-012 | Disponibilizar interface intuitiva, organizada e consistente entre os módulos. |

| RNF-013 | Adaptar a interface às resoluções de tela utilizadas nos computadores de trabalho. |

| RNF-014 | Apresentar informações, mensagens e resultados de forma clara para os usuários. |

| RNF-015 | Considerar princípios de acessibilidade e facilidade de utilização. |



## 4. Qualidade e manutenção



| Código | Requisito |

| --- | --- |

| RNF-016 | Manter documentação técnica atualizada e versionada. |

| RNF-017 | Implementar testes automatizados para as funcionalidades do sistema. |

| RNF-018 | Buscar cobertura mínima de 80% do código novo e aprovação no Quality Gate. |

| RNF-019 | Versionar o código-fonte e as alterações do banco de dados. |

| RNF-020 | Permitir expansão modular e manutenção independente dos componentes sempre que possível. |

| RNF-021 | Garantir rastreabilidade das operações relevantes realizadas pelos usuários. |

| RNF-022 | Monitorar vulnerabilidades nas dependências utilizadas. |



## 5. Ambiente e funcionamento



| Código | Requisito |

| --- | --- |

| RNF-023 | Funcionar como aplicação desktop no sistema operacional Windows. |

| RNF-024 | Permitir utilização sem conexão permanente com a internet. |

| RNF-025 | Manter uma base de dados local e independente em cada computador. |

| RNF-026 | Disponibilizar instalação convencional, sem exigir configuração manual de ferramentas de desenvolvimento. |

| RNF-027 | Permitir iniciar e encerrar o sistema sem que o usuário precise gerenciar serviços ou terminais manualmente. |

| RNF-028 | Manter credenciais e configurações sensíveis fora do código-fonte. |

| RNF-029 | Utilizar dados fictícios nos testes e demonstrações. |

| RNF-030 | Evitar exposição de dados pessoais em logs e mensagens de erro. |

| RNF-031 | Restringir o acesso aos documentos importados conforme as permissões do usuário. |

| RNF-032 | Proteger os backups por meio de criptografia. |

| RNF-033 | Verificar integridade e compatibilidade dos backups antes da restauração. |

| RNF-034 | Não depender de serviços pagos de inteligência artificial para o funcionamento do sistema. |



## 6. Desempenho



As metas quantitativas serão definidas após a análise dos volumes de dados e a realização dos primeiros testes de desempenho.



Deverão ser considerados:



- Tempo de importação de arquivos.

- Tempo de comparação entre competências.

- Tempo de processamento de documentos.

- Tempo de resposta das operações do sistema.

- Consumo de memória.

- Capacidade de armazenamento local.



## 7. Histórico de versões



| Versão | Descrição |

| --- | --- |

| 0.1 | Levantamento inicial dos requisitos não funcionais. |

| 0.2 | Atualização dos requisitos conforme a arquitetura desktop local, segurança, funcionamento offline, instalação e proteção dos dados. |


