# E se quebrar a criptografia não fosse suficiente?

*De Matrix à biologia: uma hipótese para a comunicação entre agentes cibernéticos.*

![Dois agentes legítimos comunicam-se enquanto um terceiro tenta interferir.](imagens/cover-widescreen.svg)

## O incômodo começou em Matrix

Recentemente, ao rever Matrix (1999), uma questão voltou a me incomodar. Como uma civilização de máquinas inteligentes, conectadas e trabalhando em conjunto encontrava tanta dificuldade para identificar os humanos que acessavam seu ambiente digital?

Como os humanos conseguiam comunicar-se entre suas naves, entrar na Matrix e manter suas operações? Por que os agentes precisavam investigar indivíduos, reconhecer comportamentos e perseguir intrusos?

O filme não explica os protocolos de comunicação utilizados. Ele menciona códigos de acesso ao computador central de Zion, e a continuação, Matrix Reloaded (2003), revela que as máquinas conheciam a cidade. Não pretendo explicar o roteiro nem afirmar que aquele universo dispensava criptografia. O que me interessa é o questionamento que a ficção despertou.

E se a capacidade de reconhecer quem participa de uma comunicação fosse tão importante quanto esconder seu conteúdo?

## O futuro da criptografia

A segunda inquietação veio dos avanços computacionais e da preocupação com o futuro da segurança criptográfica.

Em 13 de agosto de 2024, o NIST publicou três padrões de criptografia pós-quântica: ML-KEM (FIPS 203), ML-DSA (FIPS 204) e SLH-DSA (FIPS 205). A migração já mobiliza pesquisadores e empresas. Não significa que toda criptografia atual esteja prestes a falhar: o risco depende do algoritmo, dos recursos do adversário e da implementação.

Proponho um exercício de reflexão: imagine um cenário em que a proteção criptográfica de determinada comunicação pudesse ser comprometida em 24 horas.

Seria possível preservar a capacidade de distinguir interlocutores legítimos e impedir comandos fraudulentos, mesmo depois que um adversário conseguisse ler o tráfego anterior?

Confidencialidade, autenticidade, integridade e autorização são propriedades distintas. Perder uma não implica necessariamente perder todas.

## O que a biologia pode ensinar?

Quando escuto o canto de um pássaro, tenho acesso ao sinal, mas não necessariamente compreendo seu significado.

Um estudo publicado em Current Biology, em 2012, mostrou que a ave australiana Malurus cyaneus aprende elementos de vocalizações maternas ainda no ovo. Os sinais ajudam os pais a reconhecer seus filhotes e distinguir intrusos.

O sistema imunológico também utiliza diferentes mecanismos de reconhecimento e resposta a ameaças. E há analogias sociais: a maçonaria emprega tradicionalmente palavras, sinais e gestos associados ao reconhecimento de membros e graus.

Nenhum desses mecanismos constitui, por si só, uma prova de identidade inviolável. Sinais podem ser observados, copiados ou imitados. Ainda assim, eles inspiram uma pergunta: podemos fazer do reconhecimento contextual e da adaptação elementos centrais da comunicação digital?

## Uma internet de indivíduos cibernéticos

Com a evolução dos agentes autônomos, imagino sistemas capazes de estabelecer relações, anunciar necessidades, cooperar, desconfiar e decidir quais operações desejam autorizar.

Nem toda informação precisa permanecer em sigilo. Um vídeo público e uma transferência bancária não têm os mesmos requisitos. Mas ambos podem exigir integridade, e até interações públicas podem revelar metadados sensíveis.

Em vez de identificar um agente exclusivamente por sua localização na rede, poderíamos investigar a continuidade do relacionamento. Uma mudança de IP não deveria necessariamente representar uma mudança de identidade; a continuidade, porém, precisa ser verificável.

## A hipótese do Zion Protocol

Imagine dois agentes que compartilham previamente um catálogo de contratos, linguagens, sinais de reconhecimento e regras de transição. Esse conhecimento inicial poderia ser transferido em ambiente controlado, inclusive por meio físico, ou por um canal autenticado e protegido.

Durante uma conversa, os agentes alternariam suas estruturas de comunicação de maneira sincronizada: formatos de mensagens, codificações, ordenação de campos, sinais discretos, desafios e regras de sequência. Cada interação precisaria ser coerente com o estado da conversa e a operação autorizada.

Poderíamos experimentar centenas de milhares de estruturas, inclusive 800 mil. Essa quantidade é uma variável experimental, não uma garantia de segurança.

