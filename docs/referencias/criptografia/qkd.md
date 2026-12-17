# QKD — distribuição quântica de chaves (comparação conceitual)

Pesquisa: 17/12/2026. Não é algoritmo PQC executado somente em software. Requer canal e equipamento quântico; não é indicado para o MVP Zion.

## Fundamento
Protocolos como BB84 utilizam estados quânticos em bases incompatíveis, medição, comparação de bases por canal clássico autenticado, estimação de erro, correção e amplificação de privacidade. Em implementação ideal, a segurança pode ser demonstrada sob hipóteses físicas e de dispositivo explícitas; imperfeições, canais laterais, disponibilidade e autenticação são problemas reais. QKD não autentica por si só o interlocutor. A chave produzida pode alimentar uma cifra simétrica.

## Desempenho
Métrica apropriada é taxa líquida de bits secretos por segundo em dada distância, perdas, taxa de erro e equipamento; não latência de KeyGen em CPU. Não foi obtido um benchmark de equipamento comparável nesta coleta, nem se supõe taxa universal. Antes de considerar QKD, exigir curva de taxa/distância, segurança composável, custo de equipamento e modelo de autenticação. NSA publicou orientação em 2026 desaconselhando QKD para sistemas nacionais de segurança enquanto suas limitações não forem resolvidas; isso não significa impossibilidade de toda aplicação.

## Fontes
- [NIST: What Is Quantum Cryptography?](https://www.nist.gov/cybersecurity-and-privacy/what-quantum-cryptography).
- [NSA: limitações de QKD e QC (2026)](https://www.nsa.gov/Cybersecurity/Post-Quantum-Cryptography-Resource-Hub/Article-Display/Article/4616320/quantum-cryptographic-solutions-are-limited-compared-to-post-quantum-algorithms/).
