# Criptografia pós-quântica — pesquisa técnica do Zion Protocol

**Revisão: 17/12/2026.** Objetivo: selecionar primitivas maduras e controles para comparar a hipótese de comunicação evolutiva com segurança convencional, inclusive se a confidencialidade for comprometida. PQC é criptografia resistente à ameaça quântica que roda em computadores convencionais; QKD é outra tecnologia. Não há garantia absoluta de resistência a ataques futuros.

## Recomendação
Para transporte de produção, priorizar TLS 1.3 autenticado com grupo híbrido X25519MLKEM768 e AES-256-GCM quando suportado e permitido pela política; garantir a autenticação pós-quântica quando o modelo incluir adversário quântico ativo. Para margem adicional testar ML-KEM-1024 e ML-DSA-87 em protocolos/implementações compatíveis; não criar combinação TLS proprietária. ML-DSA-65 é a primeira opção de assinatura de contratos para avaliação; SLH-DSA é alternativa baseada em hash para assinaturas pouco frequentes. Para comunicação pública, HMAC com chave segura pode autenticar sem cifrar. O Zion continua experimental e não está autorizado para produção.

## Índice
| Documento | Finalidade | Maturidade |
|---|---|---|
| [ML-KEM](ml-kem.md) | KEM de reticulados, 512/768/1024 | FIPS 203 final |
| [ML-DSA](ml-dsa.md) | Assinaturas de reticulados, 44/65/87 | FIPS 204 final |
| [SLH-DSA](slh-dsa.md) | Assinaturas stateless de hash | FIPS 205 final |
| [AES-256-GCM](aes-256-gcm.md) | AEAD simétrica | FIPS 197 / SP 800-38D |
| [ChaCha20-Poly1305](chacha20-poly1305.md) | AEAD alternativa | RFC 8439 |
| [FN-DSA/Falcon](fn-dsa-falcon.md) | Assinatura compacta | FIPS 206 em desenvolvimento |
| [HQC](hqc.md) | KEM de códigos | Selecionado, norma pendente |
| [HMAC/HKDF](hmac-hkdf.md) | Autenticação sem cifra e derivação | RFC 2104/5869 |
| [TLS híbrido](tls-hibrido.md) | Perfil interoperável para transporte | Adoção em Go/OpenSSL/Cloudflare |
| [QKD](qkd.md) | Distribuição física quântica | Não escolhida para MVP |

Escopo: os principais padrões PQC gerais finalizados e candidatos NIST selecionados, mais primitivas e perfis úteis ao Zion. Não é inventário exaustivo de algoritmos experimentais (FrodoKEM, Classic McEliece, XMSS/LMS e outros ficam para revisão futura).

## Comparação de tamanho e desempenho
Dados abaixo são publicados externamente, não medidos por Zion. QNSI, 03/12/2026, Apple M4 Max, liboqs 0.16.0, medianas em microssegundos; 500 iterações por KEM; 100–200 ML-DSA e 10–25 SLH-DSA, mensagem de 177 bytes.
| Primitiva | Categoria NIST | Pública B | Ciphertext/assinatura B | Gerar µs | Encapsular/assinar µs | Desencapsular/verificar µs |
|---|---:|---:|---:|---:|---:|---:|
| ML-KEM-512 | 1 | 800 | 768 | 6 | 7 | 7 |
| ML-KEM-768 | 3 | 1184 | 1088 | 9 | 10 | 11 |
| ML-KEM-1024 | 5 | 1568 | 1568 | 14 | 15 | 16 |
| ML-DSA-44 | 2 | 1312 | 2420 | 21 | 44 | 19 |
| ML-DSA-65 | 3 | 1952 | 3309 | 43 | 66 | 32 |
| ML-DSA-87 | 5 | 2592 | 4627 | 60 | 94 | 55 |
| SLH-DSA-SHA2-128f | 1 | 32 | 17088 | 485 | 11450 | 708 |
| SLH-DSA-SHA2-256f | 5 | 64 | 49856 | 1880 | 38410 | 1040 |

