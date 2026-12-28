# Paleta de Cores da Atlas Home

> Este documento define a direção cromática da Atlas Home e os significados das cores.

# 1. Objetivo

As cores devem representar a identidade do produto, comunicar estados e orientar a atenção dos moradores, de acordo com a [Identidade Visual](02-identidade-visual.md).

O azul é a cor principal. A interface utiliza superfícies predominantemente escuras, com destaques criteriosos para preservar calma, clareza e conforto.

# 2. Referências Cromáticas Iniciais

Os valores abaixo foram aprovados na prévia visual da paleta. O roxo, o laranja e o vermelho foram ajustados para maior intensidade e saturação. Não são valores extraídos da imagem anterior nem uma especificação final de componentes. As combinações devem ser verificadas em cada aplicação.

| Uso | Referência |
|---|---|
| Fundo principal | `#0B1020` |
| Superfícies e painéis | `#151E30` |
| Texto principal | `#F3F6FC` |
| Texto secundário | `#B6C2D6` |
| Azul principal | `#5B9DFF` |
| Azul profundo | `#315A9B` |
| Roxo | `#A970FF` |
| Laranja | `#FF922E` |
| Vermelho | `#FF465C` |
| Cinza | `#94A3B8` |
| Ciano | `#55D6E8` |

# 3. Significados das Cores

| Estado ou condição | Cor | Significado |
|---|---|---|
| Casa Ativa | Azul | Operação habitual da residência. |
| Boa Noite | Azul profundo | Configuração noturna ativa, com apresentação mais discreta. |
| Câmeras desativadas | Roxo | Desativação da captura das câmeras abrangidas pela configuração, confirmada conforme as regras de comportamento. |
| Segurança ou Férias | Laranja | Configuração de proteção ativa para ausência dos moradores ou férias. Não garante disponibilidade integral do monitoramento. |
| Emergência | Vermelho | Alerta crítico que exige atenção. |
| Indisponibilidade | Cinza | Dispositivo, integração ou serviço sem comunicação, identificado individualmente. |
| Atualização ou sincronização | Ciano | Operação técnica em andamento no componente correspondente. |

Indisponibilidade e atualização são condições técnicas, não estados globais da residência.

O roxo não significa processamento totalmente local. Sua aplicação depende da confirmação do estado das câmeras, não apenas do envio de um comando.

# 4. Aplicação no Pulse e nos Indicadores

O Pulse comunica o estado predominante da casa.

Uma falha isolada ou atualização de componente não substitui automaticamente sua cor predominante. O componente afetado recebe um indicador próprio.

Condições simultâneas permanecem visíveis por meio de indicadores complementares.

A prioridade entre estados e as regras de câmeras e notificações são definidas em [Estados da Casa, Câmeras e Notificações](../01-visao-geral/04-estados-cameras-e-notificacoes.md). Este documento não redefine comportamentos operacionais.

Funcionalidades e integrações, como música, interfone e modos complementares, utilizam indicadores próprios, sem alterar por si só a cor predominante do Pulse.

# 5. Legibilidade e Conforto

A informação deve ser compreensível também por texto, ícone ou outro indicador, sem depender exclusivamente da cor.

As cores de destaque não definem automaticamente fundos de botões nem combinações de texto.

Cada combinação deverá ser verificada na aplicação, considerando contraste, transparência, tamanho dos elementos, iluminação e dispositivo.

O azul profundo poderá apoiar a expressão ambiental noturna; não deve ser presumido adequado para texto pequeno sobre fundo escuro.

Alertas devem manter leitura e orientação para a ação. Não é necessário recolorir toda a interface para comunicar um estado.

Os critérios verificáveis dos componentes serão detalhados no Design System.

# 6. Referência Visual Existente

A [imagem anterior da paleta](../../assets/branding/03-paleta-de-cores.png) permanece preservada no repositório como referência histórica.

Ela ainda não foi validada contra os significados e valores desta revisão e não deve ser considerada especificação cromática atual.

# 7. Evolução

Os tons podem receber ajustes após avaliação visual e de legibilidade. Esses ajustes devem ser documentados, mantendo os significados aprovados e a identidade principal baseada no azul.

# Status do Documento

Versão: 1.0 (Rascunho)

Status: Significados, diretrizes e tons aprovados; imagem de referência e validação das combinações pendentes.

Pendências: verificar as combinações na aplicação e atualizar a imagem da paleta conforme os tons aprovados.
