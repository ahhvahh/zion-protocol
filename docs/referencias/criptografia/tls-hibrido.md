# TLS 1.3 híbrido — X25519MLKEM768

Pesquisa: 17/12/2026. Perfil inicial recomendado para comparação com o Zion Protocol; não inventar um combinador criptográfico próprio.

## Cálculo e garantias
O grupo híbrido realiza ECDH X25519 (problema do logaritmo discreto em curva elíptica) e ML-KEM-768 (MLWE). Os segredos compartilhados alimentam a derivação de chaves do TLS segundo a especificação do grupo e o key schedule HKDF do TLS 1.3. O objetivo da composição é preservar segurança de estabelecimento de chaves se pelo menos um componente continuar seguro, sob as hipóteses do protocolo. Não equivale a somar bits de segurança. X25519 isolado é vulnerável a Shor em computador quântico suficientemente capaz. Usar implementação interoperável, não montar primitivas manualmente.

Tamanhos brutos do grupo: cliente 32 + 1184 = 1216 B; servidor 32 + 1088 = 1120 B. Total 2336 B, sem framing, certificados ou cabeçalhos. TLS negocia separadamente assinatura/certificado e AEAD. Usar autenticação de ambas as partes quando exigido, validação de cadeia/identidade, política sem fallback silencioso e desabilitar 0-RTT para comandos não idempotentes. Uma troca de chaves híbrida não transforma automaticamente assinaturas RSA/ECDSA em pós-quânticas. Para resistir a MITM quântico ativo, a autenticação também deve ser resistente (por exemplo ML-DSA em configuração suportada e validada, ou mecanismos simétricos padronizados com segredo previamente provisionado).

## Evidência de produção e desempenho
Go 1.24 introduziu X25519MLKEM768 em crypto/tls por padrão quando CurvePreferences é nil. OpenSSL 3.5 LTS inclui suporte a ML-KEM, ML-DSA e SLH-DSA. Cloudflare documenta implantação de X25519MLKEM768 em TLS e IPsec e autenticação ML-DSA em cenários específicos de origem. Isso comprova adoção de componentes, não valida o protocolo experimental Zion.
Estudo A Systems-Level Performance Study of Post-Quantum TLS with ML-KEM and ML-DSA in Modern OpenSSL (Information 17(11),1098, 2026) relata aumento mediano de TTFB de 6,5–7,5% com OpenSSL 3.4.1 e 1,2–1,3% com 3.5.0, em suas condições, para X25519MLKEM768 vs TLS clássico. TTFB inclui rede e processamento, não apenas operações matemáticas; consultar metodologia do estudo antes de transferir resultados. Benchmarkar separadamente handshake completo, retomada, RTT, MTU, certificados e tráfego de aplicação.

## Validação de produção
O certificado NIST CMVP #5586, emitido em 13/11/2026, é do OpenSSL FIPS Provider 3.5.9, nível 1, em modo aprovado e condições do certificado. Confirmar lista de algoritmos, ambientes, versões, patches e política de segurança. FIPS 140-3 não certifica o sistema completo, e usar OpenSSL genérico não torna uma aplicação validada. Manter versões corrigidas; verificar tratamento de CVEs. Go é candidato ao MVP; não presumir certificação de toda versão/build de Go.
## Referências
- [Go 1.24](https://go.dev/doc/go1.24), [crypto/tls](https://pkg.go.dev/crypto/tls).
- [OpenSSL 3.5 LTS](https://openssl-library.org/post/2025-04-08-openssl-35-final-release/index.html).
- [CMVP 5586](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5586), [comunicado OpenSSL](https://openssl-corporation.org/blog/fips-provider-3-5-9-validated-post-quantum-included.html), [política CVEs](https://openssl-library.org/news/fips-cve/).
- [Cloudflare TLS](https://developers.cloudflare.com/ssl/post-quantum-cryptography/), [IPsec](https://blog.cloudflare.com/post-quantum-ipsec/), [ML-DSA na origem](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-to-origin/).
- [Estudo de desempenho TLS](https://www.mdpi.com/2078-2489/17/11/1098).
- [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446.html), [RFC 7748](https://www.rfc-editor.org/rfc/rfc7748.html), [RFC 9958: PQC for Engineers](https://www.rfc-editor.org/info/rfc9958/), [NIST SP 800-227](https://csrc.nist.gov/pubs/sp/800/227/final).
