# cartridge-m3g

O **3D da Nokia** (M3G, JSR-184) para os **Jogos Java** do [Cartridge](https://github.com/soujoaomoraes/Cartridge), num arquivo à parte que a pessoa põe na pasta `bios`, como uma BIOS.

*English: Nokia's M3G (JSR-184) 3D for the Cartridge app's Java games, shipped separately under the EPL-1.0. Download `cartridge-m3g.zip` from Releases and put it, unopened, in the `bios` folder inside your games folder.*

## Como usar
1. Baixe o `cartridge-m3g.zip` em [Releases](../../releases).
2. Ponha o arquivo, **sem abrir**, na pasta `bios` dentro da sua pasta de jogos do Cartridge.
3. No Cartridge, use "Procurar jogos de novo" (Configurações). Pronto: os jogos 3D da Nokia (ex.: Asphalt 3) abrem.

Sem este arquivo, os jogos Java 2D e os 3D da Sony Ericsson continuam funcionando; os 3D da Nokia mostram um aviso.

## Por que fica à parte
O código do 3D da Nokia é **EPL-1.0**, e o Cartridge é **GPLv3**. As duas licenças não deixam juntar os dois num mesmo programa distribuído. Por isso o Cartridge nunca traz nem baixa este código: quem junta as duas coisas é a pessoa, no próprio celular, o que a GPL permite.

## O que tem aqui
- `src/javax/microedition/m3g/`: as 34 classes Java do M3G.
- `cpp/m3g/`: a parte nativa (`libjavam3g.so`).
- `versao.txt`: a versão do zip. O Cartridge confere se ela é a que ele espera.
- `.github/workflows/build.yml`: compila contra o motor do Cartridge (`cartridge-j2me`, Apache-2.0, num commit fixo), gera o `m3g.dex` e a `libjavam3g.so` (arm64-v8a e x86_64, NDK fixo) e monta o zip. Numa tag `v*`, publica o zip numa Release. O mesmo commit deste repositório gera o mesmo zip (JDK, NDK, ferramentas e commit do Cartridge fixos; o `LEIA-ME.txt` cita o commit).
- **Compatibilidade:** o `m3g.dex` usa classes do motor (`Image`, `Graphics`, `ContextHolder`...). Toda segunda-feira o job `compat` compila o 3D contra o `master` do Cartridge. Se ele falhar, o motor mudou algo que o 3D usa: suba a versão (`versao.txt` aqui e `M3gModule.VERSION` no Cartridge), atualize o `CARTRIDGE_COMMIT` e publique uma tag nova.

Dentro do zip: `m3g.dex`, `lib/<abi>/libjavam3g.so`, `versao.txt`, `LICENSE` e `LEIA-ME.txt`.

## Origem e créditos
- **Código:** Copyright (c) 2003-2009 Nokia Corporation and/or its subsidiary(-ies), sob a [Eclipse Public License 1.0](LICENSE). Veio do Symbian/Qt, adaptado para Android pelo **J2ME Loader** (Nikita Shakarun, Yury Kharchenko e colaboradores): https://github.com/nikita36078/J2ME-Loader, tag `1.9.1`, commit `776f13e364380583338ce73af0bc984a7409f676` (`app/src/main/java/javax/microedition/m3g` e `app/src/main/cpp/m3g`).
- **Mudanças do Cartridge** (também EPL-1.0, marcadas com o comentário `Cartridge`):
  1. `Platform.java`: não carrega mais a `libc++_shared`, porque a `libjavam3g` é compilada com a STL estática.
  2. `cpp/Android.mk` e `cpp/Application.mk` novos: STL estática, só arm64-v8a e x86_64, Android 7.0+.
