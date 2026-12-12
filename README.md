<p align="center">
  <img src="images/banner.png" alt="JNX by Tech MeoW: pacote de desbloqueio em português, com Atmosphère, hekate e JNX Updater" width="100%">
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Versão" src="https://img.shields.io/github/v/release/MeoWDev-MOD/JNX?label=vers%C3%A3o&color=7c3aed"></a>
  <img alt="Firmware 23.6.0" src="https://img.shields.io/badge/firmware-23.6.0-22c55e">
  <a href="../../releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/MeoWDev-MOD/JNX/total?label=downloads&color=5a3cf0"></a>
  <a href="../../graphs/contributors"><img alt="Contribuidores" src="https://img.shields.io/github/contributors/MeoWDev-MOD/JNX?label=contribuidores&color=a78bfa"></a>
  <a href="../../issues"><img alt="Issues" src="https://img.shields.io/github/issues/MeoWDev-MOD/JNX?label=issues&color=c026d3"></a>
  <a href="LICENSE"><img alt="Licença GPLv3" src="https://img.shields.io/badge/licen%C3%A7a-GPLv3-2563eb"></a>
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇️ Baixar o JNX 23.6.0-0</b></a> ·
  <a href="https://techmeow.app/JNX/">Site</a> ·
  <a href="#-apoie-o-jnx">Apoiar o projeto</a> ·
  <a href="README.en.md">English</a>
</p>

O **JNX** é um pacote de desbloqueio **gratuito** para o Switch, todo em **português do Brasil**. Ele reúne o Atmosphère, o hekate e os homebrews mais usados, já configurados, com um menu de início simples e o **JNX Updater** para manter tudo em dia pelo próprio console.

> **Pacote gratuito.** Se você pagou por ele, você foi enganado.

## ✨ Destaques

| Destaque | O que muda para você |
|---|---|
| 💬 **Tudo em português** | Menus do hekate, do JNX Updater e dos apps do pacote em português do Brasil. |
| ✅ **Firmware 23.6.0** | Atmosphère 1.12.3 e hekate 6.5.6, com a emuNAND iniciando no 23.6.0. |
| 🔄 **JNX Updater** | Atualiza o pacote e instala traduções, mods e mais de 60 ferramentas pelo console. |
| 🎮 **Controle de PS5** | O app Control PS-5 libera gatilhos adaptáveis, luz e vibração do DualSense. |
| 🧭 **Menu simples** | Ao ligar, só duas opções: **Desbloqueado** e **Sistema Original**. |
| 🛡️ **Sem pirataria** | Não traz chaves, firmwares, jogos nem ROMs. |

## 📥 Instalação

### Primeira instalação

> ⚠️ Formatar apaga tudo o que está no cartão. Se ele já tem uma emuNAND, saves ou fotos, copie tudo para o computador antes.

1. **Formate o cartão microSD em FAT32.** No Windows, cartões acima de 32 GB não aparecem com essa opção: use um programa como o GUIFormat ou a ferramenta de partição do próprio hekate (aba **Ferramentas**).
2. Baixe o `JNX-23.6.0-0.zip` em [**Releases**](../../releases/latest) e **extraia todo o conteúdo na raiz do cartão**. As pastas `atmosphere`, `bootloader`, `switch` e as outras ficam direto no cartão, e não dentro de outra pasta.
3. Coloque o cartão no console e inicie o `payload.bin` (pelo modchip ou pelo modo RCM).
4. No hekate, escolha **Desbloqueado** (usa a emuNAND, uma cópia do sistema no cartão, e protege o sistema original) ou **Sistema Original**.
5. Ainda não tem emuNAND? Faça um backup da NAND e crie a emuNAND em **hekate › Opções do emuMMC › Criar emuMMC**.
6. Deixe o console em **Português (Brasil)**: os homebrews seguem o idioma do sistema.

### Já usa o JNX?

Abra o **JNX Updater**, vá na aba **Pacote JNX**, toque primeiro em **Atualizar o JNX Updater** e depois atualize o pacote. Vai mudar de firmware? Atualize **o pacote antes**.

## 📦 O que vem no pacote

| Categoria | Programas |
|---|---|
| **Sistema** | Atmosphère 1.12.3 · hekate 6.5.6 com Nyx em português · sys-patch |
| **Apps da Tech MeoW** | JNX Updater 3.8.3 · Control PS-5 1.2.0 · MeoWGuard |
| **Instalar e gerenciar** | DBI (em português) · Sphaira · Goldleaf · LiteFoil · AIO Switch Updater · NX-Shell · Nexus Manager · haze |
| **Saves, cheats e amiibo** | JKSV · Checkpoint · EdiZon · emuiibo · AmiiboGenerator |
| **Controles e streaming** | Mission Control 0.16.2 · sys-con · Moonlight · SysDVR |
| **Overlays** | Ultrahand · Status Monitor · sys-clk · Fizeau · NX-FanControl · MasterVolume |
| **Utilitários** | Daybreak · Akira · NX-Activity-Log · Linkalho · Switch Themes Installer · NX-Region-Manager · HekateToolbox · TegraExplorer |

## ⚠️ Antes de usar

- **Firmware:** atualize o JNX primeiro e só depois o firmware do console.
- **Temas:** remova os temas instalados (pelo Switch Themes Installer) antes de mudar de firmware.
- **Online:** use a emuNAND para homebrews. Usar o console desbloqueado online pode levar a banimento.
- **Garantia:** modificar o console pode anular a garantia.

## 🛡️ Aviso legal

O JNX é **livre de pirataria**: não contém chaves, firmwares, jogos, ROMs nem qualquer arquivo protegido por direitos autorais. Use os programas só com jogos e arquivos que são seus e apoie os desenvolvedores comprando os jogos. O projeto não é afiliado à Nintendo. Leia o [AVISO_LEGAL.txt](AVISO_LEGAL.txt).

## 🙏 Créditos e licença

Todos os componentes são projetos de terceiros, cada um com seu autor e sua licença, e o crédito pertence a eles. Se um autor pedir a remoção de um arquivo, ele será removido.

O JNX é distribuído sob a licença [GPLv3](LICENSE). Cada programa incluído no pacote continua com a licença do seu próprio autor, e a GPLv3 não dá direito de usar o nome e o logo da Tech MeoW.

## 💜 Apoie o JNX

O JNX é e vai continuar gratuito. Se o pacote foi útil para você de alguma forma, considere fazer uma doação para apoiar o nosso trabalho. Qualquer valor ajuda a manter o projeto. Muito obrigado!

<p align="center">
  <img src="images/pix.png" width="280" alt="QR Code Pix para doar à Tech MeoW">
  <br>
  <sub>Abra o app do seu banco, escolha <b>Pix › Pagar com QR Code</b> e aponte a câmera.</sub>
</p>

---

<p align="center"><sub>Feito com 💜 pela <a href="https://techmeow.app/">Tech MeoW</a> · MeoWDev MOD</sub></p>
