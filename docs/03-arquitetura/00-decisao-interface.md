# Decisão de Arquitetura: Interface da Atlas Home

## Status

Versão: 1.0

Status: Aprovado

## 1. Contexto

A Atlas Home utiliza o Home Assistant como base de integração e automação residencial.

Sua experiência deverá possuir identidade, navegação e organização próprias, conforme o Brand Book e as definições de experiência aprovadas.

As funcionalidades oferecidas pela Atlas Home, incluindo sua configuração e administração, deverão estar disponíveis pela interface Atlas. O usuário não deverá precisar recorrer à interface original do Home Assistant para concluir essas operações.

Ao mesmo tempo, o projeto deve reaproveitar recursos existentes e evitar reconstruir funcionalidades que já atendam às suas necessidades.

## 2. Decisão

A Atlas Home será desenvolvida a partir de uma versão derivada do frontend oficial do Home Assistant.

Essa versão própria, também chamada de fork, permitirá adaptar a interface e acrescentar recursos específicos da Atlas.

Inicialmente, serão preservados:

- Home Assistant Core;
- integrações existentes;
- mecanismos de automação;
- Home Assistant OS e Supervisor.

Alterações nesses componentes somente deverão ser propostas quando houver uma necessidade concreta que não possa ser atendida adequadamente pelos mecanismos existentes ou por extensões.

## 3. Separação de Responsabilidades

| Parte | Responsabilidade |
|---|---|
| Interface Atlas Home | Apresentação, navegação, interação e administração das funcionalidades oferecidas pelo produto. |
| Home Assistant Core | Estados, eventos, ações e execução das automações existentes na plataforma. |
| Integrações | Comunicação com dispositivos e serviços. |
| OS e Supervisor | Execução e administração da instalação, conforme suas capacidades. |
| Extensões específicas da Atlas | Necessidades adicionais justificadas, com responsabilidades documentadas. |

Não será criado um segundo motor de automação para duplicar as responsabilidades do Home Assistant.

## 4. Diretriz de Reaproveitamento

Antes de desenvolver um recurso, verificar se existe uma implementação adequada no Home Assistant.

A avaliação deverá considerar:

- comportamento e limitações;
- compatibilidade com a experiência Atlas;
- acessibilidade;
- permissões;
- dependências;
- facilidade de manutenção.

Reaproveitar componentes, lógica e fluxos quando atenderem à necessidade. Adaptar sua apresentação quando necessário.

Uma implementação própria deverá possuir justificativa, evitando substituir recursos existentes apenas por preferência técnica.

Essa diretriz não obriga a manter uma experiência incompatível com as definições aprovadas da Atlas Home.

## 5. Experiência do Usuário

A interface deverá acomodar o mapa de navegação aprovado:

- Início;
- Ambientes;
- Favoritos;
- Rotinas;
- Monitoramento;
- Configurações.

Notificações, Assistente Atlas e identificação do usuário serão recursos acessíveis entre as telas, conforme disponibilidade e permissões.

São necessidades específicas já definidas:

- planta interativa como entrada principal de Ambientes;
- acesso aos cômodos e seus dispositivos pela planta;
- favoritos personalizáveis por usuário;
- aplicação da identidade e do comportamento visual do Pulse Nebula;
- organização da experiência para painel residencial e celular.

Essas definições orientam a arquitetura, mas não confirmam implementação nem inclusão simultânea em uma primeira entrega.

O detalhamento das telas e dos comportamentos deverá ser mantido na documentação de experiência, sem ser duplicado nesta decisão.

## 6. Administração pela Atlas Home

Os fluxos necessários às funcionalidades oferecidas deverão ser incorporados à experiência Atlas.

Isso inclui, conforme o escopo de cada entrega:

- dispositivos e integrações;
- ambientes;
- usuários e permissões;
- cenas, automações e modos;
- backups e restauração;
- configurações e manutenção disponibilizadas ao usuário.

Não será considerado concluído um fluxo que dependa de encaminhar o usuário à interface original do Home Assistant para executar uma etapa necessária.

O reaproveitamento de um fluxo existente poderá preservar sua lógica e adaptar sua apresentação, desde que mantenha coerência com a experiência aprovada.

## 7. Limites e Exceções Técnicas

### Serviços externos

Uma integração pode exigir autenticação ou autorização em uma página de seu fornecedor.

A Atlas deverá conduzir esse processo e informar sua finalidade. Não será presumido que uma exigência externa possa ser eliminada.

### Recuperação da instalação

A recuperação técnica não poderá depender exclusivamente de a interface Atlas estar funcionando.

