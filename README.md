# Jammer Bluetooth Sem Solda

Repositório de documentação técnica e pesquisa em hardware e radiofrequência, de autoria de **H1SS** (Red ∩ Blue · Hardware Research · Hands-on Labs).

## Sobre o projeto

Este repositório reúne a documentação de um projeto experimental envolvendo microcontroladores ESP32 e módulos transceptores NRF24L01+ PA/LNA, operando na faixa ISM de 2,4 GHz.

O material registra a experiência de montagem, os componentes utilizados, os desafios encontrados e os conceitos de radiofrequência envolvidos, com propósito exclusivamente didático.

Trata-se de um projeto experimental e educacional. Não constitui um equipamento profissional, não oferece qualquer garantia de funcionamento e não deve ser interpretado como uma solução operacional.

**Importante:** o fato de utilizar componentes comerciais, operar em uma faixa ISM ou apresentar dimensões reduzidas não torna um dispositivo de interferência inofensivo ou automaticamente autorizado.

## Ambiente de testes e metodologia

Todos os procedimentos descritos neste repositório foram realizados em ambiente controlado e exclusivamente em dispositivos de propriedade do próprio autor.

Durante a execução dos testes, foram adotadas precauções para reduzir a possibilidade de propagação de sinais para além do ambiente experimental.

Os testes foram conduzidos com foco na observação técnica do comportamento dos componentes e na compreensão dos mecanismos de comunicação sem fio.

Este registro não deve ser interpretado como uma autorização para reproduzir experimentos de interferência em ambientes compartilhados ou sobre dispositivos de terceiros.

## ⚠️ Riscos e advertências de segurança

**Um jammer não é um brinquedo. Interferir em radiofrequência pode ter consequências que vão muito além de desconectar um fone Bluetooth.**

Um dispositivo dessa natureza pode afetar comunicações legítimas, provocar falhas de conectividade e comprometer o funcionamento de equipamentos que dependem de comunicação sem fio.

Dependendo do ambiente, da potência, da propagação e dos equipamentos presentes, os efeitos podem ultrapassar o dispositivo que se pretendia observar.

Entre os possíveis riscos estão:

- **Interrupção de comunicações:** dispositivos Bluetooth e outras tecnologias que compartilham a faixa de 2,4 GHz podem sofrer perda de conexão, instabilidade ou interrupções.
- **Falhas em sistemas de segurança:** determinados sensores, alarmes, câmeras e dispositivos de monitoramento dependem de conexões sem fio. Uma interferência pode comprometer sua comunicação.
- **Riscos à vida humana:** equipamentos médicos, sistemas de monitoramento e dispositivos utilizados em situações críticas podem depender de comunicações sem fio. Uma falha pode comprometer um tratamento, atrasar uma resposta de emergência ou contribuir para consequências fatais.
- **Prejuízos operacionais:** equipamentos utilizados em estabelecimentos comerciais, empresas e instalações técnicas podem apresentar falhas ou indisponibilidade.
- **Consequências legais:** a emissão intencional de sinais destinados a prejudicar comunicações pode violar a legislação brasileira, além de resultar em sanções administrativas e outras responsabilidades legais.
- **Responsabilidade civil:** danos materiais, prejuízos financeiros e consequências decorrentes da interrupção de serviços podem gerar obrigações de reparação.

### Hospitais e locais de atendimento médico

**NUNCA ATIVE UM DISPOSITIVO DE INTERFERÊNCIA DENTRO OU NAS PROXIMIDADES DE HOSPITAIS, CLÍNICAS OU UNIDADES DE EMERGÊNCIA.**

Hospitais possuem pacientes que dependem de equipamentos de monitoramento, bombas de infusão, sistemas de comunicação e dispositivos de suporte à vida.

Uma interferência pode comprometer o funcionamento de determinados equipamentos, prejudicar o acompanhamento de um paciente ou contribuir para a interrupção de um tratamento.

**Em uma situação crítica, uma falha dessa natureza pode contribuir para a morte de uma pessoa.** Não é necessário que a interferência seja direcionada ao equipamento médico: basta que um sistema essencial seja afetado.

Existem publicações médicas que documentam incidentes graves de interferência eletromagnética em equipamentos hospitalares, incluindo um caso de morte associado à interferência de um telefone celular em um respirador.

