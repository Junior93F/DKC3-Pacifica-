# DKC3 Pacifica (SNES)

Hack de *Donkey Kong Country 3: Dixie Kong's Double Trouble!* (SNES) que traz para o jogo original o mundo **Pacifica**, exclusivo da versão de Game Boy Advance.

Este repositório contém **apenas o patch**. Nenhuma ROM é distribuída aqui: você precisa da sua própria cópia do jogo.

## O que tem na versão 1.0

- O mundo Pacifica no mapa, com acesso pelo lago do noroeste (depois de conseguir o Turbo Ski).
- As seis fases do mundo: Dingy Drainpipe, Stormy Seas, Sunken Spruce, Cliffside Blast, Ripcurl Reef e Surf's Up.
- O chefe Barbos em Pacifica e o Kroctopus no lugar dele em Razor Ridge, como no GBA.
- Moedas bônus, moedas DK e contas dos irmãos ursos ajustadas para as fases novas.

## Como aplicar

1. Tenha a ROM original **Donkey Kong Country 3 (USA)**, **sem cabeçalho**, com exatamente **4.194.304 bytes** (4 MB).
   - CRC32: `340F23E5`
   - MD5: `b13d0bd9663f62fec88d0dcf7155dc59`
   - SHA-1: `b8f782068f5745c787e96caf968260d51bfe872c`
2. Aplique `DKC3-Pacifica-v1.0.ips` com um aplicador de IPS (Floating IPS, Lunar IPS ou similar).
3. O resultado tem 6 MB.
   MD5 da ROM com o patch: `b4032e8dbbf2c384868573f0a292e5f9`

Se o CRC32 ou o MD5 da sua ROM original for diferente, o patch não vai funcionar direito.

### Se a sua ROM tiver cabeçalho

Algumas cópias da ROM têm um cabeçalho extra de 512 bytes, que vem das copiadoras antigas. Dá para reconhecer pelo tamanho: **4.194.816 bytes** em vez de 4.194.304.

Com esse cabeçalho, o patch é aplicado no lugar errado e o jogo sai estragado. Nem sempre o aplicador avisa.

Antes de aplicar, tire os primeiros 512 bytes da ROM. Use uma ferramenta que remova o cabeçalho de ROMs de SNES ou um editor hexadecimal. Depois confira se o CRC32 ou o MD5 bate com os valores acima.

## Onde foi testado

Emulador Mesen 2. Ainda não há confirmação completa em console real.

## Avisos

- Projeto de fã, sem fins lucrativos, sem relação com a Nintendo ou a Rare.
- *Donkey Kong Country* e seus personagens pertencem aos respectivos donos.
- Feito sobre o [disassembly do DKC3](https://github.com/BlueImp78/DKC3-Disassembly).
