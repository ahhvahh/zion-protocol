# Plano experimental — v0.1

## Objetivo
Medir se dialetos evolutivos e sinais contextuais reduzem a aceitação de operações fraudulentas em comparação com controles equivalentes. Nenhum teste executado até esta versão.

## Ambiente
Três processos locais: A (cliente), B (servidor), C (proxy adversarial controlado). Dados sintéticos: consultar catálogo público, solicitar processamento e modificar saldo fictício, sem sistemas reais. Go e SQLite são escolhas iniciais propostas. Registrar versão, hardware, sementes de testes, configuração, número de ensaios e traços anonimizados. Separar dados de treinamento e teste.

A especificação operacional do primeiro laboratório, incluindo logs de tráfego, desafios e política de bloqueio, está em [mvp-lab.md](mvp-lab.md).

## Grupos comparativos
| Grupo | Configuração |
|---|---|
| A | Formato fixo, sem autenticação ou cifra |
| B | Formato fixo + estado/ordem/validade |
| C | B + sinais estáticos |
| D | B + dialetos alternados e sinais dinâmicos |
| E | D + contexto e confiança progressiva |
| F | B + HMAC-SHA-256, sem cifra de conteúdo |
| G | B + TLS 1.3 autenticado |
| H | E + autenticação padronizada |

Manter as mesmas operações, autorização, orçamento de tentativas, tamanho de mensagens e políticas de rejeição quando aplicável. Comparar D versus B/C e E versus D; comparar H com F/G para identificar valor incremental. No grupo H, avaliar separadamente perda de confidencialidade e comprometimento de autenticação; não confundir os dois.

## Variáveis
Catálogo pequeno (4, 16, 64 estruturas), depois escalar para 1.000 e até 800.000 se viável. Alternância por mensagem, 1 s, 60 s, 300 s; duração e regras são parâmetros independentes. Medir impacto de catálogo conhecido versus desconhecido, observação retrospectiva versus em tempo real, e mudanças de IP legítimas. Avaliar previsibilidade e custo de armazenamento; controlar entropia de material privado.

## Casos
- Comunicação normal, rejeição de formato incorreto e perda de sincronização.
- Mensagem antiga reapresentada, ordem incorreta, duplicação e alteração de conteúdo.
- Mensagem semanticamente plausível, mas operação não autorizada.
- Observador que conhece todos os dialetos e tráfego; previsão do próximo estado.
- Retransmissão transparente, atraso, interrupção e retomada de conexão.
- Vazamento de material privado, avaliado em cenário separado.
- Mudança de IP, concorrência, reinício e persistência.

## Métricas
- FAR = operações indevidas aceitas / tentativas indevidas; informar também número de operações executadas.
- FRR = mensagens legítimas rejeitadas / mensagens legítimas.
- Previsão correta do próximo dialeto; comparar com distribuição de base.
- Tempo até primeira exploração, curva de sucesso por volume de tráfego; registrar censura quando não houver sucesso.
- Latência p50/p95/p99, throughput, CPU, memória, bytes por operação, tempo de recuperação.
- Intervalos de confiança de 95%; múltiplas sementes, repetições e orçamento fixo por grupo. Zero sucessos não demonstra risco zero.

## Critérios preliminares
Antes de rodar o estudo principal, fixar efeito mínimo relevante, tamanho amostral e limite aceitável de FRR e overhead após piloto. Sugestão inicial para piloto (não resultado): 1.000 tentativas por grupo, 10 sementes, meta exploratória de FRR < 1% e overhead p95 < 20%. Não declarar superioridade sem comparação e incerteza. Publicar dados sintéticos, scripts e falhas, respeitando limites do laboratório.
