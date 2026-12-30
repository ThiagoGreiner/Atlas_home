# Conceitos Fundamentais da Atlas Home

> Este documento estabelece o significado dos principais termos utilizados na documentação e na experiência da Atlas Home.

O glossário define o vocabulário do projeto. Ele não confirma funcionalidades implementadas nem substitui os documentos responsáveis por regras e decisões específicas.

---

# 1. Atlas

Empresa de software responsável pelo desenvolvimento de produtos próprios e soluções digitais para clientes.

Sua identidade institucional está definida no [DNA da marca Atlas](../00-brand-book/00-dna-da-marca.md).

A empresa não deve ser confundida com o produto Atlas Home.

---

# 2. Atlas Home

Produto de automação residencial da Atlas, construído sobre o Home Assistant e destinado à experiência dos moradores.

Sua identidade está definida no [DNA do produto](../00-brand-book/00-dna-do-produto.md), e seu escopo geral está registrado na [Visão Geral](00-visao-geral.md).

---

# 3. Plataforma

Conjunto organizado de recursos, interfaces e integrações que compõem a solução.

Neste projeto, o termo se refere à Atlas Home, salvo indicação explícita de outro contexto.

---

# 4. Home Assistant

Base utilizada pelo projeto para integração de dispositivos e serviços e para automação residencial.

Home Assistant e Atlas Home não são nomes equivalentes: a Atlas Home utiliza essa base para oferecer sua experiência de produto.

---

# 5. Atlas Core

Nome utilizado na documentação para o núcleo lógico de funcionamento da Atlas Home, cuja presença e atividade são representadas visualmente pelo Pulse Nebula.

Suas responsabilidades, seus componentes e sua relação técnica com o Home Assistant ainda serão definidos na arquitetura.

O nome não comprova a existência de um serviço independente ou de uma implementação concluída.

---

# 6. Módulo

Parte funcional da plataforma, com responsabilidade definida.

A existência de módulos não implica ausência de dependências entre eles.

A divisão técnica e os nomes dos módulos serão consolidados na arquitetura. Exemplos antigos de nomes não devem ser tratados automaticamente como componentes aprovados.

---

# 7. Integração

Conexão que permite à plataforma utilizar informações ou capacidades de um dispositivo ou serviço.

O suporte deve ser verificado conforme o equipamento e as funções necessárias.

Uma integração pode possuir dependências locais ou externas.

---

# 8. Interface e Dashboard

Interface é o meio pelo qual o morador consulta informações e interage com a plataforma.

Dashboard é uma apresentação gráfica de informações e controles da residência.

O uso desses termos não determina se a implementação será um dashboard personalizado do Home Assistant ou uma aplicação independente.

---

# 9. Painel Residencial

Tablet utilizado como referência inicial da experiência da Atlas Home dentro da residência.

É um dispositivo de apresentação e interação. Não deve ser confundido automaticamente com o equipamento que executa o sistema.

---

# 10. Assistente Atlas

Forma conversacional de interação com a Atlas Home.

Pode interpretar solicitações, responder, explicar e auxiliar dentro das permissões e regras do produto.

A assistente não representa toda a plataforma.

Sua comunicação segue o [Tom de Voz](../00-brand-book/07-tom-de-voz.md).

---

# 11. Pulse Nebula

Elemento de expressão visual da Atlas Home.

Representa presença, atividade, estados e interações conforme sua documentação própria.

Sua animação não comprova, por si só, escuta ativa, funcionamento de um serviço ou execução de uma ação.

Referência: [Pulse Nebula](../00-brand-book/04-pulse-nebula.md).

---

# 12. Estado da Casa

Condição da residência relevante para seu funcionamento e sua apresentação aos moradores.

Diferentes condições podem coexistir.

O estado predominante apresentado pelo Pulse é uma escolha de representação, conforme as prioridades aprovadas, e não significa que todas as demais condições deixaram de existir.

Os significados e as regras estão registrados em [Estados da Casa, Câmeras e Notificações](04-estados-cameras-e-notificacoes.md).

---

# 13. Modo

Configuração de comportamento da residência, como Segurança ou Férias, que pode reunir regras e ações.

Um modo pode influenciar o estado apresentado pela interface.

A distinção entre modo e estado não determina uma estrutura técnica de implementação.

