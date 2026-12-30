# Visão Geral da Atlas Home

> Este documento apresenta o projeto Atlas Home, suas capacidades pretendidas, seus limites e as decisões que ainda precisam ser consolidadas.

---

# 1. O Projeto

A Atlas Home é um produto da empresa Atlas, destinado à automação residencial.

O projeto utiliza o Home Assistant como base para integrar dispositivos e serviços e pretende oferecer uma experiência própria para os moradores.

Essa experiência reúne controle da residência, automações, informações e interação com a Assistente Atlas.

O [DNA da Atlas Home](../00-brand-book/00-dna-do-produto.md) define o propósito, a missão, a visão, o público e os princípios do produto.

Este documento apresenta sua organização geral, sem redefinir essas informações.

---

# 2. Objetivo do Projeto

Construir uma experiência residencial integrada, compreensível e controlada pelos moradores.

A Atlas Home deverá permitir acompanhar a casa, controlar os dispositivos integrados, compreender ações importantes e utilizar automações conforme as permissões e configurações estabelecidas.

A complexidade técnica deve permanecer organizada na plataforma, sem ser transferida desnecessariamente para o uso cotidiano.

---

# 3. Base e Experiência Própria

O Home Assistant será a base de integração e automação do projeto.

A Atlas Home terá identidade, linguagem e experiência próprias, conforme o [Brand Book](../00-brand-book/00-dna-do-produto.md).

A forma de implementar essa experiência — incluindo sua relação com os dashboards do Home Assistant ou com uma interface independente — será definida na arquitetura.

A escolha deverá considerar as funcionalidades necessárias, a manutenção, o desempenho e o acesso local e remoto.

---

# 4. Interfaces Prioritárias

## Painel residencial

O tablet utilizado como painel principal será a referência inicial para a experiência dentro da residência.

Sua interface deverá considerar leitura na distância de uso, interação por toque e acesso às informações relevantes da casa.

## Celular

O celular deverá permitir acompanhar e controlar a residência, inclusive quando o morador estiver fora de casa.

A identidade da Atlas Home deverá permanecer reconhecível, com organização adaptada ao espaço e ao contexto de uso.

O acesso remoto dependerá de conectividade e de uma solução definida na arquitetura.

A aplicação em outros dispositivos será avaliada quando houver uma necessidade concreta e um escopo aprovado.

---

# 5. Capacidades Pretendidas

As capacidades abaixo representam a direção do produto. Elas não confirmam funcionalidades implementadas nem determinam, por si só, o escopo da primeira versão.

- Integração e controle de dispositivos residenciais.
- Organização dos dispositivos por áreas.
- Identificação de moradores e aplicação de permissões.
- Automações e cenas.
- Estados e configurações da casa.
- Acompanhamento de condições de segurança e privacidade.
- Assistente conversacional.
- Informações e notificações relevantes.
- Acesso pelo painel residencial e pelo celular.
- Controle remoto por moradores autorizados.

A comunicação audiovisual pelo tablet e a localização familiar também são necessidades do projeto, com viabilidade técnica ainda a validar.

---

# 6. Integrações

Priorizar integrações disponíveis no Home Assistant antes de desenvolver conexões próprias ou acrescentar soluções externas.

Cada integração deverá ser avaliada quanto a:

- suporte ao dispositivo e às funções necessárias;
- funcionamento local;
- dependência de internet ou de serviços externos;
- privacidade;
- manutenção;
- limitações relevantes para a experiência.

Quando uma integração existente não atender à necessidade, avaliar alternativas antes de decidir a implementação.

A presença de uma marca no catálogo não deve ser tratada como confirmação de suporte integral a todos os seus dispositivos e recursos.

---

# 7. Necessidades e Avaliações Registradas

| Necessidade | Direção registrada | Situação |
|---|---|---|
| Utilizar dispositivos Tuya | Avaliar as integrações disponíveis no Home Assistant e o suporte a cada dispositivo. | Modelos, funções e dependências ainda precisam ser verificados. |
| Controlar a casa fora da residência | Preservar a experiência Atlas Home no celular e avaliar o serviço de acesso remoto da Nabu Casa. | Solução de acesso e relação com a interface ainda serão definidas. |
| Conversar com pessoas em casa pelo painel | Avaliar câmera e comunicação de áudio nos dois sentidos pelo tablet. | Depende do equipamento, dos aplicativos, das permissões e das integrações. |
| Localização familiar | Avaliar experimentalmente um AirTag em um objeto levado à escola por uma criança sem celular. | Integração e frequência de atualização não confirmadas. |

A localização familiar deverá distinguir a última posição recebida de um acompanhamento contínuo.

Quando disponíveis, horário da atualização e precisão deverão acompanhar a localização. Informações antigas deverão ser identificadas.

O experimento com AirTag não deverá ser apresentado como garantia de segurança da criança ou como funcionalidade confirmada da Atlas Home.

---

# 8. Funcionamento Local e Dependências Externas

As funções essenciais devem ser projetadas para funcionamento local, conforme o DNA do produto.

Serviços externos poderão ser utilizados quando necessários, com suas dependências explicitadas.

Não será presumido que todo dispositivo integrado continue funcionando sem internet. Essa condição deverá ser verificada conforme o equipamento e a integração escolhidos.

A perda de acesso remoto não deve ser confundida com a interrupção das funções locais.

A interface deverá informar indisponibilidades e limitações sem apresentar informações antigas como estados atuais confirmados.

---

# 9. Estados, Câmeras e Notificações

As regras já aprovadas estão documentadas em [Estados da Casa, Câmeras e Notificações](04-estados-cameras-e-notificacoes.md).

Esse documento é a referência para:

- prioridade entre estados;
- indicação de câmeras desativadas;
- reativação automática;
- confirmação dos resultados;
- falhas de monitoramento;
- notificações correspondentes.

A representação visual segue a Paleta de Cores, o Pulse Nebula e a Iconografia. A redação das mensagens segue o Tom de Voz.

Esta Visão Geral não duplica essas regras.

---

# 10. Primeira Versão

O recorte da primeira versão ainda deverá ser consolidado e aprovado.

Sua definição precisa identificar:

- funcionalidades incluídas;
- dispositivos e integrações utilizados;
- interfaces disponíveis;
- dependências externas;
- critérios para considerar cada entrega concluída;
- funcionalidades deixadas para depois.

A lista de capacidades pretendidas não deve ser interpretada como compromisso de implementar tudo simultaneamente.

A escolha do MVP deverá preservar uma entrega utilizável e verificável, com complexidade proporcional à necessidade inicial.

---

# 11. Limites Atuais

Não fazem parte do escopo inicial descrito no projeto:

- desenvolvimento de hardware próprio;
- plataformas para empresas ou indústrias;
- criação de um serviço próprio de nuvem;
- comercialização da plataforma.

Esses limites não representam compromisso de desenvolver tais frentes futuramente.

O uso de serviços externos de acesso remoto não equivale à criação de uma nuvem própria da Atlas.

---

# 12. Situação e Próximas Definições

O projeto está em fase de documentação e definição.

O Brand Book estabelece a identidade aprovada. A arquitetura, o recorte da primeira versão e a implementação funcional ainda precisam ser desenvolvidos e verificados.

Além do Home Assistant como base, a seleção de protocolos, serviços de voz, execução de IA e demais tecnologias deverá ser consolidada na arquitetura.

A Visão Geral orienta o projeto, mas não substitui requisitos detalhados, decisões técnicas ou critérios de teste.

---

# Status do Documento

Versão: 1.0

Status: Aprovado
