# Iconografia da Atlas Home

> Este documento define a linguagem dos ícones da Atlas Home e orienta seu uso nas interfaces do produto.

As diretrizes seguem o [DNA da Atlas Home](00-dna-do-produto.md), a [Identidade Visual](02-identidade-visual.md), a [Paleta de Cores](03-paleta-de-cores.md) e a [Tipografia](05-tipografia.md).

---

# 1. Objetivo

Permitir que os moradores reconheçam funções, informações e ações com rapidez e clareza.

Os ícones devem apoiar a compreensão e manter consistência entre tablet e celular, sem acrescentar complexidade visual.

---

# 2. Família Principal

A biblioteca aprovada como base é a **Lucide**.

Os ícones funcionais devem utilizar linguagem de contorno, com traços uniformes, terminações suaves e poucos detalhes.

Evitar misturar famílias lineares, preenchidas, tridimensionais ou com estilos incompatíveis.

Os ícones comuns não devem receber efeitos holográficos, sombras ou brilho. A expressão orgânica e luminosa do [Pulse Nebula](04-pulse-nebula.md) tem função própria e não deve ser reproduzida em todos os controles.

Referências:

- [Lucide — documentação oficial](https://lucide.dev/guide/)
- [Lucide — licença](https://lucide.dev/license)

Os ícones utilizados devem ser distribuídos junto da interface, preservando os avisos e as licenças aplicáveis.

---

# 3. Ícone de Ambientes

A identificação de **Ambientes** utiliza um símbolo de planta de casa, com paredes e divisões internas simplificadas.

Esse ícone é personalizado para a Atlas Home e não deve ser apresentado como um ícone original da biblioteca Lucide.

Seu traço deve permanecer compatível com a família principal.

O arquivo vetorial aprovado é [ambientes.svg](../../assets/branding/icons/ambientes.svg).

A planta representa a seção de ambientes; não pretende reproduzir a planta real da residência.

---

# 4. Associações Aprovadas

| Função ou informação | Símbolo | Referência |
|---|---|---|
| Início | Casa | Lucide: house |
| Ambientes | Planta de casa | Ícone personalizado da Atlas Home |
| Iluminação | Lâmpada | Lucide: lightbulb |
| Temperatura | Termômetro | Lucide: thermometer |
| Energia | Raio | Lucide: zap |
| Câmeras | Câmera de vigilância | Lucide: cctv |
| Segurança | Escudo | Lucide: shield |
| Notificações | Sino | Lucide: bell |
| Configurações | Engrenagem | Lucide: settings |
| Entrada de voz | Microfone | Lucide: mic |
| Sem conexão | Conexão sem fio interrompida | Lucide: wifi-off |
| Trancar porta | Cadeado fechado, acompanhado do texto da ação | Lucide: lock-keyhole |
| Destrancar porta | Cadeado aberto, acompanhado do texto da ação | Lucide: lock-keyhole-open |

Essas associações orientam a seleção dos símbolos. Não definem a estrutura final da navegação nem confirmam a implementação das funcionalidades.

O microfone identifica a entrada de voz. A fala da Assistente Atlas é representada pela pulsação da nebulosa, conforme o documento do Pulse Nebula.

---

# 5. Cor e Seleção

Ícones comuns utilizam cores neutras.

O azul pode destacar seleção e interação. As cores que comunicam estados seguem os significados definidos na Paleta.

Na navegação, o item ativo deve ser reconhecível pelo destaque visual aprovado: alteração de cor, contorno e marca de seleção no desenho do controle.

Não exibir a palavra “selecionado” junto ao rótulo da seção.

A identificação da seção ativa deve continuar disponível às tecnologias assistivas, e o destaque não deve depender exclusivamente da cor.

---

# 6. Estados das Câmeras

A interface deve distinguir claramente as seguintes situações:

| Situação | Representação aprovada | Informação necessária |
|---|---|---|
| Ativa | Câmera com indicador de confirmação | Captura ativa com confirmação. |
| Desativada | Câmera com indicador de desativação, em roxo | Captura desativada intencionalmente, com confirmação. |
| Indisponível | Câmera com indicador de perda de comunicação, em cinza | Sem comunicação; estado de captura não confirmado. |

Na amostra, os indicadores complementares utilizam os símbolos Lucide circle-check, circle-slash e wifi-off, respectivamente.

Uma câmera sem comunicação não deve ser representada como desativada intencionalmente.

O ícone individual não determina sozinho a cor predominante do Pulse. A condição global e os comportamentos de reativação seguem [Estados da Casa, Câmeras e Notificações](../01-visao-geral/04-estados-cameras-e-notificacoes.md).

---

# 7. Rótulos e Ações

A navegação principal e as ações pouco familiares devem manter rótulos visíveis.

Controles apenas com ícones devem ser reservados a funções claras e possuir identificação acessível.

Ações críticas precisam de texto explícito. O morador deve distinguir uma ação de uma indicação de estado.

Exemplos aprovados:

- “Trancar porta”, com cadeado fechado.
- “Destrancar porta”, com cadeado aberto.

A presença do símbolo não substitui as permissões, as validações ou as regras de segurança necessárias à execução da ação.

---

# 8. Acessibilidade e Interação

Uma informação importante não deve depender apenas da cor do ícone.

Texto, variações do símbolo e indicadores complementares devem apoiar a compreensão.

Ícones decorativos não devem repetir desnecessariamente a leitura dos rótulos pelas tecnologias assistivas.

A área de toque é diferente do tamanho do desenho. O tamanho visual, a área interativa, o foco e o espaçamento deverão ser definidos e verificados no Design System.

---

# 9. Ícones Próprios, Marcas e Home Assistant

Ícones personalizados devem ser introduzidos quando houver uma necessidade clara que não seja atendida adequadamente pela família principal, mantendo consistência de traço e reconhecimento.

O símbolo “A” e a assinatura visual “ATLAS HOME” permanecem preservados e não devem ser substituídos por ícones genéricos.

Logotipos de fabricantes e serviços são marcas e devem ser tratados separadamente dos ícones funcionais.

Esta direção se aplica às interfaces próprias da Atlas Home. As telas administrativas do Home Assistant podem conservar sua iconografia.

---

# 10. Amostra Visual Aprovada

![Amostra de iconografia da Atlas Home](../../assets/branding/06-iconografia.png)

A amostra registra a família de contorno, o ícone personalizado de Ambientes, a navegação com seleção visual, as três situações de câmera e as ações com rótulos explícitos.

Tamanhos, espessuras, espaçamentos e composições da amostra são ilustrativos. A escala e os padrões dos componentes serão detalhados no Design System.

---

# Status do Documento

Versão: 1.0

Status: Aprovado
