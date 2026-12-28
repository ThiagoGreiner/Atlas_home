# Estados da Casa, Câmeras e Notificações

> Registro das regras de comportamento aprovadas para a Atlas Home. Este documento define requisitos; não confirma funcionalidades implementadas.

# 1. Responsabilidade

Este documento é a referência para a prioridade entre estados, a reativação automática das câmeras e as notificações correspondentes.

A [Paleta de Cores](../00-brand-book/03-paleta-de-cores.md) define sua representação cromática. O Pulse Nebula deverá seguir estas regras, sem redefini-las.

# 2. Estados simultâneos

A prioridade para a representação predominante no Pulse é:

1. Emergência.
2. Segurança ou Férias.
3. Câmeras desativadas.
4. Boa Noite.
5. Casa Ativa.

A prioridade visual não elimina outras condições: indicadores complementares devem informar condições simultâneas e equipamentos afetados.

Segurança e Férias representam configurações de proteção. Sua ativação não garante que todos os equipamentos estejam disponíveis.

# 3. Câmeras desativadas

A indicação global de câmeras desativadas exige que existam câmeras cadastradas e que a desativação da captura de todas as câmeras abrangidas pela configuração esteja confirmada.

Se apenas algumas estiverem desativadas, essa informação será exibida individualmente.

Câmeras sem comunicação ou sem confirmação de estado não podem ser consideradas desativadas.

Essa condição não significa processamento totalmente local nem ausência de outras formas de coleta de dados.

# 4. Reativação automática

A Atlas Home deve enviar o comando para reativar todas as câmeras cadastradas quando ocorrer qualquer um destes eventos:

- ativação do modo Férias;
- ativação do modo Segurança pela saída de todos os moradores;
- entrada da casa em Emergência.

A ação substitui a configuração anterior de câmeras desativadas, ocorre automaticamente e não solicita confirmação naquele momento.

A regra deve estar explícita na configuração de privacidade para que os moradores conheçam essa exceção.

## Comando e confirmação

Enviar o comando não equivale a confirmar a reativação.

A interface deve distinguir câmeras com reativação confirmada daquelas cuja reativação falhou ou não pôde ser confirmada. Não deve declarar sucesso global enquanto houver câmeras pendentes.

Exemplos de mensagens:

- “Câmeras reativadas automaticamente porque o modo Segurança foi ativado.”
- “Não foi possível confirmar a reativação de uma ou mais câmeras.”

A notificação deve identificar o motivo da ação e, em caso de falha ou confirmação parcial, os equipamentos afetados.

## Encerramento dos modos

Não está definido o desligamento automático das câmeras ao encerrar Segurança, Férias ou Emergência.

A implementação não deve presumir esse retorno. A indicação de câmeras desativadas só poderá voltar após nova aplicação e confirmação da desativação.

# 5. Falhas individuais

A indisponibilidade isolada de um dispositivo não substitui a cor predominante do Pulse. O dispositivo afetado recebe indicação própria.

A gravidade depende da função do equipamento e do contexto.

Se uma câmera ou sensor necessário ao monitoramento estiver indisponível, a interface deve informar:

> Monitoramento parcialmente indisponível.

O aviso deve identificar os equipamentos afetados. Quando a configuração Segurança ou Férias estiver ativa, sua representação permanece, acompanhada do aviso, sem sugerir funcionamento integral.

# 6. Notificações

Devem gerar notificações:

- mudanças de configuração relevantes;
- reativação automática das câmeras e seu resultado;
- eventos de segurança;
- falhas relevantes de monitoramento.

Atualizações rotineiras permanecem disponíveis para consulta, sem gerar notificações excessivas.

O aviso “Monitoramento parcialmente indisponível” deve aparecer no painel e ser enviado a todos os dispositivos cadastrados para receber notificações, incluindo os celulares.

Dispositivos desconectados poderão receber o aviso ao recuperar a conexão; entrega imediata não deve ser presumida.

# 7. Pontos ainda pendentes

- Critérios e tratamento de incerteza para determinar que todos os moradores saíram.
- Recursos necessários em cada modelo e integração para confirmar captura desativada ou câmera reativada.
- Comportamento das câmeras ao encerrar Segurança, Férias ou Emergência.
- Detalhes técnicos de entrega, atualização e encerramento dos avisos.

Esses pontos devem ser definidos antes da implementação, sem alterar silenciosamente as decisões registradas.

# Status do Documento

Versão: 1.0

Status: Regras aprovadas; detalhamento técnico pendente.
