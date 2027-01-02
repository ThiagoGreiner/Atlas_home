# Plano de Validação Técnica do Frontend Atlas Home

## 1. Objetivo

Verificar a viabilidade de adaptar o frontend do Home Assistant, reaproveitando seus recursos e preservando a instalação funcional existente.

Esta avaliação não corresponde à implementação da interface final da Atlas Home.

## 2. Versões de Referência

| Componente | Referência inicial |
|---|---|
| Core | 2026.12.4 |
| Frontend | 20261125.7 |
| Supervisor | 2026.12.4 |
| Home Assistant OS | 18.4 |

Essas versões foram consultadas na instalação existente.

O código experimental deverá partir da referência correspondente ao frontend instalado. As ferramentas de desenvolvimento deverão seguir os requisitos dessa referência, com registro do commit e das versões efetivamente utilizadas.

Não atualizar componentes apenas para iniciar a avaliação.

## 3. Preservação da Instalação Atual

Antes de testes que alterem configurações ou dados:

- criar e baixar um backup atualizado;
- confirmar a disponibilidade da chave de restauração;
- guardar uma cópia fora deste computador;
- registrar a configuração da máquina virtual;
- definir e verificar o procedimento de retorno.

A instalação atual não receberá substituição experimental do frontend, restauração de backup ou alterações administrativas para testar a arquitetura.

Arquivos de backup, credenciais e dados privados permanecerão fora do repositório público.

## 4. Separação dos Testes

### Etapa A — Código e interface sem conexão à casa

Preparar uma cópia de desenvolvimento do frontend em diretório próprio, separado da instalação atual.

Verificar:

- obtenção do código da referência escolhida;
- instalação das ferramentas e dependências;
- execução das verificações previstas pelo projeto;
- compilação sem modificações;
- apresentação de uma alteração visual pequena e identificável.

Quando houver dados de demonstração, identificá-los como fictícios.

### Etapa B — Instalação de teste isolada

Preparar uma instância separada para avaliar autenticação, configurações e operações administrativas.

Utilizar dados de teste e manter desativadas conexões capazes de executar ações na residência.

Não conectar simultaneamente duas instalações restauradas às mesmas integrações sem avaliar seus efeitos.

A escolha entre uma instalação limpa de testes e uma cópia da instalação existente dependerá do procedimento de isolamento e recuperação definido antes da execução.

### Etapa C — Validação com a TV real

Após as etapas anteriores, definir uma janela de teste para conectar o frontend experimental à instalação que controla a TV.

Qualquer configuração necessária nessa instalação deverá ser identificada previamente, justificada e acompanhada de procedimento de reversão.

Não considerar um frontend conectado à instalação atual como ambiente isolado: seus comandos podem afetar dispositivos e configurações reais.

## 5. Recursos do Computador

Na consulta inicial deste plano, havia aproximadamente 0,77 GB de memória livre.

A preparação deverá considerar:

- memória disponível antes de cada etapa;
- espaço necessário para código, dependências e arquivos de compilação;
- compatibilidade das ferramentas com o ambiente escolhido;
- possibilidade de executar as etapas em momentos separados.

Não pressupor que o computador comporte compilação e duas instalações do Home Assistant simultaneamente.

Se for necessário desligar temporariamente a máquina virtual atual para liberar recursos, combinar a interrupção antes de executá-la. Seu disco e suas configurações deverão permanecer preservados.

## 6. Matriz de Validação

| Área | Verificação | Critério de aprovação |
|---|---|---|
| Código de referência | Compilar o frontend original antes das adaptações. | Processo reproduzível, com versões registradas. |
| Interface derivada | Aplicar uma alteração visual mínima. | Alteração aparece sem impedir navegação e controles básicos. |
| Autenticação | Entrar, sair e renovar a sessão. | Fluxo funcional, sem contornar a autenticação existente. |
| Estados | Receber informações e mudanças de estado. | Interface distingue dados recebidos, desconexão e ausência de informação. |
| TV | Repetir os controles já validados. | Resultado observado no aparelho e retorno coerente na interface. |
| Integrações | Percorrer configuração e opções em ambiente de teste. | Identificar formulários, etapas externas, erros e componentes reaproveitáveis. |
| Automações | Criar, editar, desativar e remover uma automação inofensiva de teste. | Fluxo preservado e dados de teste identificáveis. |
| Usuários | Avaliar usuários administrativos e não administrativos de teste. | Registrar permissões efetivas e limitações encontradas. |
| Backups | Criar, baixar e restaurar na instalação isolada. | Recuperação verificada sem restaurar sobre a instalação atual. |
| Instalação | Carregar a interface derivada no ambiente de teste. | Método documentado, sem depender de alterações manuais não reproduzíveis. |
| Retorno | Remover a alteração experimental. | Ambiente retorna à referência anterior pelo procedimento documentado. |

A conclusão de uma operação na API não será tratada automaticamente como confirmação do resultado físico no dispositivo.

## 7. Autenticação e Apresentação Completa

Distinguir dois testes:

- frontend servido separadamente e conectado a um Core;
- frontend servido pelo Core da instalação de teste.

O primeiro pode ajudar a avaliar telas e controles, mas não comprova sozinho que entrada, configuração inicial e recuperação poderão apresentar a experiência Atlas.

A validação deverá abranger essas partes antes de aprovar o método definitivo de distribuição.

## 8. Resultados Esperados

Ao concluir a avaliação, registrar:

- versões e ferramentas utilizadas;
- testes executados e suas evidências;
- funcionalidades reaproveitadas;
- adaptações necessárias;
- limitações e dependências encontradas;
- comportamento de instalação e retorno;
- proposta de organização do código;
- questões que ainda impeçam a implementação principal.

O resultado poderá confirmar a direção aprovada ou indicar ajustes necessários. Limitações não deverão ser omitidas para considerar a avaliação concluída.

## 9. Fora desta Avaliação

Não fazem parte deste plano:

- desenho final das telas;
- implementação completa da planta, dos favoritos ou do Pulse;
- habilitação de novas funções de segurança;
- execução de ações críticas;
- alteração do Core sem justificativa específica;
- publicação de uma distribuição pronta para uso.

## Status

Versão: 1.0

Status: Aprovado