---

# 14. Condição Técnica

Situação de funcionamento de um dispositivo, integração ou serviço.

Exemplos:

- indisponibilidade;
- atualização;
- sincronização.

Uma condição técnica isolada não deve ser tratada automaticamente como estado global da casa.

---

# 15. Câmeras Desativadas e Indisponibilidade

Câmeras desativadas significa captura desativada intencionalmente, com confirmação conforme as regras aplicáveis.

Indisponibilidade significa ausência de comunicação ou acesso necessário para conhecer ou utilizar o equipamento.

Uma câmera indisponível não pode ser presumida desativada.

A indicação de câmeras desativadas também não significa que todo processamento da plataforma seja local.

---

# 16. Automação e Cena

## Automação

Regra que executa ações quando condições ou eventos definidos são atendidos, respeitando permissões e configurações.

## Cena

Conjunto de configurações desejadas para dispositivos, aplicado em uma situação definida.

Uma cena descreve a configuração pretendida. Sua ativação não comprova que todos os equipamentos atingiram o resultado solicitado.

---

# 17. Dispositivo

Equipamento utilizado ou integrado à experiência da Atlas Home.

Exemplos incluem sensores, lâmpadas, câmeras, fechaduras e o tablet do painel.

Os recursos disponíveis dependem do equipamento e de sua integração.

---

# 18. Área, Ambiente e Cômodo

Área é o termo utilizado na documentação técnica para organizar um espaço físico da residência e seus dispositivos.

Ambiente é o termo utilizado na interface para apresentar essa organização aos moradores.

Cômodo é uma expressão cotidiana que pode ser utilizada quando adequada ao espaço mencionado.

Essa convenção de vocabulário não estabelece novos níveis de organização ou uma hierarquia técnica entre os termos.

---

# 19. Morador, Usuário e Permissão

Morador é uma pessoa que vive na residência.

Usuário é uma identidade utilizada para acessar a plataforma.

Permissão determina quais informações e ações estão disponíveis para essa identidade.

Esses termos não são equivalentes. Viver na residência não implica acesso irrestrito ao sistema.

A organização de contas, perfis e permissões será definida na arquitetura.

---

# 20. Comando, Confirmação e Resultado

Comando é uma solicitação de ação enviada ao sistema ou a um equipamento.

Confirmação de envio significa que o comando foi encaminhado. Não equivale à confirmação de execução.

Resultado confirmado exige informação suficiente para afirmar o que efetivamente aconteceu.

Quando não houver confirmação, a interface deve comunicar a incerteza conforme o Tom de Voz.

---

# 21. Funcionamento Local e Acesso Remoto

Funcionamento local é a operação de um recurso no ambiente da residência, conforme suas dependências.

Acesso remoto é a conexão de um usuário autorizado à plataforma quando estiver fora da rede local.

Acesso remoto e processamento em nuvem são conceitos diferentes. A forma de acessar a casa não determina, por si só, onde todas as funções são executadas.

As dependências de internet devem ser identificadas por recurso.

---

# 22. IA Local e IA Online

## IA Local

Inteligência artificial executada na infraestrutura local definida para o projeto.

Sua classificação não garante que todos os demais componentes da plataforma estejam livres de serviços externos.

## IA Online

Inteligência artificial executada por um serviço externo, acessado pela rede.

Sua utilização deverá respeitar as permissões, os dados autorizados e as dependências documentadas.

A escolha de modelos e ferramentas pertence à arquitetura.

---

# 23. Privacidade e Segurança

Privacidade trata do controle e do tratamento dos dados, incluindo coleta, processamento, acesso e compartilhamento.

Segurança trata da proteção de pessoas, ambientes, dados e sistemas.

Esses princípios são mais amplos que os nomes de modos ou indicadores utilizados na interface.

As regras específicas não devem ser deduzidas apenas de uma cor ou de um rótulo.

---

# 24. MVP

Recorte da primeira versão do produto, com funcionalidades e critérios de conclusão explicitamente definidos.

O MVP da Atlas Home ainda precisa ser consolidado.

Uma necessidade registrada ou uma capacidade pretendida não entra automaticamente nesse recorte.

---

# Status do Documento

Versão: 1.0

Status: Aprovado
