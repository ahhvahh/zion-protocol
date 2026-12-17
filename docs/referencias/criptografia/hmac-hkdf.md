# HMAC e HKDF — autenticação sem cifra e derivação de chaves

Pesquisa: 17/12/2026. Primitivas simétricas consolidadas, complementares aos padrões PQC. Não são mecanismos de cifra nem assinatura de chave pública.

## Cálculo
HMAC(K,m)=H((K' XOR opad) || H((K' XOR ipad) || m)), com normalização de K ao bloco da função hash. HKDF-Extract(salt,IKM)=HMAC(salt,IKM); HKDF-Expand deriva saída usando HMAC sobre blocos anteriores, info e contador, conforme RFC 5869. SHA-256/SHA-384/SHA-512 são funções hash padronizadas. Usar chaves aleatórias de alta entropia, por exemplo 256 bits ou mais segundo política; separar finalidades/direções e verificar MAC em tempo constante. A resistência pós-quântica depende do modelo, tamanho da chave e tag; não confundir força de hash, busca de chave e falsificação. HMAC não prova qual participante do segredo emitiu a mensagem, não oculta dados e sozinho não impede replay.

## Custo
HMAC exige duas aplicações de hash; custo linear na mensagem, mais custo fixo de estados inicializados. HKDF-Extract usa um HMAC e Expand usa ceil(L/HashLen) HMACs para L bytes solicitados. Exemplo: HKDF-SHA-384 para 64 B, dois blocos de expansão mais a extração. Não encontrei nesta coleta um benchmark independente isolado de HMAC-SHA-384 comparável aos dados PQC; não inventar valores. A referência simétrica de 2026 mediu AES-256-CTR+HMAC em 241,81 Mbit/s, mas é composição completa, não throughput de HMAC isolado. Medir localmente com OpenSSL speed -hmac sha384 ou benchmarks Go crypto/hmac em mensagens de 64, 256, 1024 e 16384 B. Registrar versão, CPU, p50/p95 e ops/s.

## Aplicação
Perfil experimental com mensagens públicas autenticadas por HMAC e chaves provisionadas por mecanismo seguro. Usar proteção padronizada de contexto, sequência, identidade e expiração; comparar o protocolo evolutivo com esse controle para identificar ganho real, sem atribuir ao dialeto o ganho fornecido pelo MAC. Uma chave compartilhada comprometida invalida a autenticação correspondente. Preferir protocolo revisado para produção.

## Fontes
- [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104.html).
- [RFC 5869](https://www.rfc-editor.org/rfc/rfc5869.html).
- [RFC 4231: vetores HMAC SHA-2](https://www.rfc-editor.org/rfc/rfc4231.html).
- [Go crypto/hmac](https://pkg.go.dev/crypto/hmac), [crypto/hkdf](https://pkg.go.dev/crypto/hkdf).
- [Benchmark de composição simétrica](https://www.mdpi.com/2624-800X/6/4/106).
