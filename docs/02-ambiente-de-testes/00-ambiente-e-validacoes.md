# Ambiente de Testes e Resultados Validados

> Registro da instalação utilizada nos primeiros testes funcionais da Atlas Home e dos resultados observados.

Este documento descreve o ambiente de testes existente. Não define a arquitetura definitiva nem comprova a implementação da experiência própria da Atlas Home.

As definições gerais permanecem na [Visão Geral](../01-visao-geral/00-visao-geral.md).

## 1. Objetivo

Disponibilizar uma instalação local do Home Assistant para avaliar integrações e validar controles com equipamentos existentes, sem aquisição de hardware nesta etapa.

O primeiro equipamento integrado e testado foi a TV da Sala de estar.

## 2. Computador Utilizado

| Item | Configuração verificada |
|---|---|
| Fabricante e modelo | Dell Inspiron 15 3535 |
| Sistema operacional | Windows 11 Pro, 64 bits |
| Processador | AMD Ryzen 5 7520U, com 4 núcleos e 8 processadores lógicos |
| Memória utilizável pelo Windows | Aproximadamente 7,2 GB |
| Armazenamento | SSD NVMe de 512 GB |
| Conexão utilizada | Wi-Fi |
| Virtualização | Hyper-V habilitado e em funcionamento |

O computador continua sendo utilizado para outras atividades.

A disponibilidade de memória varia conforme os aplicativos abertos e deve ser verificada antes de iniciar a máquina virtual.

## 3. Máquina Virtual

| Item | Configuração |
|---|---|
| Nome | Atlas Home - Home Assistant |
| Plataforma | Hyper-V |
| Geração | 2 |
| Memória | 2 GB, com alocação fixa |
| Processadores virtuais | 2 |
| Disco virtual | Capacidade de 32 GB, com crescimento conforme o uso |
| Sistema instalado | Home Assistant OS, a partir da imagem oficial 18.4 para Hyper-V |
| Rede | Rede virtual externa vinculada ao Wi-Fi do computador |
| Inicialização automática com o Windows | Desativada |

A imagem utilizada na instalação não determina a versão atual de todos os componentes do Home Assistant, que possuem atualizações próprias.

A inicialização da máquina virtual foi confirmada, e a interface do Home Assistant foi acessada pelo navegador do computador.

## 4. Configuração Inicial

Foram concluídas:

- criação da conta proprietária;
- conclusão do assistente de configuração inicial;
- acesso ao painel padrão do Home Assistant;
- integração da TV pela integração Roku;
- atribuição da TV ao ambiente Sala de estar.

O painel utilizado nos testes é o padrão do Home Assistant. A interface própria da Atlas Home ainda não foi implementada.

## 5. TV Integrada

| Item | Identificação |
|---|---|
| Fabricante | AOC |
| Modelo | 50U7045/78G |
| Sistema da TV | Roku TV |
| Integração utilizada | Roku, disponível no Home Assistant |
| Ambiente | Sala de estar |

A primeira tentativa de integração apresentou falha de conexão.

Uma consulta realizada pelo computador confirmou que a TV respondia pela rede e retornava o modelo informado.

Após o usuário habilitar o controle por aplicativos móveis na TV, a integração passou a funcionar.

## 6. Resultados Validados

Os resultados abaixo foram confirmados pelo usuário durante os testes pelo Home Assistant.

| Função | Resultado |
|---|---|
| Desligar a TV | Funcionou |
| Ligar a TV | Funcionou |
| Aumentar o volume | Funcionou |
| Diminuir o volume | Funcionou |
| Ativar o mudo | Funcionou |
| Abrir a Netflix | Funcionou |
| Selecionar a entrada HDMI utilizada pelo Xbox | Funcionou |

A abertura da Netflix não comprova controle completo da reprodução dentro do aplicativo.

A seleção do HDMI utilizado pelo Xbox confirma o controle da entrada da TV. Não confirma integração ou controle direto do Xbox Series S.

Os testes demonstram funcionamento nas condições observadas. Ainda não houve avaliação prolongada de estabilidade.

## 7. Cópia de Segurança

O usuário confirmou:

- criação de um backup pelo Home Assistant;
- download do arquivo de backup;
- armazenamento da chave de restauração.

Ainda não foram confirmados:

- armazenamento de uma cópia fora deste computador;
- restauração bem-sucedida a partir do backup.

O arquivo de backup, a chave de restauração e as credenciais não fazem parte deste repositório.

## 8. Limitações Atuais

- O Home Assistant depende de o computador e a máquina virtual permanecerem ligados.
- A suspensão, o desligamento ou a reinicialização do computador interrompem sua execução durante esse período.
- A máquina virtual compartilha memória e processamento com os demais aplicativos.
- A comunicação com a TV depende da disponibilidade da rede local e do aparelho.
- O funcionamento dos controles sem internet ainda não foi testado.
- A recuperação após reiniciar o Home Assistant, a máquina virtual ou o computador ainda não foi validada.
- A interface própria da Atlas Home ainda não está implementada.

## 9. Equipamentos e Recursos Adiados

### Lâmpadas

A lâmpada apresentada possui identificação insuficiente para confirmar sua compatibilidade. Ela não foi integrada nem testada.

A avaliação de outras lâmpadas ou de uma futura aquisição ficará para outra etapa, mediante verificação do modelo e da integração.

### Xbox Series S

Foi utilizado como referência para testar a seleção de entrada HDMI da TV. Sua integração direta permanece sem validação.

### Assistente e celular

A Assistente Atlas e o acesso pelo celular foram adiados para versões posteriores, conforme decisão do usuário.

## 10. Continuidade

Antes de ampliar o ambiente, os próximos trabalhos propostos são:

1. Confirmar uma cópia do backup fora deste computador.
2. Registrar os testes de recuperação e de funcionamento sem internet quando forem realizados.
3. Definir e aprovar o recorte do primeiro painel Atlas Home, utilizando a TV como dispositivo real de teste.

Esses trabalhos não devem ser apresentados como concluídos antes de sua execução e verificação.

## Status do Documento

Versão: 1.0

Status: Aprovado

Os resultados funcionais indicados foram confirmados pelo usuário. As verificações pendentes estão identificadas neste documento.
