# Filosofia de Desenvolvimento da Atlas Home

> Este documento orienta as decisões de desenvolvimento, integração e evolução da Atlas Home.

O [DNA do produto](../00-brand-book/00-dna-do-produto.md) estabelece os princípios da Atlas Home. A [Visão Geral](00-visao-geral.md) apresenta o projeto e seus limites.

Esta Filosofia explica como aplicar essas definições durante o desenvolvimento, sem duplicá-las.

---

# 1. Construir a Partir de Necessidades Reais

Toda funcionalidade deve começar pela compreensão do problema que pretende resolver.

Antes de propor uma solução, identificar:

- quem utilizará o recurso;
- qual necessidade será atendida;
- quais recursos existentes já podem atendê-la;
- quais limitações precisam ser consideradas;
- como verificar se a solução funciona.

Tecnologias e funcionalidades não devem ser acrescentadas apenas por tendência ou aparência.

---

# 2. Usar a Documentação como Referência

Decisões aprovadas devem ser registradas no repositório.

Não presumir que uma definição existe apenas porque foi mencionada anteriormente ou parece adequada.

Distinguir claramente:

- decisão aprovada;
- proposta em avaliação;
- necessidade registrada;
- hipótese técnica;
- funcionalidade implementada e verificada.

Cada assunto deve possuir uma referência principal. Outros documentos devem apontar para ela, evitando cópias que possam divergir.

Quando houver conflito entre documentos, identificar e resolver a divergência antes de implementar o comportamento afetado.

---

# 3. Priorizar Funcionamento Local com Dependências Explícitas

As funções essenciais devem ser projetadas para funcionamento local.

A capacidade de cada recurso funcionar sem internet deverá ser verificada conforme seus dispositivos, integrações e serviços.

Não presumir funcionamento offline apenas porque o recurso aparece no Home Assistant.

Serviços externos podem ser utilizados quando necessários, com suas dependências e limitações documentadas.

A implementação deve distinguir:

- perda de internet;
- perda do acesso remoto;
- indisponibilidade de uma integração;
- indisponibilidade do próprio sistema local.

Essas situações podem ter consequências diferentes e não devem ser apresentadas como uma única falha genérica.

---

# 4. Aproveitar Integrações Existentes

Aplicar a diretriz de integrações definida na Visão Geral: avaliar primeiro os recursos disponíveis no Home Assistant.

Uma integração deve ser escolhida pelo suporte efetivo às necessidades do projeto, considerando funcionamento, manutenção e dependências.

Quando houver uma limitação relevante, documentá-la e comparar alternativas antes de desenvolver uma conexão própria.

Padrões abertos e independência de fabricante devem orientar a avaliação quando forem adequados à necessidade.

A escolha entre protocolos não deve seguir uma ordem universal: cada tecnologia deverá ser avaliada conforme sua função, os equipamentos e o contexto da residência.

---

# 5. Tratar Privacidade e Segurança desde a Definição

Privacidade, permissões e segurança devem ser consideradas desde o planejamento de cada recurso.

Antes da implementação, identificar:

- quais dados serão utilizados;
- onde serão processados;
- quando poderão sair da rede local;
- quem poderá acessar informações e executar ações;
- quais consequências uma falha poderá causar;
- quais validações serão necessárias.

Ações críticas devem receber regras e validações proporcionais ao risco.

Não escolher mecanismos como biometria ou reconhecimento facial apenas como demonstração de segurança. Sua necessidade e viabilidade devem ser justificadas na arquitetura.

A Atlas Home não deve ser apresentada como substituta de equipamentos certificados de segurança ou de dispositivos médicos.

---

# 6. Manter a IA dentro das Regras do Produto

A inteligência artificial pode interpretar solicitações, explicar informações, conversar e auxiliar os moradores.

Seu uso deve respeitar permissões, configurações e limites de autonomia já aprovados.

Decisões críticas não devem depender exclusivamente da IA.

O resultado de um comando precisa ser confirmado pelo sistema ou pelo equipamento correspondente. Uma resposta da assistente não comprova a execução.

A apresentação dessas informações deve seguir o documento de Tom de Voz.

---

# 7. Separar Responsabilidades

Componentes e integrações devem possuir responsabilidades identificáveis.

Modularidade não significa ausência de dependências. Quando existirem dependências, elas devem ser explícitas e compreensíveis.

Evitar:

- duplicar a mesma responsabilidade em diferentes partes;
- criar módulos sem uma necessidade concreta;
- assumir que todo componente funciona isoladamente;
- estruturar o produto em torno de nomes ainda não definidos.

A organização técnica e os nomes dos componentes serão consolidados na arquitetura.

---

# 8. Projetar Também para Falhas

Cada recurso deve considerar o que acontece quando sua execução falha ou não pode ser confirmada.

A interface deve distinguir informação atual, informação antiga, resultado pendente e indisponibilidade.

Não apresentar sucesso presumido nem esconder limitações conhecidas.

As regras específicas já aprovadas para estados, câmeras e notificações permanecem em [Estados da Casa, Câmeras e Notificações](04-estados-cameras-e-notificacoes.md).

Este documento não redefine esses comportamentos.

---

# 9. Desenvolver por Entregas Concluídas

A Atlas Home poderá evoluir continuamente, mas cada fase e entrega deve possuir um objetivo e um critério de conclusão.

Concluir uma etapa antes de abrir outra, respeitando a sequência aprovada do projeto.

Ideias futuras devem ser registradas para avaliação posterior, sem ampliar silenciosamente o trabalho em andamento.

Preparar a evolução quando houver uma necessidade real, evitando complexidade prematura.

Uma entrega pode estar concluída e estável mesmo que o produto continue evoluindo.

---

# 10. Processo de Desenvolvimento

Cada funcionalidade deverá seguir uma sequência proporcional à sua complexidade:

1. Definição do problema e do objetivo.
2. Levantamento dos requisitos e das limitações.
3. Avaliação dos recursos existentes.
4. Definição da arquitetura necessária.
5. Registro da solução proposta.
6. Protótipo, quando necessário.
7. Implementação.
8. Verificação do funcionamento e das situações de falha.
9. Aprovação da entrega.

Antes da implementação, os requisitos e as decisões necessários ao recurso devem estar documentados.

Uma tecnologia ou hipótese avaliada em protótipo não deve ser apresentada como solução definitiva sem validação.

---

# 11. Limite deste Documento

Esta Filosofia orienta o processo de desenvolvimento.

Ela não escolhe tecnologias específicas, define o MVP ou substitui a arquitetura.

Mudanças que afetem decisões aprovadas devem ser discutidas e registradas, mantendo coerência entre documentação, implementação e experiência dos moradores.

---

# Status do Documento

Versão: 1.0

Status: Aprovado
