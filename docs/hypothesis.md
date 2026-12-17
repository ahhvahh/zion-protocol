# Hipótese de pesquisa — v0.1
## Pergunta
A evolução sincronizada de dialetos e sinais contextuais, baseada em um contrato previamente compartilhado, reduz a taxa de aceitação de operações fraudulentas diante de um adversário ativo que conhece todo o tráfego anterior?

## Hipóteses
- H0: alternância de estruturas e validação contextual não trazem ganho mensurável sobre controles equivalentes.
- H1: a combinação reduz a aceitação de operações indevidas em um cenário de comprometimento da confidencialidade, com custo e disponibilidade aceitáveis.
- H2 (exploratória): o tempo de aprendizado e exploração supera a janela de validade da estrutura, inclusive sob observação prolongada.
- H3: a continuidade de identidade pode sobreviver à mudança de endereço IP sem aumentar indevidamente a aceitação de impostores.

Distinguir adversário que lê tráfego antigo, que lê tráfego atual e que também obtém chaves ou estado privado. O cenário hipotético de quebra em 24 h não é uma previsão.

## Critérios de refutação
Se o atacante prever estados futuros, copiar sinais, retransmitir ou alterar uma mensagem válida para executar operação não autorizada, registrar a falha. Se o ganho desaparecer ao controlar o estado de sessão, autenticação e entropia privada, não atribuí-lo aos dialetos. Se mudanças aumentarem indisponibilidade ou rejeição legítima sem ganho robusto, rejeitar a hipótese nas condições testadas.

800 mil combinações equiprováveis e independentes corresponderiam a aproximadamente 19,6 bits para uma única escolha, não a 800 mil bits. Dependências, vazamentos e palpites adaptativos podem reduzir muito esse valor. Um catálogo secreto é material de confiança; não confundir complexidade, ofuscação e segurança formal.

## Escopo
Objetivo primário: impedir operações fraudulentas, não impedir escuta ou todo MITM. Separar confidencialidade, autenticidade, integridade, autorização e disponibilidade. Não assumir que coerência semântica demonstra identidade. Registrar resultados negativos. Nenhum resultado próprio ainda.