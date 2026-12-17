# E se quebrar a criptografia não fosse suficiente?
## De Matrix a uma hipótese de segurança cibernética

Ao rever Matrix (1999), fiquei intrigado: como uma sociedade de máquinas conectadas e trabalhando em conjunto encontrava tanta dificuldade para identificar humanos que entravam em seu ambiente digital? Como os tripulantes das naves conseguiam comunicar-se e operar na Matrix? Os agentes pareciam procurar e investigar os intrusos, não apenas bloquear conexões.

O roteiro menciona códigos de acesso ao computador central de Zion; não afirma que a rede fosse aberta ou que não houvesse criptografia. Matrix Reloaded (2003) também revela que as máquinas conheciam Zion. A questão é uma interpretação ficcional que motivou a pesquisa, não uma descrição de protocolos reais.

Uma segunda inquietação veio da evolução computacional e da migração para criptografia pós-quântica. Em 2024, o NIST publicou FIPS 203, 204 e 205. Imagine, hipoteticamente, que um mecanismo criptográfico possa ser comprometido em 24 horas. Como impedir que o conhecimento de conversas anteriores permita a inserção de comandos fraudulentos?

## Natureza e reconhecimento
O canto de um pássaro pode ser ouvido sem que o observador compreenda sua linguagem. Em 2012, pesquisadores observaram que filhotes de Malurus cyaneus aprendem vocalizações maternas ainda no ovo, úteis para reconhecimento. O sistema imunológico também oferece analogias de reconhecimento e defesa adaptativa. Historicamente, a maçonaria empregou sinais, palavras e gestos associados ao reconhecimento e à qualificação, conforme a UGLE; isso não constitui prova de segurança digital nem equivale a uma escala de confiança individual.

## Marcas invisíveis: um precedente na inteligência artificial

Essa ideia ganha uma referência concreta nas tecnologias que empresas de inteligência artificial já utilizam para reconhecer a origem de conteúdos gerados por suas redes neurais.

O Google DeepMind desenvolveu o SynthID, capaz de incorporar sinais invisíveis em imagens e padrões estatísticos na geração de textos. Em 2024, um estudo publicado na Nature documentou a implantação do SynthID-Text em serviços Gemini para milhões de usuários. A OpenAI também documenta a adoção de SynthID e credenciais C2PA para identificar a procedência de mídias compatíveis.

Em 2023, pesquisadores da Meta e do Inria apresentaram o Stable Signature, técnica que incorpora assinaturas diretamente ao processo de geração de imagens por modelos de difusão.

Esses estudos demonstram que uma imagem ou um texto pode transportar, além de seu conteúdo principal, informações auxiliares de reconhecimento pouco perceptíveis ao leitor. Essa propriedade aproxima a marcação digital de uma questão estudada pela esteganografia: a possibilidade de incorporar informação em um conteúdo sem alterar significativamente sua interpretação.

E se dois agentes cibernéticos pudessem incorporar sinais semelhantes em suas mensagens e evoluir esses sinais conforme o contexto de cada interação?

Não se trata de afirmar que uma marca-d'água seja uma prova de identidade, nem que ela garanta o sigilo de uma mensagem. A proposta é investigar se marcas contextuais evolutivas, associadas a contratos compartilhados, desafios e autenticação, podem contribuir para reconhecer interlocutores legítimos.

[Referência técnica](references/ai-watermarking.md).

## Internet de agentes
Imagino agentes autônomos que anunciam necessidades públicas, cooperam e reservam ações sensíveis a interlocutores autorizados. Uma interface de aplicação interpreta as intenções e mantém serviços internos não diretamente expostos. Nem todo dado precisa de sigilo; autenticidade, integridade, privacidade de metadados e autorização são questões distintas.

## Proposta
Dois agentes receberiam inicialmente um contrato privado com estruturas de mensagens, vocabulário, sinais e regras de transição, por meio offline ou canal protegido. A conversa evoluiria por estados, com diferentes dialetos, ordenações, codificações e marcas contextuais. A identidade lógica não dependeria do IP. O histórico e a autorização evoluiriam de forma controlada.

O número de 800 mil estruturas é uma hipótese de escala, não uma medida de segurança. O objetivo é investigar se o tempo necessário para aprender e explorar uma linguagem excede seu período de validade. Compreender uma comunicação não deveria ser suficiente para conseguir participar dela.

## Pesquisa e limites
Google Brain (2016), MPD (2021), Stanford/EmeCom (2022), PAuth (2026) e C2CPO (2026) oferecem precedentes distintos. Nenhum comprova a segurança de Zion. O atacante poderá aprender, modificar, retransmitir, bloquear e tentar antecipar estados. A arquitetura não pretende garantir sigilo sem criptografia, nem impedir toda interceptação. É uma hipótese aberta a colaboração e refutação experimental. Referências completas em [references](references/README.md).