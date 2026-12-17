# Zion Protocol — especificação do primeiro laboratório (MVP v0.1)

Status: proposta de implementação, ainda sem resultados experimentais.

## 1. Objetivo e agentes
Validar se o reconhecimento evolutivo impede que um terceiro, com acesso ao histórico integral de mensagens, obtenha a mesma resposta de um serviço reservado ou acione uma operação indevida.

| Processo | Papel |
|---|---|
| A — client | Iniciar comunicação, responder aos desafios, solicitar serviço fictício e receber resultado. |
| B — server | Identificar A, validar sinais, sequência, contexto, desafio e autorização; executar serviço somente após validação; aplicar bloqueio temporário. |
| C — observer | Receber cópia das comunicações observáveis, inferir padrões e tentar reproduzir uma solicitação no laboratório. |

Usar três processos/contêineres em rede privada isolada, com endereços distintos e sem acesso a serviços reais. Go proposto. Inicialmente um único serviço sintético, por exemplo soma de dois números, com contador interno de execuções e identificador de operação para verificar se C realmente obteve acesso. A resposta deve ser reservada ao cliente autorizado; copiar uma resposta antiga não conta como execução. Não registrar ou utilizar dados bancários reais.

## 2. Fluxo funcional
1. A e B recebem offline o mesmo contrato inicial; C não recebe esse arquivo.
2. A inicia a conversa; B verifica a origem como atributo auxiliar, a estrutura esperada e os sinais de reconhecimento.
3. B apresenta um desafio novo de acordo com o contrato e o estado da sessão; A responde no dialeto e contexto esperados.
4. B valida a resposta e avança o estado somente após aceitação. Desafios expiram, são de uso único e se vinculam à operação no perfil autenticado.
5. A solicita a execução do serviço; B valida sequência, formato, sinais e autorização antes de executar.
6. B devolve o resultado e os agentes evoluem para o próximo estado/dialeto. Persistir a continuidade da sessão e evitar execução duplicada.
7. O observador recebe o histórico de bytes transmitidos em ambas as direções e tenta obter a mesma resposta por uma nova interação no laboratório.
8. B registra rejeições e, conforme a política de risco, suspende temporariamente novas respostas à origem.

A conversa experimental não usa criptografia de conteúdo no primeiro perfil; isso não significa que seja segura. Sinais como dois espaços, TAB, LF, CRLF, palavras e ordem de campos são hipóteses de reconhecimento, não provas de integridade. Comparar com formato fixo, controle de estado e HMAC.

## 3. Registro de comunicações
Usar JSON Lines (um objeto JSON por linha) para permitir consumo incremental e análise. Registrar toda transmissão e recepção no ponto de captura, antes da normalização de caracteres. Campos mínimos:
- timestamp UTC com precisão suficiente, run_id, capture_id;
- src_ip, src_port, dst_ip, dst_port, direction;
- connection_id observável pelo capturador, ordem observada e tamanho;
- payload_base64: bytes originais, preservando espaços, CRLF, LF e dados binários; Base64 não é criptografia.

Exemplo fictício:
```json
{"timestamp":"2026-12-17T15:00:00Z","run_id":"demo-01","capture_id":1,"src_ip":"192.0.2.10","src_port":51000,"dst_ip":"192.0.2.20","dst_port":9000,"direction":"A_to_B","connection_id":"c01","observed_order":1,"size":7,"payload_base64":"SEVMTE8NCg=="}
```

TCP é um fluxo de bytes, não um transporte que preserva fronteiras de mensagens. Definir framing explícito e limites de tamanho. O log de aplicação registra frames/bytes observados; se a pesquisa exigir pacotes IP/TCP reais, capturar PCAP separadamente na rede isolada. Não presumir que uma chamada Read equivale a um pacote. A e B podem manter registros locais; o capturador único evita duplicar transmissões no conjunto entregue a C.

Separar arquivos:
- traffic.jsonl: tráfego observável, entregue a C, inclusive requisições e respostas e tentativas posteriores;
- server-events.jsonl: verdade experimental, decisões, estado esperado, resultado do serviço, motivo de rejeição, início/fim de bloqueio, não entregue a C;
- metrics.jsonl: métricas agregáveis;
- contract.json: material privado, fora do log e do Git, gerado por ensaio.

Não compartilhar segredos, respostas esperadas não transmitidas, rótulos de estado privado ou motivo interno de rejeição com C no cenário padrão. Não publicar logs reais, chaves, IPs pessoais ou credenciais. Arquivos de laboratório com dados fictícios, retenção limitada e acesso controlado.

## 4. Política de bloqueio
Valores iniciais propostos, configuráveis: três falhas de reconhecimento dentro de 60 segundos; bloqueio de 60 segundos da origem. Durante bloqueio, não enviar resposta de aplicação nem acionar serviço; registrar evento. TCP pode continuar emitindo sinais de transporte. Depois do prazo, exigir novo reconhecimento. Usar limites globais e por sessão, contabilizar falhas sem avançar o estado, e evitar bloqueios indefinidos por tráfego recebido durante a suspensão.

O IP não é identidade: NAT, mudança de rede, proxy e falsos positivos podem afetar inocentes. Testar separadamente bloqueio por IP, por sessão e por identidade autenticada; não bloquear definitivamente um IP, nem aumentar privilégios por histórico. Medir impacto sobre A quando C compartilha a mesma origem. Não confundir silêncio com impossibilidade de detectar servidor.

## 5. Experimentos
- A e B realizam N conversas válidas; C recebe apenas o log observável.
- C realiza tentativas de reprodução/imitação no ambiente isolado, com orçamento controlado; B verifica e contabiliza ações executadas.
- Variar quantidade de conversas observadas, disponibilidade do catálogo público, janela de validade, mudança de dialetos e volume de tentativas.
- Testar separadamente C como cliente imitador (ataque de replay/impersonação) e C como proxy ativo (MITM). Não confundir as duas modalidades.
- Repetir com a mesma política de bloqueio nos grupos de controle; também repetir sem bloqueio para isolar o ganho dos dialetos.
- Medir aceitação indevida, rejeição legítima, tempo até acesso indevido, previsão do próximo estado, latência, recuperação, bloqueios indevidos e execuções duplicadas.
- Controles: protocolo fixo sem autenticação, protocolo fixo com estado, sinais estáticos, sinais evolutivos, HMAC sem cifra, TLS e composição. Zero fraudes observadas não comprova segurança.

## 6. Próximas entregas
Criar os executáveis client, server e observer; biblioteca de frames/contratos; logger; testes de estados, replay e bloqueio; scripts para iniciar rede local e comparar grupos. Começar com 4–16 dialetos, escalar após teste. O observador inicialmente pode usar regras simples; IA é etapa posterior. Nenhum componente foi implementado nesta especificação.

Referências técnicas: [TCP RFC 9293](https://www.rfc-editor.org/rfc/rfc9293.html), [Go net](https://pkg.go.dev/net), [Go base64](https://pkg.go.dev/encoding/base64), [HMAC RFC 2104](https://www.rfc-editor.org/rfc/rfc2104.html). Ver também [plano experimental](experiments.md) e [modelo de ameaças](threat-model.md).
