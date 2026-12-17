# SLH-DSA — assinaturas baseadas em hash (FIPS 205)

Pesquisa: 17/12/2026. Alternativa de assinatura a reticulados, derivada de SPHINCS+. Stateless: não exige contador persistente de folhas como XMSS/LMS. Não é cifra de conteúdo.

## Cálculo
Usa funções hash parametrizadas SHA2 ou SHAKE, FORS (árvores de autenticação para revelar seletivamente segredos associados ao digest), WOTS+ (cadeias de hash) e hipertree de Merkle. Conceitualmente uma cadeia WOTS+ aplica F repetidamente a um segredo, e um nó interno da árvore é H(filho esquerdo || filho direito), com endereçamento, domínio e chaves conforme FIPS 205. A assinatura inclui randomizador, elementos FORS, assinaturas WOTS+ e caminhos de autenticação. O verificador reconstrói a raiz e compara à chave pública. A prova de segurança depende de propriedades das funções hash e hipóteses/modelos descritos no estudo SPHINCS+; não é segurança absoluta.

## Parâmetros (SHA2 e SHAKE têm os mesmos tamanhos)
| Conjunto | Categoria | Pública B | Privada B | Assinatura B |
|---|---:|---:|---:|---:|
| 128s | 1 | 32 | 64 | 7856 |
| 128f | 1 | 32 | 64 | 17088 |
| 192s | 3 | 48 | 96 | 16224 |
| 192f | 3 | 48 | 96 | 35664 |
| 256s | 5 | 64 | 128 | 29792 |
| 256f | 5 | 64 | 128 | 49856 |

s privilegia tamanho de assinatura, f velocidade de assinatura. Custo dominado pelo número de chamadas de hash e pelas alturas das árvores.

## Medições
QNSI, M4 Max, liboqs 0.16.0, 03/12/2026, 177 B, 10–25 iterações, p50:
| Variante | KeyGen ms | Sign ms | Verify ms |
|---|---:|---:|---:|
| SHA2-128f | 0,485 | 11,45 | 0,708 |
| SHA2-256f | 1,88 | 38,41 | 1,04 |
Em estudo de 2026 (Computers 15(11),858, seção 6.4), SLH-DSA-SHA2-128s padronizado teve assinatura média de 996,9 ms (mediana 852,2; p95 1571,6), Xeon Broadwell 2,20 GHz, 2 vCPU, Python 3.13, liboqs 0.16.0, 30 repetições. Não comparar diretamente f em Apple com s em Xeon. Benchmark de candidato SPHINCS+ anterior não é equivalente ao padrão final.

## Uso
Boa alternativa para assinatura esporádica de contratos, firmware e artefatos de longa duração, quando tamanho e custo são aceitáveis. Para desafios frequentes, priorizar ML-DSA ou MAC em sessão autenticada; medir. OpenSSL 3.5 suporta SLH-DSA; certificado CMVP 5586 inclui algoritmos PQC em modo aprovado. O certificado não abrange automaticamente a aplicação Zion.

## Fontes
- [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final).
- [The SPHINCS+ Signature Framework, 2019](https://eprint.iacr.org/2019/1086) — redução de segurança e parametrização.
- [QNSI](https://qnsi.heossi.com/benchmarks).
- [Computers 15(11), 858](https://www.mdpi.com/2073-431x/15/11/858).
- [OpenSSL / CMVP 5586](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5586).
