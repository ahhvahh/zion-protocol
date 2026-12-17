# HQC — KEM baseado em códigos (em padronização)

Pesquisa: 17/12/2026. Hamming Quasi-Cyclic, selecionado pelo NIST em 11/03/2025 como alternativa matemática a ML-KEM, que permanece a opção geral recomendada. Não há padrão final NIST confirmado nesta pesquisa.

## Fundamento
Códigos corretores de erros e problema de decodificação por síndrome quasi-cíclica (QCSD). Em representação esquemática no anel binário R=F2[X]/(X^n−1), s=x+h·y, com x,y esparsos. O encapsulamento usa aleatoriedade esparsa, mistura de mensagem codificada e erros; decapsulamento usa relações algébricas para recuperar palavra ruidosa e decodificar, com transformação KEM e tratamento de falhas definidos na versão da especificação. Multiplicações polinomiais binárias e correção de erros dominam custo. Não implementar com o resumo.

## Medições do candidato
PQShield NIST Signatures Zoo, HQC v5.1.0, AWS c8i.4xlarge, 12/11/2026:
| Conjunto | Categoria pretendida | Pública B | Ciphertext B | KeyGen µs | Encaps µs | Decaps µs |
|---|---:|---:|---:|---:|---:|---:|
| HQC-128 | 1 | 2241 | 4433 | 19,0 | 35,7 | 87,5 |
| HQC-192 | 3 | 4514 | 8978 | 42,8 | 81,6 | 191,0 |
| HQC-256 | 5 | 7237 | 14421 | 83,9 | 162,6 | 377,6 |
Dados referem-se à versão candidata, podem mudar. O relatório documenta ajuste de pesos e análise de falhas em 2026, reforçando a necessidade de acompanhar o padrão. Não comparar diretamente com M4 Max. O tamanho do tráfego tende a ser maior que ML-KEM.

## Evidência e decisão
Avaliação pública NIST e seleção são relevantes, mas não equivalem a padrão final ou certificado de produto. Manter em pesquisa; reavaliar após norma final e implementação validada.

## Fontes
- [NIST: seleção do HQC](https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption).
- [Projeto HQC](https://pqc-hqc.org/).
- [PQShield benchmarks HQC](https://pqshield.github.io/nist-sigs-zoo/schemes/hqc/) — dados numéricos atribuídos a Thom Wiggers/PQShield, CC BY-SA 4.0 conforme página.
- [NIST processo](https://csrc.nist.gov/projects/post-quantum-cryptography/post-quantum-cryptography-standardization).