Deverá existir um procedimento documentado para situações em que a instalação ou a interface não iniciem.

Esse procedimento será uma ferramenta de manutenção, não um caminho obrigatório para operações cotidianas oferecidas ao usuário.

## 8. Dados e Permissões

A organização dos dispositivos, estados e automações continuará utilizando os mecanismos existentes do Home Assistant sempre que forem adequados.

O armazenamento de informações específicas da Atlas, como planta e preferências individuais, ainda será definido.

Favoritos de usuários diferentes deverão permanecer associados às respectivas identidades.

Ocultar uma informação ou controle na interface não será considerado suficiente para aplicar uma permissão. As restrições deverão ser verificadas também na camada responsável por fornecer os dados ou executar as ações.

Não serão incluídas credenciais ou segredos no código público do projeto.

## 9. Atualizações e Compatibilidade

A Atlas manterá uma versão própria do frontend e deverá acompanhar a evolução do projeto original.

Antes de adotar uma atualização, será necessário:

1. Identificar mudanças relevantes.
2. Incorporar as alterações necessárias.
3. Verificar compatibilidade com a versão do Core utilizada.
4. Executar os testes proporcionais às partes afetadas.
5. Validar os fluxos essenciais.
6. Disponibilizar um caminho de retorno em caso de falha.

As alterações específicas da Atlas deverão ser organizadas para reduzir conflitos com atualizações.

Não será presumido que substituir ou atualizar o frontend oficial preserve automaticamente as modificações da Atlas.

## 10. Instalação e Distribuição

O método de empacotar, instalar e atualizar a interface derivada ainda deverá ser definido e validado.

A solução deverá:

- identificar as versões utilizadas;
- permitir instalação reproduzível;
- preservar os arquivos específicos da Atlas;
- permitir atualização controlada;
- prever recuperação;
- definir quais dados estarão incluídos nos backups.

Alterações manuais em arquivos da instalação não serão tratadas como método definitivo de distribuição.

## 11. Licenças e Identificação

O reaproveitamento de código deverá respeitar as licenças e os avisos aplicáveis a cada componente.

A identidade Atlas não deverá apresentar o projeto como uma distribuição oficial do Home Assistant.

A atribuição técnica e os avisos necessários poderão ser apresentados em uma área adequada, sem exigir que o usuário utilize a interface original.

## 12. Consequências da Decisão

### Benefícios esperados

- Reaproveitamento de funcionalidades e fluxos existentes.
- Menor necessidade de reconstruir recursos administrativos.
- Preservação das integrações e do motor de automação.
- Possibilidade de transformar a experiência mantendo uma base funcional existente.

### Compromissos assumidos

- Manutenção de uma versão própria do frontend.
- Acompanhamento de mudanças no projeto original.
- Testes de compatibilidade antes de atualizações.
- Desenvolvimento dos recursos exclusivos da Atlas.
- Possibilidade de adaptações trabalhosas quando mudanças atingirem partes modificadas.

O reaproveitamento busca reduzir esforço desnecessário, mas não constitui garantia de custo ou prazo.

## 13. Validação Técnica Inicial

Após aprovação desta decisão, será realizada uma avaliação técnica limitada, separada da implementação principal.

Ela deverá verificar:

- execução do frontend derivado;
- autenticação e sessão;
- consulta de estados e controle da TV;
- configuração de uma integração;
- aproveitamento dos fluxos de automações, usuários e backups;
- compatibilidade entre frontend e Core;
- instalação e retorno à configuração anterior.

A instalação funcional existente deverá ser preservada durante essa avaliação. O procedimento para proteger seus dados será definido antes das alterações.

A existência de código experimental não representará aprovação da interface final.

## 14. Pontos Ainda Pendentes

- Versões de referência do frontend e do Core.
- Organização do código derivado.
- Método de instalação, atualização e recuperação.
- Armazenamento da planta e das preferências por usuário.
- Correspondência entre permissões desejadas e mecanismos disponíveis.
- Detalhamento da experiência completa.
- Recorte da primeira implementação.

Se a validação revelar limitações que comprometam esta direção, elas deverão ser apresentadas antes de ampliar a implementação.

## 15. Referências

- [Arquitetura do frontend](https://contributors.home-assistant.io/architecture/frontend/)
- [Repositório oficial do frontend](https://github.com/home-assistant/frontend)
- [API WebSocket](https://contributors.home-assistant.io/core/internals/websocket-api/)
- [API de autenticação](https://contributors.home-assistant.io/core/internals/auth-api/)
- [Configuração do frontend](https://www.home-assistant.io/integrations/frontend/)
