# BlackPill STM32F411: placa de desenvolvimento no Altium

Esta é a minha versão da **BlackPill**, uma placa de desenvolvimento com o **STM32F411CEU6**, projetada do zero no **Altium Designer** a partir da BlackPill v3.0 da WeAct Studio. O repositório guarda a versão final, já com as correções feitas ao longo da disciplina.

> Projeto desenvolvido na disciplina 1ELE909/2ELE922 da Universidade Estadual de Londrina (UEL), em 2026.

## A placa

- **Microcontrolador STM32F411CEU6** (Cortex-M4 com FPU, 512 KB de Flash, UFQFPN48)
- **USB-C** (GCT USB4215-03-A) para alimentação e USB nativo
- **Regulador LDO de 3,3 V** (Diodes AP7343D), o mesmo da BlackPill v3.0
- **Cristal de 25 MHz** para o clock principal e **cristal de 32,768 kHz** para o RTC
- **Memória Flash SPI** de 32 Mbit (Winbond W25Q32JV), no lado de baixo da placa
- **Três botões táteis**, como os BOOT0, NRST e KEY da BlackPill original, e **LEDs azul e vermelho**
- **Duas barras de 20 pinos** no formato padrão da BlackPill e um **conector SWD** de 4 pinos
- **PCB de 4 camadas**, com passivos 0402

Os componentes custam cerca de **US$ 15 por placa** na Digi-Key (42 peças, 25 itens diferentes), segundo a BOM do projeto.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [`Bluepill/`](Bluepill) | Projeto do Altium: esquemático, PCB, bibliotecas e modelos 3D |
| [Gerber](<Bluepill/Project Outputs for Bluepill/Gerber>) e [NC Drill](<Bluepill/Project Outputs for Bluepill/NC Drill>) | Arquivos de fabricação |
| [Pick and Place](<Bluepill/Project Outputs for Bluepill/Pick Place>) | Posição dos componentes para a montagem |
| [BOM](<Bluepill/Project Outputs for Bluepill/BOM>) | Lista de materiais com preços da Digi-Key e no formato da JLCPCB |

A pasta do projeto se chama `Bluepill` porque o arquivo base da disciplina veio com esse nome, mas a placa é a BlackPill (STM32F411). O nome ficou como está para não quebrar os caminhos do projeto no Altium.

## Créditos e referências

- Baseado na BlackPill v3.0 da [WeAct Studio](https://github.com/WeActStudio/WeActStudio.MiniSTM32F4x1)
- Pinagem e esquemático de referência: [Adafruit](https://www.adafruit.com/product/4877) e [DeepBlue Embedded](https://deepbluembedded.com/stm32f411-black-pill-board-pinout-schematic-datasheet/)
- BOM gerada com o template de BOM da [FEDEVEL Academy](http://www.fedevel.com). O template não está neste repositório.

## Direitos

- Projeto (esquemático, layout, arquivos de fabricação e textos): © 2026 murilomjreis. Todos os direitos reservados.
- Os modelos 3D da pasta `Bluepill/3DModels` pertencem aos respectivos fabricantes e estão aqui só para a visualização da placa no Altium.
- STM32 é marca da STMicroelectronics. Este é um projeto independente, sem ligação com a ST ou com a WeAct Studio.
