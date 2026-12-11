---
title: "DIY Jammers: RF Interference, Wireless Security & Hardware Research"
description: "Technical research on DIY RF interference projects, wireless communication technologies, RF hardware, technical limitations and regulatory considerations."
language: pt-BR
tags: [rf, wireless-security, hardware-research, diy-electronics, regulation]
last_reviewed: 2026-12-11
---

# DIY Jammers: RF Interference, Wireless Security & Hardware Research

**Wireless Security · Hardware Research · DIY Electronics**

*Technical research on DIY RF interference projects, wireless communication technologies, RF hardware, technical limitations and regulatory considerations.*

*Pesquisa técnica sobre projetos DIY de interferência de RF: ecossistema open source, componentes utilizados, limites técnicos e aspectos regulatórios.*

> Material de caráter técnico e educacional. Não constitui orientação jurídica nem instrução para fabricação ou operação de equipamentos de bloqueio de sinais.

---

## Sumário

1. [Introdução](#01-introdução)
2. [O hardware por trás dos projetos DIY](#02-o-hardware-por-trás-dos-projetos-diy)
3. [Como funciona a interferência de radiofrequência](#03-como-funciona-a-interferência-de-radiofrequência)
4. [Nem todo projeto de bloqueio é um jammer](#04-nem-todo-projeto-de-bloqueio-é-um-jammer)
5. [O ecossistema open source](#05-o-ecossistema-open-source)
6. [Quando a interferência deixa de ser um experimento](#06-quando-a-interferência-deixa-de-ser-um-experimento)
7. [Limites técnicos e qualidade do hardware](#07-limites-técnicos-e-qualidade-do-hardware)
8. [Legislação brasileira](#08-legislação-brasileira)
9. [Onde estudar e experimentar](#09-onde-estudar-e-experimentar)
10. [Considerações finais](#10-considerações-finais)
11. [Referências](#referências)

---

## 01. Introdução

Projetos de interferência de radiofrequência aparecem cada vez mais em comunidades maker, fóruns de eletrônica e repositórios do GitHub. A maioria usa componentes baratos e conhecidos, como ESP32, módulos nRF24L01+ e outros transceptores de RF, combinados com firmwares escritos pela própria comunidade.

Não se trata, na maior parte dos casos, de equipamento industrial ou especializado. O hardware é o mesmo que aparece em projetos de IoT, automação e experimentação com microcontroladores. O que muda é a finalidade: um dispositivo que se comunica por RF é uma coisa; um equipamento feito para interromper a comunicação de terceiros é outra.

Este documento olha para esse ecossistema com mais calma. Quais componentes aparecem nesses projetos, como as tecnologias envolvidas se diferenciam, quais são as limitações de cada uma e o que os casos documentados mostram sobre os riscos.

O foco é entender a tecnologia. Não há aqui guia de construção ou de operação de bloqueadores.

## 02. O hardware por trás dos projetos DIY

Os componentes que mais aparecem nesses projetos são velhos conhecidos da comunidade de eletrônica:

| Componente | Descrição |
|---|---|
| **ESP32** | Microcontrolador com conectividade sem fio integrada: Wi-Fi e, dependendo da variante, Bluetooth. |
| **nRF24L01+** | Transceptor de 2,4 GHz muito usado em comunicação entre microcontroladores. |
| **Módulos PA/LNA** | Versões de módulos RF com amplificação de potência na transmissão e amplificação de baixo ruído na recepção. |
| **SDR (Software Defined Radio)** | Rádios definidos por software, que permitem trabalhar com sinais de RF de forma mais flexível. |

Esses componentes não são equivalentes. O ESP32 traz os recursos de comunicação integrados ao próprio chip. O nRF24L01+ é um transceptor dedicado, com protocolo próprio de comunicação por pacotes em 2,4 GHz.

Estar na mesma faixa também não torna dois dispositivos compatíveis. Um nRF24L01+ não passa a entender Wi-Fi ou Bluetooth só porque opera em 2,4 GHz: modulação, estrutura de pacotes, temporização e funcionamento dos protocolos são diferentes. Boa parte das limitações dos projetos encontrados online vem daí.

### PA/LNA: o que muda?

As versões do nRF24L01+ com antena externa e circuito PA/LNA são vendidas com a promessa de mais alcance de comunicação, principalmente em ambiente aberto.

Alcance de comunicação e alcance de interferência são coisas diferentes, e os dois dependem de potência efetiva, antena, sensibilidade do receptor, ambiente e características do sinal.

Tem também a questão da qualidade. Módulos de marketplace variam em componentes e comportamento elétrico, e duas placas visualmente idênticas não terão necessariamente o mesmo desempenho.

## 03. Como funciona a interferência de radiofrequência

Para entender um jammer, vale começar pela comunicação que ele tenta atrapalhar.

Um transmissor envia um sinal; um receptor precisa captá-lo e interpretá-lo. Para isso, o receptor tem que separar esse sinal de tudo o mais que está no ambiente, incluindo ruído e transmissões de outros dispositivos. Há interferência quando sinais indesejados prejudicam essa separação a ponto de o receptor não conseguir identificar ou decodificar a comunicação esperada.

A **relação sinal-ruído (SNR)** é uma das formas de medir isso: a proporção entre a potência do sinal desejado e a potência do ruído. Quando a recepção piora, aparecem erros, perda de pacotes, retransmissões e, no limite, interrupção. Um jammer é um equipamento projetado para provocar essa condição de propósito.

Nem toda interferência funciona do mesmo jeito. Os efeitos dependem da frequência envolvida, da largura de banda, das condições de propagação e do comportamento do receptor.

O transmissor também não sabe quem está do outro lado. Ele não reconhece uma caixa de som, um roteador ou o controle de um drone como alvos individuais. O resultado depende da sobreposição entre a emissão e os sistemas que tentam se comunicar naquela faixa e naquela área, e o efeito não é o mesmo em todo receptor próximo. Pesam, entre outros fatores:

- **sobreposição de frequência:** quanto da emissão cai dentro do canal que o receptor está usando;
- **potência recebida:** a energia interferente que chega ao receptor em relação ao sinal desejado, o que varia com distância, obstáculos e antenas;
- **largura de banda:** uma emissão estreita pode atingir um canal e poupar outro;
- **seletividade do receptor:** a capacidade dos filtros de rejeitar energia fora do canal;
- **robustez do protocolo:** salto de frequência, espalhamento espectral, correção de erros e retransmissões tornam alguns sistemas mais tolerantes que outros.

### Por que a faixa de 2,4 GHz aparece tanto?

É uma faixa ISM (industrial, científica e médica), muito usada por dispositivos de consumo. Nela convivem, entre outras tecnologias:

- Wi-Fi;
- Bluetooth e Bluetooth Low Energy;
- Zigbee;
- diversos dispositivos de IoT;
- alguns sistemas de controle remoto e de comunicação entre microcontroladores.

Dividir o espectro não faz dessas tecnologias a mesma coisa. O Bluetooth usa salto de frequência, o Wi-Fi trabalha com canais e mecanismos de acesso ao meio, o Zigbee usa IEEE 802.15.4. Cada uma reage à interferência de um jeito, então saber que um dispositivo opera em 2,4 GHz não diz como ele vai se comportar diante da mesma emissão que afeta outro dispositivo da faixa.

## 04. Nem todo projeto de bloqueio é um jammer

Em repositórios e vídeos, "jammer" virou nome genérico para qualquer projeto que derrube uma comunicação sem fio. Tecnicamente, são coisas diferentes:

| Técnica | Fundamento | Observação |
|---|---|---|
| **RF jamming** | Interferência intencional por meio de sinais de radiofrequência, para prejudicar a recepção ou a interpretação do sinal desejado. | Não distingue alvos: pode degradar qualquer receptor que opere na faixa atingida. A intensidade do efeito em cada um depende dos fatores descritos na seção 03. |
| **Wi-Fi deauthentication** | Usa mecanismos do próprio protocolo Wi-Fi (quadros de gerenciamento) para interromper associações entre dispositivos e pontos de acesso. | Não é geração de ruído na frequência, e sim exploração do comportamento do protocolo. |
| **RollJam** | Técnica documentada contra sistemas de controle remoto com códigos rotativos (rolling codes), que explora a relação entre captura de sinais e o mecanismo de autenticação. | Apresentada por Samy Kamkar em 2015, demonstrou problemas em sistemas de acesso veicular. |

Chamar tudo de "jamming" apaga justamente o que cada técnica tem de mais interessante: uma atua no meio físico, outra no protocolo, outra no mecanismo de autenticação.

## 05. O ecossistema open source

No GitHub não é difícil encontrar firmwares, demonstrações, documentação e discussões sobre dispositivos de interferência montados com hardware acessível. Boa parte da popularização desses projetos passou por lá.

Muitos deles reaproveitam componentes pensados para outras aplicações. O mesmo microcontrolador de um projeto de automação aparece, com outro firmware e outros periféricos, em algo completamente diferente. Por isso há tantas variações: arquitetura, componentes e resultados mudam de um projeto para outro.

Nada disso garante que o projeto faça o que promete. Um vídeo de demonstração não comprova todas as funcionalidades anunciadas, e uma lista de compatibilidade não significa que o dispositivo foi validado em todas as condições. Ao avaliar um repositório, vale conferir:

- componentes efetivamente utilizados;
- compatibilidade entre hardware e firmware;
- documentação disponível;
- limitações declaradas pelo desenvolvedor;
- evidências de testes;
- diferenças entre versões do projeto.

E separar o que o autor de fato demonstrou do que aparece só na descrição do repositório.

## 06. Quando a interferência deixa de ser um experimento

O problema dos jammers DIY não está no tamanho do equipamento nem no preço dos componentes. Está no fato de que **o espectro de radiofrequência é compartilhado**.

Uma emissão não se limita ao dispositivo que o desenvolvedor quer afetar. Dependendo das condições, outros receptores perdem qualidade ou perdem a comunicação: redes domésticas, câmeras, sensores, dispositivos de automação, sistemas de controle remoto. Em alguns casos, as consequências vão bem além disso.

### Belo Horizonte, 2025

Em janeiro de 2025, fiscais da Anatel em Minas Gerais e a Polícia Militar localizaram e desativaram um bloqueador de GPS instalado no Aglomerado da Serra, em Belo Horizonte. Segundo a Anatel, entre 17 e 21 de janeiro, 21 aeronaves perderam o sinal de GPS nas proximidades do Aeroporto da Pampulha e precisaram realizar pousos por instrumentos. A fonte foi localizada por goniometria.

O equipamento estava em uma residência, e o efeito apareceu em aeronaves que não tinham relação nenhuma com o local. Segundo a cobertura especializada, a altura do terreno ampliou a propagação da interferência.

> **Nota de fonte:** os dados vêm do comunicado da Anatel, reproduzido pela imprensa especializada (Convergência Digital, DPL News e Teletime). A página original do comunicado no portal da Anatel não foi localizada durante esta pesquisa.

### Sorocaba, 2025

Em 15 de setembro de 2025, uma operação conjunta das polícias civis do Rio de Janeiro e de São Paulo, com apoio técnico da Anatel, cumpriu mandado de busca e apreensão em uma oficina em Sorocaba (SP) que fabricava bloqueadores de sinais, incluindo equipamentos antidrone e bloqueadores de GPS.

Aqui já não se fala de projeto individual ou demonstração de bancada, e sim de fabricação clandestina.

> **Nota de fonte:** comunicado oficial da Anatel publicado pela Agência Gov, canal de notícias do governo federal.

### Marriott, Estados Unidos, 2014

A Marriott pagou US$ 600 mil para encerrar uma investigação da FCC sobre o bloqueio de hotspots Wi-Fi usados por hóspedes em uma de suas propriedades.

> **Nota de fonte:** comunicado oficial da FCC de 3 de outubro de 2014.

O caso envolve desautenticação Wi-Fi, não um jammer de RF convencional. Mesmo assim, interromper deliberadamente a comunicação de terceiros teve consequência regulatória.

Os três casos são diferentes entre si, e por isso mesmo ajudam a ver por que vale entender o que um projeto realmente faz antes de avaliar seus impactos.

## 07. Limites técnicos e qualidade do hardware

Em projetos DIY, principalmente com componentes de marketplace, não há garantia de que o hardware se comporte como a especificação anunciada. Em módulos de RF isso pesa mais: diferenças de componentes, alimentação, antena e fabricação mudam o comportamento da placa.

Há relatos de módulos com emissões indesejadas fora da faixa pretendida. Um deles está no fórum de suporte da Nordic Semiconductor (DevZone): um usuário relatou ter observado, nos próprios testes, ruído em torno de 1,2 GHz em um módulo nRF24L01+ com PA/LNA. Segundo ele, o nível parecia acima do permitido para marcação CE.

Esse relato tem limites claros:

- é **um caso individual**, publicado em fórum, envolvendo um módulo específico de fabricante não identificado;
- a medição **não foi verificada de forma independente** nesta pesquisa;
- não há informação suficiente para atribuir a causa ao chip, ao amplificador, ao layout da placa ou à montagem;
- **não indica uma característica geral** dos módulos nRF24L01+, nem dos originais da Nordic.

O que o exemplo mostra é outra coisa: a descrição comercial de um componente não basta. Em RF, a validação tem que considerar o comportamento real do hardware, medido com instrumentação adequada, e não o que está escrito na embalagem ou no repositório.

## 08. Legislação brasileira

No Brasil, equipamentos destinados a bloquear sinais de radiocomunicações seguem a regulamentação da Anatel. A **Resolução Anatel nº 760/2023** aprova o Regulamento sobre Bloqueador de Sinais de Radiocomunicações (BSR), em vigor desde 1º de março de 2023.

> **Verificação:** a tabela abaixo foi conferida com a página da Resolução nº 760/2023 no portal de legislação da Anatel, consultada em dezembro de 2026. É um resumo; para efeitos legais, vale a redação oficial vigente, que pode ter sido alterada depois desta consulta.

| Dispositivo | O que estabelece |
|---|---|
| **Art. 2º** | Veda em todo o país a comercialização, a posse e o emprego de BSR, salvo nas circunstâncias excepcionais previstas no regulamento, que dependem de anuência da Anatel. |
| **Art. 4º** | Lista os órgãos públicos que podem ser usuários de BSR (por exemplo, Forças Armadas, ABIN e órgãos de segurança pública e de administração penitenciária). |
| **Art. 5º, § 1º** | Em hipótese alguma a Anatel anuirá ao uso de BSR por pessoa natural ou por pessoa jurídica de direito privado. |
| **Art. 7º** | Veda a quem não é usuário de BSR, nem integra sua cadeia de fabricação e comercialização, portar, transportar, conduzir, ocultar, ter em depósito, deter, ceder ou emprestar BSR, homologado ou não. O parágrafo único prevê a apreensão desses equipamentos. |
| **Art. 25** | O uso de BSR sem anuência é considerado uso não autorizado de radiofrequências e atividade clandestina. |

Ter um ESP32, um nRF24L01+ ou outros componentes de RF na bancada não equivale a ter um jammer. O enquadramento depende das características e da finalidade do equipamento montado.

A **Lei Geral de Telecomunicações (Lei nº 9.472/1997)** também se aplica:

- **art. 162, § 2º:** veda o uso de equipamentos emissores de radiofrequência sem certificação expedida ou aceita pela Anatel;
- **art. 163:** o uso de radiofrequência depende de autorização prévia;
- **art. 183:** tipifica o desenvolvimento clandestino de atividades de telecomunicações (detenção de 2 a 4 anos, aumentada da metade se houver dano a terceiro, e multa).

O **art. 266 do Código Penal** trata da interrupção ou perturbação de serviço telegráfico, radiotelegráfico, telefônico, informático, telemático ou de informação de utilidade pública. A **Lei nº 15.397, de 30 de abril de 2026** (publicada no Diário Oficial da União em 4 de maio de 2026, com vigência imediata), alterou o artigo:

- **caput:** pena de reclusão de 2 a 4 anos e multa;
- **§ 2º:** pena aplicada em dobro quando o crime ocorre por ocasião de calamidade pública (inciso I) ou é cometido mediante subtração, dano ou destruição de equipamento instalado em estrutura usada para prestar serviços de telecomunicações (inciso II).

> **Verificação:** redação conferida no texto da Lei nº 15.397/2026 no portal do Planalto, consultado em dezembro de 2026. A aplicação desse artigo a um caso concreto de interferência por RF depende de análise jurídica: este documento não afirma que todo uso de jammer se enquadra no art. 266.

A intenção de fazer um teste educacional não afasta nenhuma dessas exigências.

## 09. Onde estudar e experimentar

Dá para aprender muita coisa nessa área sem ligar um transmissor de interferência:

| Área | O que estudar |
|---|---|
| **Análise de espectro** | Distribuição de sinais, ocupação de canais e características de transmissões recebidas. |
| **Protocolos de comunicação** | IEEE 802.11, Bluetooth, BLE e IEEE 802.15.4: como cada tecnologia organiza suas transmissões e lida com perda de pacotes e interferência. |
| **SDR e recepção passiva** | Recepção e análise de sinais com rádios definidos por software, sem transmitir interferência. |
| **Simulação** | Propagação, relação sinal-ruído e comportamento de sistemas de comunicação. |
| **Pesquisa defensiva** | Métodos para identificar condições anormais de RF, monitorar o ambiente e aumentar a resiliência de sistemas wireless. |

Experimentos que envolvam emitir sinais de interferência são outro assunto. Garagem, caixa metálica ou ambiente privado não resolvem: é preciso infraestrutura apropriada e a autorização regulatória aplicável. Um laboratório institucional, por si só, também não elimina essas exigências.

## 10. Considerações finais

Microcontroladores, transceptores de RF e ferramentas open source baratearam muito a experimentação com radiofrequência, e os projetos de jammers DIY são um reflexo direto disso.

O tema cruza eletrônica, protocolos de comunicação, engenharia de RF e segurança da informação, e as demonstrações rápidas que circulam na internet mostram pouco de cada uma dessas camadas. Entender como um dispositivo funciona, quais componentes usa e onde ele falha rende muito mais do que reproduzir um projeto sem saber o que acontece por trás.

O que separa pesquisa de problema é saber o que está sendo estudado, quais são os limites da tecnologia e o que acontece quando uma transmissão sai do ambiente de teste.

> **RF é um ambiente compartilhado. Entender o funcionamento faz parte da pesquisa; controlar os impactos faz parte da responsabilidade técnica.**

---

## Referências

### Regulamentação brasileira

- [Anatel: Resolução nº 760/2023 (Regulamento sobre BSR)](https://informacoes.anatel.gov.br/legislacao/resolucoes/2023/1842-resolucao-760)
- [Lei Geral de Telecomunicações: Lei nº 9.472/1997](https://www.planalto.gov.br/ccivil_03/leis/l9472.htm)
- [Lei nº 15.397/2026](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2026/lei/l15397.htm)

### Hardware e tecnologia

- [Nordic Semiconductor: nRF24 Series](https://www.nordicsemi.com/Products/nRF24-series)
- [Nordic DevZone: discussão sobre ruído em módulos nRF24L01](https://devzone.nordicsemi.com/f/nordic-q-a/12170/1-2-ghz-noise-nrf24l01)
- [Spacehuhn: How Deauther Works](https://docs.spacehuhn.com/deauther/howitworks/)
- [Spacehuhn: Why Deauthing is not Jamming](https://docs.spacehuhn.com/blog/deauther-vs-jammer/)
- [FIU: Exploring Jamming and Hijacking Attacks against Micro Aerial Drones](https://csl.fiu.edu/drone-attack/)

### Casos documentados

- [Convergência Digital: bloqueador de GPS em Belo Horizonte (jan/2025)](https://convergenciadigital.com.br/mercado/anatel-apreende-equipamento-clandestino-que-fez-21-aeronaves-perderem-o-sinal-de-gps-em-minas-gerais/)
- [DPL News: comunicado da Anatel sobre o caso de Belo Horizonte](https://dplnews.com/brasil-anatel-interrompe-uso-de-jammer-que-interferia-em-comunicacoes-e-navegacao-aerea-em-belo-horizonte/)
- [Agência Gov (via Anatel): operação em Sorocaba, 15/09/2025](https://agenciagov.ebc.com.br/noticias/202509/operacao-conjunta-desmantela-fabrica-clandestina-de-bloqueadores-de-sinais-em-sao-paulo)
- [FCC: acordo com a Marriott, 2014](https://transition.fcc.gov/bureaus/eb/News_Releases/DOC-329743A1.html)
- [RTL-SDR: RollJam](https://www.rtl-sdr.com/breaking-into-cars-wirelessly-with-a-32-homemade-device-called-rolljam/)

---

*Material de caráter técnico e educacional. Não constitui orientação jurídica nem instrução para fabricação ou operação de equipamentos de bloqueio de sinais.*
