# Segurança e verificação de downloads

## Fonte oficial

Os arquivos de instalação devem ser obtidos somente pela página de Releases deste repositório:

https://github.com/ManoXande/FFX-2-Traducao-PT-BR/releases

Arquivos obtidos em outros lugares, inclusive cópias anexadas em comentários, não são distribuídos pelo projeto.

## Verificação SHA-256

Cada Release deve informar:

- nome exato do arquivo;
- tamanho;
- hash SHA-256;
- data de compilação;
- versão do External File Loader incluída.

No Windows, o hash pode ser conferido pelo PowerShell:

```powershell
Get-FileHash ".\FFX2-Traducao-PTBR-Setup.exe" -Algorithm SHA256
```

No Linux ou Steam Deck:

```bash
sha256sum FFX-2-Traducao-PT-BR-v1.2.1.zip
```

Não execute o arquivo se o resultado não for idêntico ao publicado na Release oficial.

## SmartScreen e assinatura digital

O instalador ainda não possui assinatura digital. Por isso, o Windows pode exibir um aviso do SmartScreen. A ausência de assinatura não comprova que um arquivo seja seguro.

Antes de executar:

1. confirme que o download veio da Release oficial;
2. verifique o hash SHA-256;
3. prefira a instalação manual pelo ZIP caso não queira executar um instalador não assinado.

## Alertas de antivírus

O pacote contém DLLs que o jogo carrega ao iniciar (`dinput8.dll` e o External File Loader), e o instalador não é assinado. Antivírus que usam heurística podem sinalizar arquivos com essas características.

Se receber um alerta:

1. confira se o hash SHA-256 é o publicado na Release;
2. pesquise esse hash no [VirusTotal](https://www.virustotal.com/) e avalie o resultado;
3. na dúvida, não execute e abra uma Issue com o nome do antivírus e o da detecção.

Um resultado limpo reduz o risco, mas não é garantia absoluta de segurança.

## Comportamento esperado

O instalador:

- tenta localizar a biblioteca da Steam;
- valida a presença de `FFX-2.exe` e `FFX2_Data.vbf`;
- adiciona os arquivos do loader e da tradução à pasta do jogo;
- cria uma entrada de desinstalação no Windows;
- não deve substituir `FFX2_Data.vbf`.

## Reporte responsável

Não publique dados pessoais, chaves, credenciais ou arquivos do jogo ao relatar um problema. Abra uma Issue com:

- sistema operacional;
- versão do pacote;
- origem do download;
- hash SHA-256 do arquivo;
- mensagem de erro;
- trecho relevante de `hook.log`, removendo caminhos ou dados pessoais.

Problemas críticos de segurança devem ser descritos de forma objetiva, sem anexar arquivos proprietários do jogo.
