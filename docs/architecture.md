# Arquitetura conceitual — v0.1
Proposta, não especificação de produção.

## Componentes
- Agente A: cliente; agente B: servidor; C: adversário simulado em laboratório.
- Uma interface de aplicação sobre transporte conhecido (TCP local no MVP); serviços internos não acessíveis diretamente.
- Contrato inicial privado: identidade lógica, versão, catálogo de dialetos, padrões de reconhecimento, regras de transição, política de autorização e expiração. Distribuição offline (por exemplo, pendrive em ambiente controlado) ou canal autenticado; validar procedência, integridade, versão e revogação. Não publicar segredos.
- Motor de codecs; máquina de estados; validador contextual; política de autorização; armazenamento de estado e auditoria.

## Catálogo
Formatos candidatos: JSON, XML, CSV, TLV/binário e formatos experimentais. Codificações: UTF-8, UTF-16, ASCII, Windows-1252 quando representável. Variações: ordem de campos, separadores, espaços, TAB, LF, CRLF, palavras, frases, símbolos e posições. Nem todas as combinações são legais: gerar somente estruturas válidas, testar round trip e limites. Sinais avaliados sobre bytes originais; normalização ou intermediários podem alterá-los. Não utilizar ambiguidades de framing HTTP. Começar com poucos dialetos; escalar por geração combinatória.

## Estado e sequência
Estado lógico por relacionamento e sessão: identidade, versão do contrato, direção, contador monotônico, fase, dialeto esperado, contexto de operação e prazo. Não usar IP como credencial. Fluxo de laboratório: reconhecimento → confirmação → solicitação → resposta → encerramento/renovação. Validar sintaxe, sinal, estado, janela temporal e política antes de mudar estado. Uma mensagem rejeitada não avança a sessão. Repetições idempotentes, concorrência, perda de mensagens, reinício, persistência e ressincronização precisam de especificação. Evitar downgrade, aceitação ambígua e execução dupla. O catálogo pode ser público no cenário mais forte, com apenas o material privado preservado.

## Confiança progressiva
Permissões mínimas iniciais; novos padrões só após transição autorizada. Não aumentar privilégios simplesmente por histórico, IP ou coerência. Permissões por operação, limites de risco, revogação e auditoria. Mudança de IP exige continuidade verificável. Um agente comprometido pode parecer legítimo.

## Dados (SQLite proposto)
agents, protocols, recognition_patterns, vocabulary, contracts, transition_rules, session_states, trust_history, security_events. Separar metadados públicos de segredos; banco de laboratório, sem credenciais reais. Go é a opção inicial de implementação, ainda não decidida definitivamente.

## Perfis
Experimental sem cifra nem MAC (apenas dados sintéticos); autenticação HMAC sem cifra de conteúdo; TLS 1.3; composição com dialetos. O uso de segredo para tornar sinais imprevisíveis pode constituir mecanismo criptográfico de autenticação; não alegar substituição comprovada. Em produção usar padrões revisados.