A ideia não é criar simplesmente outra cifra, mas investigar se a evolução da linguagem torna o conhecimento do adversário operacionalmente obsoleto antes de ele conseguir explorá-lo.

**Compreender uma comunicação não deveria ser suficiente para conseguir participar dela.**

## E um ataque Man-in-the-Middle?

Um atacante pode observar e, em determinados cenários, modificar ou retransmitir mensagens. A hipótese do Zion Protocol é investigar se a validação de estados, a mudança de dialetos e o reconhecimento contextual acrescentam resistência à inserção de comandos fraudulentos, mesmo quando a confidencialidade anterior foi comprometida.

A mudança de estrutura, isoladamente, não impede um MITM, e uma mensagem coerente pode ser maliciosa. O projeto não promete impedir escuta, retransmissão ou negação de serviço. Também não substitui a necessidade de autenticação e autorização confiáveis.

## Existem pesquisas nessa direção?

- Em 2016, Martín Abadi e David G. Andersen, do Google Brain, estudaram redes neurais capazes de aprender mecanismos de proteção da comunicação a partir de conhecimento secreto compartilhado.
- Em 2021, o trabalho MPD — Moving Target Defense through Communication Protocol Dialects — apresentou uma abordagem de seleção dinâmica de dialetos de protocolos durante a comunicação.
- Em 2022, Dhara Yu, Jesse Mu e Noah Goodman estudaram comunicação emergente na presença de um observador adversário.
- Em 2024, o NIST consolidou seus três primeiros padrões pós-quânticos.

Esses trabalhos sustentam linhas de investigação relacionadas, não a eficácia nem a originalidade da arquitetura proposta. O projeto mantém uma [bibliografia mais ampla](../../docs/references/README.md) e uma [pesquisa técnica sobre criptografia pós-quântica](../../docs/referencias/criptografia/README.md), incluindo pesquisas e tecnologias de Google e Microsoft.

## Como testar?

O primeiro laboratório será composto por três agentes: um cliente legítimo que solicita um serviço fictício, um servidor que realiza desafios e valida a interação, e um observador que recebe uma cópia do tráfego e tenta reproduzir o comportamento do cliente.

O servidor registrará suas decisões e poderá suspender temporariamente respostas a origens suspeitas. Os testes deverão comparar o protocolo evolutivo com controles de formato fixo, sequência e autenticação convencional, com e sem bloqueio, para separar os efeitos.

Mediremos a aceitação de operações fraudulentas, rejeições legítimas, tempo de aprendizado do adversário e custo computacional. O experimento será restrito a uma rede de laboratório autorizada, com dados fictícios.

## Uma hipótese aberta à colaboração

Não proponho abandonar a criptografia nem afirmar que a segurança possa ser garantida pela complexidade de uma linguagem. Pretendo investigar uma camada adicional de proteção, inclusive em cenários experimentais sem cifragem de conteúdo.

Se os padrões puderem ser aprendidos, previstos ou reproduzidos com facilidade, precisaremos reconhecer essa limitação. A hipótese pode ser refutada. Ainda não temos resultados experimentais próprios.

O Zion Protocol nasce para investigar essa possibilidade.

Convido pesquisadores, desenvolvedores e profissionais de segurança a analisar, criticar e contribuir com a proposta.

**Projeto:** https://github.com/ahhvahh/zion-protocol

#CyberSecurity #Matrix #CriptografiaPosQuantica #MovingTargetDefense #InteligenciaArtificial #ZionProtocol

---

## Referências

1. [NIST — aprovação dos padrões FIPS 203, 204 e 205 (2024)](https://csrc.nist.gov/News/2024/postquantum-cryptography-fips-approved).
2. [Colombelli-Négrel et al. — Embryonic Learning of Vocal Passwords in Superb Fairy-Wrens (2012)](https://pubmed.ncbi.nlm.nih.gov/23142041/).
3. [Google Research — Learning to Protect Communications with Adversarial Neural Cryptography (2016)](https://research.google/pubs/learning-to-protect-communications-with-adversarial-neural-cryptography/).
4. [MPD — Moving Target Defense through Communication Protocol Dialects (2021)](https://arxiv.org/abs/2110.03798).
5. [Emergent Covert Signaling in Adversarial Reference Games (2022)](https://openreview.net/forum?id=H-eMQbR7Z5).
6. [United Grand Lodge of England — What is Freemasonry?](https://www.ugle.org.uk/discover-freemasonry/what-is-freemasonry).
7. The Matrix (1999) e The Matrix Reloaded (2003), Wachowski. Referências ficcionais.