[Fonte QNSI](https://qnsi.heossi.com/benchmarks), commit informado 468e5c095d1e. Benchmark de fornecedor, não auditoria independente; conferir reprodução. Tempos não representam handshake nem segurança. Em outro estudo (Xeon Broadwell 2,20 GHz, liboqs 0.16.0) os perfis ML-KEM + ML-DSA de categorias 1/3/5 somaram 0,42/0,66/0,96 ms; SLH-DSA-SHA2-128s assinou em média 996,9 ms ([Computers 15(11),858, seção 6.4](https://www.mdpi.com/2073-431x/15/11/858)). Diferenças de variante e ambiente impedem comparação direta.
AES-256-GCM: 913,76 Mbit/s e ChaCha20-Poly1305: 596,60 Mbit/s no mesmo estudo simétrico de 2026, i5-1135G7 com AES-NI ([fonte](https://www.mdpi.com/2624-800X/6/4/106)). Throughput simétrico não é equivalente a ops/s de KEM/assinatura.

## Evidência e limites
- NIST publicou FIPS 203/204/205 em 13/08/2024, após processo público iniciado em 2016. Categorias são classes de referência de custo de ataque, não previsão de horas de quebra.
- [SP 800-227](https://csrc.nist.gov/pubs/sp/800/227/final) (2025) orienta uso de KEMs. [NIST PQC](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography) descreve migração. Não confundir redução matemática condicional com comprovação absoluta ou conformidade de código.
- OpenSSL FIPS Provider 3.5.9, [CMVP #5586](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5586), validação 13/11/2026, modo aprovado e ambientes especificados. Não estende certificação ao aplicativo.
- [Go 1.24](https://go.dev/doc/go1.24) e [Cloudflare](https://developers.cloudflare.com/ssl/post-quantum-cryptography/) documentam suporte/adopção híbrida. [Microsoft CNG/SymCrypt](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/cryptography-certificate-mgmt) suporta ML-KEM e ML-DSA. [Microsoft Research](https://www.microsoft.com/en-us/research/blog/verifying-rust-cryptography-in-symcrypt-from-standards-to-code/) descreve verificação de código. Adoção e validação têm escopos distintos.
- HQC e FN-DSA são candidatos em padronização segundo [NIST](https://csrc.nist.gov/projects/post-quantum-cryptography/post-quantum-cryptography-standardization). Não tratá-los como FIPS final.
- RSA, DH clássico, ECDH e ECDSA isolados não são escolhas resistentes a Shor. AES-256 oferece margem simétrica, mas não elimina riscos de implementação e distribuição de chaves.

## Protocolo de benchmark Zion (a executar)
1. Fixar hardware, OS, compilador, biblioteca/versão, flags, CPU e tamanhos de mensagens. Registrar código, scripts e sementes de simulação; nunca segredos.
2. Medir keygen, encaps/decaps e sign/verify separadamente; p50/p95/p99, ops/s, ciclos, memória e bytes na rede. 5 aquecimentos e pelo menos 1000 repetições rápidas; definir amostragem adequada para operações lentas.
3. Medir AES-GCM/HMAC/ChaCha com 64 B, 1 KiB, 16 KiB, 1 MiB; throughput = bytes / tempo; não extrapolar a partir de pico.
4. Medir TLS clássico, híbrido e perfil Zion no mesmo laboratório, com mesma política de bloqueio, autorização e hardware; testar perda e latência de rede. Separar comprometimento de confidencialidade, autenticação e endpoint.
5. Usar vetores oficiais, testes de interoperabilidade, rejeição de mensagens inválidas e bibliotecas atualizadas; não implementar criptografia a partir dos resumos matemáticos. A liboqs é ferramenta de prototipagem, não certificação automática. Não executar experimentos contra terceiros.

Nenhum benchmark próprio ou código criptográfico foi executado nesta revisão. Ver [plano experimental](../../experiments.md) e [bibliografia geral](../../references/README.md).