Referência: [Mobile phone interference with medical equipment and its clinical relevance – Medical Journal of Australia (2004)](https://www.mja.com.au/journal/2004/181/3/mobile-phone-interference-medical-equipment-and-its-clinical-relevance).

Esses registros envolveram outras fontes de radiofrequência, não especificamente este projeto. Ainda assim, demonstram que interferências eletromagnéticas podem ter consequências clínicas reais.

### Onde você NUNCA deve utilizar um jammer

Não ligue, teste ou experimente dispositivos de interferência em ambientes públicos, compartilhados ou próximos de infraestruturas que dependam de comunicações sem fio.

Alguns exemplos particularmente críticos:

| Ambiente | Risco potencial |
|---|---|
| Hospitais e clínicas | Comprometimento de equipamentos médicos, monitoramento de pacientes e sistemas de suporte à vida. |
| Aeroportos e instalações aeronáuticas | Interferência em sistemas de comunicação, conectividade e operações aeroportuárias. |
| Delegacias, quartéis e instalações de emergência | Comprometimento de comunicações operacionais e sistemas de segurança. |
| Locadoras de veículos | Interrupção de rastreadores, telemetria, sistemas de monitoramento e outros dispositivos de conectividade. |
| Bancos e instituições financeiras | Instabilidade em sistemas de segurança, monitoramento e dispositivos conectados. |
| Indústrias e instalações automatizadas | Falhas em sensores, controladores e sistemas de comunicação industrial. |
| Condomínios e edifícios comerciais | Interferência em controles de acesso, sensores, alarmes e dispositivos compartilhados. |
| Transporte público | Comprometimento de sistemas de monitoramento, comunicação e operação. |
| Instituições de ensino | Interferência em redes, equipamentos e sistemas utilizados por terceiros. |

**Atenção:** essa lista não é exaustiva. A ausência de um local ou equipamento nesta relação não significa que seja seguro realizar testes nele.

### O que você NÃO deve fazer

- Não ligar o dispositivo em locais públicos ou ambientes compartilhados.
- Não realizar experimentos próximos a hospitais, aeroportos, clínicas ou instalações de emergência.
- Não utilizar o equipamento para desconectar dispositivos de outras pessoas.
- Não tentar interromper rastreadores, alarmes, câmeras, controles de acesso ou sistemas de segurança.
- Não realizar testes em veículos, estabelecimentos comerciais ou infraestruturas de terceiros.
- Não presumir que uma distância aparentemente grande seja suficiente para impedir interferências.
- Não presumir que baixa potência, antenas pequenas ou curto tempo de transmissão eliminem os riscos.
- Não realizar testes de interferência em redes ou dispositivos sem autorização expressa e condições técnicas adequadas.
- Não utilizar o equipamento para ocultar atividades, impedir monitoramento ou contornar mecanismos de segurança.

**Se você não consegue garantir o isolamento do experimento e a ausência de impacto sobre terceiros, não ligue o dispositivo.**

## Finalidade

Esta documentação possui finalidade estritamente educacional, de estudo e pesquisa.

O conteúdo destina-se a entusiastas e interessados em compreender o funcionamento de hardware e tecnologias de radiofrequência, bem como os cuidados, riscos e limitações envolvidos nesse tipo de montagem.

O estudo de tecnologias de interferência deve ser acompanhado de responsabilidade técnica, respeito às comunicações de terceiros e observância das regulamentações aplicáveis.

## Isenção de responsabilidade

O autor disponibiliza este material apenas como registro de pesquisa pessoal e estudo técnico.

A documentação não representa incentivo à interferência em comunicações, à interrupção de serviços ou ao comprometimento de equipamentos de terceiros.

O autor não autoriza o emprego deste material para atividades ilícitas, sabotagem, interrupção de serviços, comprometimento de sistemas de segurança ou qualquer atividade que possa prejudicar terceiros.

Qualquer pessoa que reproduza, monte ou utilize o conteúdo deste repositório deverá observar a legislação aplicável e assumir a responsabilidade por suas próprias ações e pelas consequências decorrentes delas.

**Atenção à legislação brasileira:** a utilização de equipamentos destinados a causar interferência prejudicial em serviços de telecomunicações ou radiocomunicações pode violar a legislação vigente. A Lei Geral de Telecomunicações (Lei nº 9.472/1997) prevê sanções para atividades clandestinas de telecomunicações, e a regulamentação da Anatel estabelece requisitos para utilização de equipamentos emissores de radiofrequência.

A classificação de um equipamento e a legalidade de sua utilização dependem das características técnicas e das circunstâncias concretas. O caráter experimental ou educacional, por si só, não constitui autorização para transmitir sinais de interferência.

## Autoria

Documentação elaborada e mantida por **H1SS**.

Red ∩ Blue · Hardware Research · Hands-on Labs.
