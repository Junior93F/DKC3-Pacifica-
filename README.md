# DKC3 Pacifica · SNES

**Beta pública 3.2** · [Página de lançamento](https://github.com/Junior93F/DKC3-Pacifica-/releases/tag/beta-3.2) · [Walkthrough de 105% em português e inglês](https://github.com/Junior93F/DKC3-Pacifica-/releases/download/beta-3.2/DKC3-Pacifica-Walkthrough-Banana-Birds.html)

Este projeto de Jooj93 traz o mundo **Pacifica** do Game Boy Advance para *Donkey Kong Country 3* no Super Nintendo. Depois de vencer Mekanos, procure a entrada no lago a noroeste do mapa. Explore seis fases, enfrente Barbos em Pacifica e encontre Kroctopus em Razor Ridge.

## Escolha uma edição

As duas edições têm as mesmas fases e correções. A diferença está na trilha de **Stormy Seas**.

| Download | Música em Stormy Seas | CRC32 do jogo após aplicar o patch |
| --- | --- | --- |
| [GBA Music · ZIP](https://github.com/Junior93F/DKC3-Pacifica-/releases/download/beta-3.2/DKC3-Pacifica-public-beta3.2-GBA-music.zip) | Adaptação da faixa do GBA | `0FA1AC40` |
| [SNES Music · ZIP](https://github.com/Junior93F/DKC3-Pacifica-/releases/download/beta-3.2/DKC3-Pacifica-public-beta3.2-SNES-music.zip) | Lakeside Limbo do SNES | `062249B3` |

Cada ZIP inclui o patch BPS, o `README.txt` em inglês e o guia interativo. **Nenhuma ROM está incluída.**

*English · Choose one ZIP above. Both editions include English installation instructions and an offline walkthrough in English and Brazilian Portuguese. Apply the BPS patch to a clean, unheadered USA 1.0 ROM.*

## Beta 3.2 · Correção do girocóptero

Agora você pode **entrar em Pacifica com o girocóptero**. Com o mundo liberado, sobrevoe a bandeira no mapa principal. Quando o nome de Pacifica aparecer, pressione **B** para pousar e entrar. Ao sair, você volta ao mapa no girocóptero.

Essa é a única mudança em relação à Beta 3.1. Obrigado a quem relatou o problema!

**Para continuar um jogo salvo na Wrinkly na 3.1**, faça uma cópia do save. Se o emulador identificar os saves pelo nome do jogo, dê à cópia o nome da nova ROM, mantendo a extensão do save. A compatibilidade com estados instantâneos do emulador não foi verificada.

*English · Once Pacifica is unlocked, hover over its flag in the Gyrocopter. When the world name appears, press **B** to land and enter. You'll return to the Gyrocopter when you leave. In-game saves from 3.1 still work. Back up your save before switching.*

A [Beta 3.1](https://github.com/Junior93F/DKC3-Pacifica-/releases/tag/beta-3.1) continua disponível para download.

### Já incluído na Beta 3.1

- Se você vencer o Barão K. Rool com um só Kong, o parceiro volta e se junta ao grupo no Kastle KAOS.
- A parte inferior do KAOS aparece inteira durante a reunião.
- As fotos da Wrinkly, do Cranky e do Swanky recuperam os detalhes da imagem em sépia.

## Como jogar

1. Extraia o ZIP escolhido e faça uma cópia de segurança dos seus saves.
2. Confira sua cópia original de *Donkey Kong Country 3 – Dixie Kong’s Double Trouble!* para SNES, edição **USA 1.0 (En, Fr), sem cabeçalho**. Os valores esperados estão na tabela abaixo.
3. Abra o Floating IPS (Flips) ou outro aplicador de BPS. Escolha **Apply Patch**, selecione o arquivo `.bps` e, em seguida, a ROM original.
4. Salve o resultado com um novo nome e abra o arquivo no emulador. O tamanho esperado é de 6.291.456 bytes. Confira o CRC32 da edição escolhida na tabela de downloads.

| ROM original | Valor esperado |
| --- | --- |
| Tamanho | 4.194.304 bytes |
| CRC32 | `448EEC19` |
| MD5 | `120abf304f0c40fe059f6a192ed4f947` |
| SHA-1 | `d737e90d91dba8620fd5c2985eb6ff2cda7f23f9` |

Se o arquivo tiver 4.194.816 bytes, use uma ferramenta de remoção de cabeçalho de SNES e confira o CRC32 novamente. **Mesmo se você já jogou a Beta 3.1, aplique a 3.2 à ROM original limpa.** A instalação usa um único patch.

## Walkthrough e lista de progresso

Abra o [walkthrough em HTML](https://github.com/Junior93F/DKC3-Pacifica-/releases/download/beta-3.2/DKC3-Pacifica-Walkthrough-Banana-Birds.html) no navegador depois de baixá-lo ou extraí-lo do ZIP. O guia funciona offline, contém spoilers e permite alternar entre PT-BR e inglês.

O guia mostra as moedas DK, as salas de bônus, os chefes e os 17 Banana Birds. As metas são 103% no modo normal, 104% em HARDR e 105% em TUFST. Use o mesmo navegador e mantenha o arquivo no mesmo local para conservar as marcações da lista. Elas são independentes do save do jogo.

## Testes e relatos

A mudança do girocóptero foi conferida no Mesen 2. O encerramento e as fotos foram conferidos na Beta 3.1, no Mesen 2.2.1 e no Snes9x. A validação em console real ainda está pendente. Há um relato de partes do Kracka que persistem na tela após a explosão em Stormy Seas no SNES real.

[Relate um problema](https://github.com/Junior93F/DKC3-Pacifica-/issues) com a edição usada, emulador e versão ou modelo de console, fase, Kongs presentes e passos para reproduzir. Uma imagem ou um vídeo ajuda.

## Créditos

Projeto de fã, sem fins lucrativos e sem vínculo com a Nintendo ou a Rare. Donkey Kong Country e seus personagens pertencem aos respectivos titulares. O mapa de Pacifica foi adaptado da arte de izzyvicious, com caminhos e detalhes retrabalhados para o projeto. A base técnica é a [desmontagem de DKC3 por BlueImp78](https://github.com/BlueImp78/DKC3-Disassembly).
