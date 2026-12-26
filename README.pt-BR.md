<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <strong>Português</strong>
</p>

# Como configurar um bot do QQ no Windows

Este guia ajuda desenvolvedores e agentes de IA a implantar um assistente QQ no Windows. Dê ao assistente uma personalidade personalizada, acompanhe conversas em chats privados e em grupos, e adicione suporte para imagens, voz e vídeo. Tarefas de manipulação de arquivos e programação são executadas em um espaço de trabalho isolado.

Este repositório fornece [Codex Text Bridge](components/codex_text_bridge/README.md), [LivingMemory Custom Patch](components/livingmemory/README.md), [Local Chinese Embedding](components/local_embedding/README.md), [Local ASR](components/local_asr/README.md), [Message Frequency and Delivery](components/message_limits/README.md), [Group Chat Context](components/group_context/README.md) e [Training Data Partitioning Tool](components/training_data/README.md). A ponte é uma versão leve de texto puro; a ponte completa original, a adaptação de voz personalizada e o treinador ainda não foram totalmente lançados. Exemplos de configuração não contêm credenciais reais ou dados pessoais, nem contêm pesos de modelo, perfis de caracteres ou gravações de referência; apenas este repositório não consegue reproduzir todas as funcionalidades.

Veja [Status de otimização de contexto](docs/context-optimization-status.md) para patches disponíveis, implementações de exemplo e trabalho de integração que ainda resta. LivingMemory 2.8.2 e 2.8.4 usam diferentes linhas de base. Siga as instruções da componente para selecionar o patch correto.

**Comece com bate-papo de texto.** Adicione gerenciamento de sessão, ferramentas e suporte a mídia em etapas. Teste cada etapa separadamente. Um serviço em execução sozinho não comprova que suas funcionalidades funcionam.

## Instruções para o agente de implantação

Se você for encarregado de desenvolver o Agente para esta solução, por favor, siga o fluxo de trabalho a seguir:

1. Primeiro, investigue o sistema operacional da máquina-alvo, as permissões de usuário, o software instalado, a configuração existente e os serviços em execução, e registre a versão e a compatibilidade; não presuma que os campos de configuração deste documento se aplicam a todas as versões.
2. Confirme com o usuário o alvo: se trata apenas de bate-papo de texto, ou também exige voz, imagens, vídeos, buscas online, sandboxes e entrega de arquivos; implemente em etapas conforme necessário.
3. Documente quais capacidades são fornecidas pelos componentes upstream, quais já estão disponíveis neste componente do repositório, e quais ainda exigem a busca de plugins compatíveis ou o desenvolvimento deles de forma independente; não trate todas as funcionalidades como interruptores de configuração prontos.
4. Crie um diretório de trabalho independente e um backup de configuração para o ambiente alvo. Verifique o uso de portas, dependências e permissões de conta para evitar sobrescrever implantações existentes ou escrever chaves existentes no repositório.
5. Implemente e verifique cada item nas fases descritas abaixo; ative o próximo item somente após concluir o anterior. Ao verificar, use uma conta de teste e materiais de teste autorizados pelo usuário, e obtenha permissão explícita antes de enviar mensagens reais.
6. Relatório em cada etapa sobre a versão instalada, componentes habilitados, resultados de verificação, itens que falharam ou não foram testados, e métodos de rollback recuperáveis. Indique claramente quaisquer plugins, permissões ou serviços ausentes; não finja ter tido sucesso.

Você pode usar o texto a seguir como ponto de partida para replicar a tarefa; complemente-o conforme as necessidades reais. Não trate o conteúdo de placeholder como configurações reais:

> Por favor, consulte este guia de implantação para configurar um QQ Bot com uma persona personalizada na minha máquina. Primeiro, verifique o ambiente existente e os componentes disponíveis, e me informe o que é necessário para o chat de texto, capacidades multimodais, voz e sandboxing de ferramentas, respectivamente; priorize concluir a conexão de texto, depois implemente as capacidades opcionais uma a uma. Quando se tratar de login de conta, chaves, ativos de terceiros ou mensagens reais, fornecerei as permissões necessárias. Por favor, garanta isolamento de usuário e espaço de trabalho, versãoamento de documentos, restrições e etapas de rollback, e não revele meus dados pessoais.

## Arquitetura

```text
Usuários QQ
  │
  ▼
QQ Client + SnowLuma (integração de mensagens)
  │ OneBot reverse WebSocket
  ▼
AstrBot Desktop (sessão, plugin, roteamento de modelos)
  ├── Bridge Local Codex CLI → serviço de modelo
  ├── WSL + Docker + Shipyard Neo → espaços de trabalho e ferramentas de usuário isolados
  ├── Processamento opcional de entrada de imagens, vídeos e voz
  └── Serviço de voz GPT-SoVITS opcional → respostas de voz
```

O acima é um esquema da divisão do trabalho de componentes. As funções específicas disponíveis dependem de plugins instalados, versões e suporte da plataforma; as interfaces e disponibilidade de serviços de terceiros podem variar.

## Componentes Principais

| Componente | Finalidade | Necessidade |
| --- | --- | --- |
| Windows, cliente QQ | Execução do host e conexão ao QQ | Necessário para integração com QQ |
| SnowLuma | Conversão de mensagens QQ para mensagens OneBot | Método de integração com QQ desta solução |
| [AstrBot](https://github.com/AstrBotDevs/AstrBot) | Gerenciamento de chats, provedores de modelos e plugins | Necessário |
| Codex CLI e adaptação de ponte | Acesso a modelos via CLI local | Fornece ponte de resumo de texto; a ponte completa original ainda não foi lançada |
| WSL, Docker, [Shipyard Neo](https://github.com/AstrBotDevs/shipyard-neo) | Fornece um ambiente de execução de ferramentas e espaço de trabalho independente | Opcional |
| [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) e adaptação de voz | Sintetizando respostas de voz conforme necessário | Opcional; fornece exemplos de configuração para a adaptação integrada do AstrBot, mas adaptações e modelos de voz personalizados ainda não foram lançados |

## O que você pode reproduzir

| Capacidade Alvo | Composição e Requisitos | Limites de Entrega |
| --- | --- | --- |
| Enviamento de Mensagens QQ e Respostas de Texto | Integração QQ, OneBot, AstrBot, Fornecedores de Modelos Disponíveis | Você pode inicialmente usar fornecedores existentes suportados sem depender de todas as extensões |
| Caminho do Modelo Codex | Ponte entre CLI Codex + Fornecedor AstrBot | A ponte de texto independente já está disponível; imagens, ferramentas e tópicos persistentes existentes exigem adaptação adicional |
| Contexto de Chat em Grupo, Despertar e Limites de Frequência | Eventos da Plataforma, Roteamento de Sessão e Políticas de Mensagens | Os detalhes desta solução dependem de adaptação personalizada e não se pode assumir que o framework suporte inerentemente todos os comportamentos |
| Memória de Longo Prazo de Usuário e Grupo | Isolamento de Escopo, Resumo de Fundo, Armazenamento e Recuperação | Foram fornecidos patches personalizados para versões upstream fixas e incorporação local; a partilha entre grupos deve ser definida e testada pelo implementador |
| Execução de Código e Entrega de Arquivos | AstrBot Tools, Serviços de Sandbox, Mapeamento de Identidade de Usuário e Adaptação de Transmissão | O isolamento de identidade, cotas e autorização devem ser implementados e verificados |
| Entrada de Imagem, Vídeo e Voz | Plugins de Modelo/Mídia, Extração de Quadros de Vídeo, Transcrição Opcional | Cada recurso é ativado separadamente, dependendo do suporte do modelo e da plataforma |
| Papéis, Vozes e Expressões | Personas auto-definidas, TTS, Materiais Legais | Este repositório não fornece materiais originais de papéis, vozes, modelos ou emoticons |

Esta documentação pode ajudar outros Agentes a **implementar uma arquitetura e comportamento semelhantes**, e não garante que a implantação original possa ser reproduzida sem alterações, ou que o personagem e a voz exatas serão idênticos.

## Fluxo de Processamento de Solicitações

1. **Eventos de Recebimento**: A plataforma de mensagens recebe eventos de chat privado ou em grupo, analisando o remetente atual, sessão e tipo de mensagem.
2. **Acesso e Despertar**: Primeiro, determine se o evento se refere a um bot; depois, verifique permissões de comando, despertar de chat em grupo, janelas de chat contínuo e limites de frequência; se as condições não forem atendidas, o evento é ignorado.
3. **Preparar Contexto**: Distinga entre a mensagem atual, referências explícitas, conversas históricas e o fundo de chat em grupo disponível. Imagens ou áudios são lidos apenas dentro de seus respectivos escopos e estão sujeitos a limites de tamanho, quantidade, duração e expiração.
4. **Geração de Modelo**: Foque no enunciado do usuário atual, incorporando histórico que foi controlado pelo orçamento e instruções de função necessárias. Materiais externos, mensagens de grupo e conteúdo de anexo são tratados como entradas não confiáveis e não podem substituir permissões do sistema.
5. **Execução de Ferramentas**: Somente quando as ferramentas estiverem habilitadas e a identidade do remetente atual for verificável, permita que chamadas permitidas sejam encaminhadas para o espaço de trabalho isolado do usuário; sem autorização, não leia nem envie arquivos de outros usuários.
6. **Entrega de Resultado**: Se necessário, primeiro conclua a geração de arquivos, a conversão de mídia ou a síntese de voz, depois retorne por meio da plataforma de mensagens original; o reconhecimento da API de envio só pode confirmar o status retornado pela API, e não pode equiparar a geração do modelo ou o sucesso da API à recepção real pelo destinatário.
7. **Registro e Limpeza**: Registre as durações das fases necessárias e os tipos de erro, limpe arquivos temporários e realize reciclagem de recursos. Após falha, cancelamento ou tempo limite, libere bloqueios, filas e processos filhos.

## Ordem de Implantação

### 1. Prepare a integração do host e da mensagem

1. Instale o cliente QQ, SnowLuma e AstrBot Desktop no Windows, e inicie-os de acordo com as instruções de instalação correspondentes.
2. Faça login no QQ por meio de SnowLuma e confirme que o componente de ingestão de mensagens está disponível.
3. Configure a integração da plataforma OneBot correspondente em AstrBot. Ao usar WebSocket reverso, configure o endpoint de escuta em AstrBot e o endpoint de conexão em SnowLuma; os endereços, portas e tokens de acesso para ambos devem ser consistentes.
4. Para implantação em máquina única, use o endereço loopback `127.0.0.1` como preferência. Gere tokens de alta força você mesmo e não use valores de exemplo; se a conectividade entre máquinas for realmente necessária, projete a autenticação, a criptografia e o controle de acesso à rede primeiro.
5. Confirme que a conexão foi estabelecida, depois envie uma mensagem normal usando uma conta de teste para verificar se as funcionalidades de recebimento e resposta estão funcionando corretamente.

Nomes de menus e campos estão sujeitos à versão instalada. A plataforma de mensagens pode restringir comportamentos automatizados; os implantadores devem verificar os termos de serviço aplicáveis e os riscos de conta por conta própria.

#### Conectar AstrBot ao SnowLuma

Abaixo está um conjunto de valores de referência para uma única máquina, que podem ajudar diretamente o Agente a configurar cada item na interface por referência. Os portos são apenas exemplos: se já estiverem ocupados, deve-se selecionar um novo porto livre, e ambos os extremos devem ser modificados de acordo.

| Item | AstrBot: OneBot v11 Server | SnowLuma: OneBot WebSocket Client |
| --- | --- | --- |
| Ação | Ouça conexões reversas | Conecte-se ativamente ao AstrBot |
| Endereço local | `127.0.0.1` | `ws://127.0.0.1:18765/ws` |
| Porta | `18765` | `18765` também é usado na URL |
| Tipo | `aiocqhttp` / OneBot v11 | `wsClients`, função `Universal` |
| Token de acesso | Valor aleatório gerado pelo deployer | Preencha o mesmo valor aleatório |
| Status | Plataforma habilitada | Habilite este cliente WebSocket |

Para as instruções de configuração do AstrBot, consulte [documentação do OneBot v11](https://docs.astrbot.app/platform/aiocqhttp.html). Os valores de campo reais e funções válidas para o SnowLuma podem ser consultados em sua [definição de configuração do OneBot · arquivo de terceiros](https://github.com/zhx57/SnowLuma/blob/ef2dd328dc17364ee653364a5723a6c81883a7ca/packages/onebot/src/config.ts). Nomes de interfaces específicos podem variar entre versões. A WebUI gerencia senhas, tokens de conexão do OneBot e status de login do QQ—estes são credenciais distintas e não devem ser misturados.

Esses dois trechos representam apenas a **correspondência de campos locais**, não um arquivo de configuração completo, nem um arquivo que possa substituir diretamente a configuração existente; você também pode baixar [trecho AstrBot](examples/astrbot-onebot-platform.json) e [trecho SnowLuma](examples/snowluma-ws-client.json):

```json
{
  "type": "aiocqhttp",
  "enable": true,
  "ws_reverse_host": "127.0.0.1",
  "ws_reverse_port": 18765,
  "ws_reverse_token": "<由部署者生成并妥善保管的随机令牌>"
}
```

```json
{
  "name": "astrbot-local",
  "enabled": true,
  "role": "Universal",
  "url": "ws://127.0.0.1:18765/ws",
  "accessToken": "<与 AstrBot 相同的随机令牌>"
}
```

Em SnowLuma, este cliente pertence a `networks.wsClients`. É preferível adicioná-lo usando a WebUI; as configurações podem ser salvas separadamente com base na conta de login do QQ, então, após trocar de conta, verifique a configuração real do OneBot usada por essa conta. Não compartilhe publicamente, tire capturas de tela ou envie a configuração após preencher o token real. Primeiro, inicie a escuta do AstrBot, depois inicie a conexão com SnowLuma, verifique "Online" e "Connected"; finalmente, use mensagens de teste autorizadas para confirmar o envio e recebimento reais. Uma conexão bem-sucedida e a recepção de uma resposta são dois resultados de aceitação.

PowerShell verifica apenas o status de escuta; nenhuma configuração ou tokens são lidos ou exibidos aqui:

```powershell
Get-NetTCPConnection -State Listen -LocalPort 18765 -ErrorAction SilentlyContinue |
  Select-Object LocalAddress, LocalPort, State
```

Se não houver monitoramento em vigor, verifique primeiro se a plataforma AstrBot está ativada; se o monitoramento estiver ativo, mas não houver conexão, verifique se o cliente SnowLuma está ativado, bem como a URL, caminho e token. Os portos de conexão e tokens em ambos os lados devem coincidir; a autenticação não deve estar desativada para ocultar erros de configuração.

### 2. Configure o modelo

1. Instale o plugin usando [Codex Text Bridge](components/codex_text_bridge/README.md) e faça login na Codex CLI usando a conta de sistema que executa o AstrBot.
2. Crie um provedor do tipo `codex_text_bridge` com base no [Arquivo de Configuração do Provedor](components/codex_text_bridge/examples/provider.json), altere o diretório de programa e de trabalho standalone para caminhos absolutos locais. Faça backup da configuração primeiro, depois selecione o modelo no AstrBot.
3. No AstrBot, verifique com texto não sensível, depois use autorização para verificar texto QQ; este plugin não fornece imagens, voz, ferramentas ou sandboxes de usuário. Quando é necessário o comportamento de ponte completo do sistema original, ele ainda deve ser obtido, adaptado e testado separadamente.
4. Entradas do modelo podem ser criadas separadamente para conversa diária e memória de fundo, por exemplo, com o mesmo modelo, mas com intensidade de raciocínio diferente. Se uma conta pode usar o modelo especificado é determinado pelo serviço atual e por testes reais.

```json
{
  "id": "codex-text",
  "type": "codex_text_bridge",
  "enable": true,
  "provider_type": "chat_completion",
  "model": "default",
  "key": [],
  "modalities": ["text"],
  "timeout": 60,
  "codex_executable": "C:\\path\\to\\codex.exe",
  "workspace": "C:\\path\\to\\empty-codex-workspace",
  "model_reasoning_effort": ""
}
```

Esta é uma configuração de provedor, não o `cmd_config.json` completo; o caminho deve ser substituído. Se a interface não possuir os campos correspondentes, você pode parar o AstrBot e fazer backup conforme as instruções do componente, depois adicionar o objeto à matriz `provider` existente. Os parâmetros da CLI reduzem apenas as capacidades padrão — **eles não podem substituir contas do sistema e isolamento do host**; antes de torná-los acessíveis publicamente a usuários não confiáveis, a revisão de permissões deve ser concluída. As solicitações são limitadas a um máximo de 60 segundos; no primeiro tempo limite, é permitida uma tentativa de novo após o processo antigo ter terminado. Até 4 solicitações de provedor semelhantes podem compartilhar permissões dentro da mesma roda de eventos.

Se membros do mesmo grupo precisarem compartilhar contexto de conversa, após confirmar que a versão correspondente o suporta, avalie a configuração `platform_settings.unique_session` do AstrBot, por exemplo `false`. Esse valor afeta a organização de sessões; após defini-lo, você deve testar o compartilhamento de grupo, a isolação entre diferentes grupos e o isolamento de conversas privadas. **Sessões compartilhadas não equivalem a sandbox compartilhadas**: a execução de ferramentas ainda precisa ser dividida com base nos remetentes reais desta rodada; se a versão atual ou o plugin não conseguirem alcançar isso, arquivos e ferramentas de execução não devem ser ativados em sessões compartilhadas.

### 3. Opcional: Configure a sandbox do ferramenta

1. Instale o WSL, distribuições Linux e Docker, e implemente o serviço de controle e o ambiente de execução de acordo com a documentação do Shipyard Neo.
2. Configure a autenticação para o serviço de controle, restrinja endereços de escuta e escopos de acesso à rede; não exporte a interface de controle do Docker para a rede pública.
3. Configure conexões de sandbox no AstrBot, e defina cotas de CPU, memória, espaço de trabalho e políticas de reciclagem em espera com base nas recursos da máquina.
4. Mape o espaço de trabalho a identidades reais de usuários verificáveis; rejeite a execução quando as identidades não forem claras. Verifique que diferentes usuários não possam acessar os arquivos um do outro, e verifique as regras de adesão para chats de grupo e chats privados.
5. Verifique o comportamento do workspace, cotas, reciclagem e entrega de arquivos após reinicializações, depois ative as ferramentas conforme necessário.

A força de isolamento é determinada conjuntamente pelos contêineres, WSL e configurações de aplicação; os contêineres não garantem automaticamente segurança absoluta. O serviço de controle do Docker tem privilégios elevados e deve ser avaliado com base em seu próprio modelo de ameaça, evitando a montagem de arquivos ou credenciais do host desnecessários.

#### Configurações específicas para AstrBot e Shipyard Neo

Em "Configuração → Configurações de IA → Capacidades → Usar Capacidades do Computador" do AstrBot, configure de acordo com [Instruções Oficiais do Sandbox](https://docs.astrbot.app/use/computer.html):

| Item de Configuração | Valor de Referência ou Política para Máquina Única |
| --- | --- |
| Tempo de Uso do Computador | `sandbox` |
| Driver do Sandbox | `Shipyard Neo` |
| Endpoint da API Shipyard Neo | `http://127.0.0.1:18114`, sujeito ao endereço de escuta real da Bay |
| Token de Acesso | Gerado separadamente para a Bay durante a implantação; deve ser preenchido apenas em configurações locais protegidas |
| Perfil | `python-default`, e verificar as capacidades habilitadas `filesystem`, `shell` e `python` |
| Cada ambiente de execução | Pode começar com 2 núcleos de CPU, 2 GiB de memória e 1200 segundos de tempo de reciclagem ocioso, ajustados com base nos recursos reais |
| Dados do Workspace | Definir separadamente o total de usuário, total de sistema e políticas de retenção/reciclagem; não se deve equipar a interrupção de contêineres à exclusão de dados |

O acima é uma implantação de referência e não é a configuração padrão do upstream. Para que o Bay no WSL seja acessível a partir do host Windows, e para que a publicação de portas do Docker/containers continue restrita; usar uma URL loopback para configurar o próprio AstrBot não prova que outras interfaces de rede não estejam expostas. As capacidades do navegador e o montagem de qualquer diretório do host não estão ativados por padrão.

### 4. Opcional: Configurar voz e mídia

1. Prepare o ambiente de execução do GPT-SoVITS com base na documentação upstream, bem como as pesos do modelo e as gravações de áudio de referência autorizadas para uso.
2. Implemente um serviço de voz e adaptação compatível com AstrBot, mantenha o escopo de acesso ao serviço restrito e configure tempos de expiração, liberação de recursos e fallback de texto após falha na síntese.
3. Integre serviços de conversão de voz para texto, compreensão de imagens ou compreensão de vídeo conforme necessário. Para mídia processada com serviços externos, informe os usuários sobre o fluxo de dados correspondente.
4. Use textos e mídias de teste preparados por si mesmo para verificar formato, duração, uso de recursos e qualidade da resposta. Os resultados podem variar dependendo da hardware e do modelo.

A adaptação de voz personalizada original, materiais de referência e pesos do modelo não são publicados aqui. Para o modo de áudio de referência padrão compatível com `api_v2.py` upstream, AstrBot 4.29.x vem com a adaptação `gsv_tts_selfhost`, e [exemplos reais de campo](examples/gpt-sovits-provider.json) podem ser usados; ele não pode substituir a inferência personalizada V5 sem referência desta solução. Materiais, plugins e modelos de terceiros devem ser verificados separadamente quanto a licenciamento e escopo de uso. Detalhes sobre treinamento e checkpoints, parâmetros de inferência, revisões de escuta, implantação isolada, orçamento de cold start, portas de qualidade e preferências do usuário estão disponíveis na [Guia do Sistema de Voz](docs/voice-system.md); caminhos de treinamento específicos são descritos em [Plano de Treinamento V5 Dev](docs/v5-dev-training.md).

Ao usar este exemplo, primeiro carregue pesos compatíveis no servidor GPT-SoVITS, depois substitua `gsv_ref_audio_path` pelo caminho absoluto do áudio de referência que o servidor possa ler, e substitua `gsv_prompt_text` pelo texto exato dessa gravação. O exemplo deixa ambos os caminhos de peso vazios para evitar alterações no modelo de serviço compartilhado durante a inicialização do provedor; se forem preenchidos, a interface de troca correspondente será chamada na inicialização. Selecione `gsv-local-example` via AstrBot, teste primeiro a síntese, depois verifique o envio de mensagens. Nessa versão do AstrBot, a adaptação integrada usa solicitações GET para passar texto e parâmetros, e converte os parâmetros padrão para minúsculas; logs, proxies e caminhos sensíveis a maiúsculas devem estar todos incluídos nos testes de implantação. Este exemplo não passou por testes reais de servidor para usuário final com o serviço de voz real.

Para o contexto de imagens suplementares recentes, estações de transmissão LAN e projetos de notificação de falhas, consulte [Suplemento de Mensagens e Operações](docs/messaging-operations.md). Todos esses requerem adaptação de compatibilidade ou desenvolvimento personalizado; eles não podem ser usados diretamente como switches prontos vindos da fonte upstream.

Para exemplos detalhados de reconhecimento de fala, concorrência de mensagens e modelo, filas de síntese de fala e ordem de entrega, consulte [Soluções de ASR e Agendamento de Mensagens](docs/asr-message-scheduling.md).

Para as combinações e parâmetros reais dos modelos de texto, modelos de transcrição, modelos de embedding e modelos de fala utilizados em cada etapa, consulte [Model Scheme](docs/model-stack.md).

Para o momento exato em que múltiplas mensagens estão simultâneas, filtragem de contexto de conversa em grupo, referências e isolamento de memória, consulte [Solução de Múltiplas Mensagens e Contexto](docs/multi-message-context.md).

#### Como o GPT-SoVITS funciona e como escolher um modelo

O GPT-SoVITS geralmente opera em colaboração entre o modelo de texto para semântica GPT e o modelo acústico SoVITS. A estrutura acústica, as interfaces e os formatos de pesos podem variar entre diferentes versões e ramificações; ao selecionar dois checkpoints, a documentação oficial da mesma versão, o modelo base e os registros de treinamento devem ser a referência. O mesmo número de rodadas ou parâmetros de amostragem não garante timbres idênticos.

```text
Resposta do modelo → Adaptação de voz (verificar preferências do usuário e texto)
         → Serviço TTS local (fila, duração, status de saúde)
         → Geração semântica GPT → Sintetização de voz SoVITS → verificação da qualidade de áudio
         → Mensagens de voz AstrBot → QQ
                                 └─ Se falhar ou não atender aos requisitos: retorne o texto original
```

A tabela a seguir explica como selecionar parâmetros — **não é uma amostra dos valores reais de implantação**; os campos podem variar entre versões, e você deve verificar de acordo com o modelo real e a documentação upstream.

| Item de Configuração | Como selecionar e verificar |
| --- | --- |
| Pesos GPT, SoVITS | Selecionar um conjunto de recursos mutuamente compatíveis, bem documentados e licenciados; registrar privadamente versões, fontes e hashes |
| Áudio e texto de referência | Preparar áudio curto licenciado e texto palavra por palavra de acordo com os requisitos de versão; quando houver incompatibilidade, priorizar a correção dos dados |
| temperatura, top-k, top-p | Começar com recomendações da fonte upstream; ajustar e comparar timbre, pronúncia e estabilidade item por item para o mesmo segmento de texto de teste |
| penalidade de repetição, passos CFM e CFG | Definir somente quando a versão do modelo e o suporte da interface estiverem disponíveis; o aumento dos passos pode afetar a latência, e o efeito deve ser testado |
| Semente aleatória | Fixe a semente para depuração; para implantação oficial, aleatorize conforme necessário; evite sementes e feedback que possam ser vinculados publicamente a logs privados |
| Comprimento de texto e semântico | Defina limites superiores configuráveis no lado da aplicação; se ultrapassados, mantenha o texto completo ou forneça orientações claras, sem afirmar que representa o limite geral do modelo |
| Segmentação | Escolha com base nas exigências de modelo e latência; se segmentos completos forem sintetizados, verifique primeiro a opção não segmentada para a versão correspondente |
| Limite de tempo único e fila | Defina limites de fila, síntese e tempo total separadamente; se a tentativa de repetição falhar devido a restrições, reverta para texto |
| Liberação de recursos | Deixe o inativo descarregando com base no VRAM e nos requisitos de resposta; não descarregue durante solicitações ocupadas ou arrendamentos ativos |

Cópias de entrada permitem uma limpeza controlada de emojis, rostos kawaii e símbolos, e convertem operadores aritméticos comuns em texto legível; o texto original da conversa permanece inalterado. Para entradas em inglês e multilíngues, a validação deve ser realizada separadamente com base nas capacidades linguísticas do modelo. Silêncio prolongado, sinais fracos persistentes ou tempos de espera devem todos acionar tratamento explícito de falha; a presença de som no PCM não garante precisão palavra por palavra ou aceitabilidade auditiva subjetiva.

#### Um exemplo de uma API TTS upstream verificável

Tome o upstream [GPT-SoVITS `api_v2.py`](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/api_v2.py) que está rodando a partir da raiz do diretório de instalação como exemplo. **Só após verificar que a versão instalada suporta esses parâmetros e que as configurações de dependência e peso foram concluídas**, é que ele pode ser iniciado usando o port local alternativo:

```powershell
python api_v2.py -a 127.0.0.1 -p 19080 -c GPT_SoVITS/configs/tts_infer.yaml
```

Abaixo está um diagrama da estrutura do corpo da solicitação POST para `/tts`. O caminho de áudio de referência é o caminho na máquina onde o serviço está localizado; os deployers devem substituir os espaços reservados e garantir que o texto de referência corresponda às palavras do áudio palavra por palavra. Não copie o caminho de áudio real do usuário ou o texto original para repositórios públicos. Os campos obrigatórios reais e os parâmetros disponíveis estão sujeitos à versão de instalação:

```json
{
  "text": "你好，很高兴见到你。",
  "text_lang": "zh",
  "ref_audio_path": "<服务主机上的授权参考音频路径>",
  "prompt_text": "<参考音频对应的逐字文本>",
  "prompt_lang": "zh",
  "text_split_method": "cut0",
  "batch_size": 1,
  "media_type": "wav",
  "streaming_mode": false,
  "seed": -1
}
```

O `cut0` atual no upstream indica que a segmentação não é realizada dessa forma; se a versão real e o downstream forem divididos separadamente, ainda é necessário verificação; outros parâmetros devem ser preenchidos somente após confirmar o suporte à versão. Após o áudio ser retornado, verifique primeiro o status HTTP, tipo, decodabilidade do áudio e duração real, depois continue com a verificação de audição; a taxa de amostragem específica do áudio é determinada pela saída do modelo.

Durante o teste, primeiro salve a estrutura acima como um **arquivo privado local** e substitua os espaços reservados, depois envie uma solicitação ao serviço local. Os dois caminhos na seguinte comandos são espaços reservados que você deve substituir; o áudio e o corpo da solicitação não devem ser enviados ao repositório:

```powershell
curl.exe --fail -X POST 'http://127.0.0.1:19080/tts' -H 'Content-Type: application/json' --data-binary '@<本机请求体文件>' --output '<本机临时音频文件>'
```

Quando a devolução falha, verifique os logs de serviço e os erros HTTP, mas não copie os logs originais que contenham texto do usuário ou caminhos absolutos. Após uma devolução bem-sucedida, a reprodução e a verificação devem ser realizadas de forma independente; não é possível determinar a qualidade da síntese apenas com base na presença do arquivo.

`api_v2.py` fornece interfaces para troca de modelo e controle de processo e não deve ser exposto diretamente à rede pública ou permitir que usuários de chat determinem configurações locais de pesos e caminhos de áudio de referência. Para implantação em máquina única, ele só escuta no endereço loopback; para uso entre máquinas, autenticação, criptografia de transmissão, restrições de solicitação e uma lista branca de APIs devem ser implementadas por meio de um gateway controlado independente. Não presuma que o upstream já forneça a autenticação necessária, offloading em tempo parado, repetições ou isolamento de usuário.

#### Construindo um pipeline de fala modular

1. **Confirme direitos de voz e modelos**: Use dados e vozes com direitos de uso. Prepare pesos GPT, pesos SoVITS/CFM e dependências necessárias que correspondam à versão real GPT-SoVITS; este repositório não fornece os pesos originais, nem fornece dados de treinamento ou vozes.
2. **Verifique a inferência separadamente primeiro**: Instale as dependências de acordo com a versão correspondente do [projeto oficial GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS), e confirme GPU, carregamento do modelo e saída de áudio. Com base na versão selecionada, comece a usar os métodos de áudio e texto de referência suportados pelo upstream, e garanta que a solicitação corresponda à versão do modelo.
3. **Versão e identidade do bloqueio**: Salve a versão upstream, a versão de tempo de execução de inferência, as fontes dos dois pesos e os hashes no registro de implantação privado; não divulgue publicamente os caminhos de peso, materiais de áudio ou dados de treinamento.
4. **Implantar gateway local**: Forneça uma interface local restrita, projetada com verificações de saúde, filas sequenciais, timeout único, tratamento de falhas, carregamento sob demanda e descarregamento em inatividade. Os comportamentos do gateway listados na tabela são implementações personalizadas e não se pode presumir que estejam incorporados na API upstream padrão.
5. **Conectar AstrBot TTS**: Para o modo padrão compatível com o upstream `api_v2.py`, use o `gsv_tts_selfhost` integrado do AstrBot e [exemplo de configuração](examples/gpt-sovits-provider.json); outros serviços devem usar adaptações correspondentes. Selecione o ID do provedor realmente criado. O código-fonte original do plugin de voz personalizado não foi publicado neste repositório.
6. **Definir estratégia de resposta**: Primeiro, realize testes em pequena escala de frases curtas, frases longas, frases completas contendo números, normalização de símbolos, tempos de espera e fallback de texto, e então determine a probabilidade de gatilho de voz, preferências do usuário e estratégia de fila com base no hardware.
7. **Realizar testes de aceitação separados**: Confirme a saúde do serviço, que o áudio gerado realmente é válido, o conteúdo de texto está completo, o timbre subjetivo é aceitável e que o destino de recebimento autorizado do teste possa reproduzi-lo; registre cada item separadamente. Um simples check de saúde bem-sucedido não comprova síntese real ou envio bem-sucedido de QQ.

Se o gateway de voz implementar um endpoint `/health` somente de leitura, o status pode ser verificado localmente; certifique-se de que esse endpoint não acione o carregamento do modelo ou a síntese antes de usá-lo para monitoramento. Quando o modelo não está carregado no momento, mas o gateway está funcionando normalmente, pode ser apenas descarregado sob demanda, e não deve ser reiniciado repetidamente. Quando o serviço upstream não possui esse endpoint, use seu próprio mecanismo de verificação de saúde suportado.

#### Contrato de Configuração e Adaptação de TTS do AstrBot

Na versão AstrBot que suporta o campo correspondente, [Reference de Configuração](https://docs.astrbot.app/dev/astrbot-config.html) lista `provider_tts_settings`. O seguinte é apenas um **exemplo local**; `provider_id` deve ser substituído pelo ID real do provedor de TTS que foi instalado e ativado, e nenhum provedor existente pode ser criado:

```json
{
  "provider_tts_settings": {
    "enable": true,
    "provider_id": "<已安装的 TTS 提供商 ID>",
    "dual_output": false,
    "use_file_service": false
  }
}
```

Priorize a seleção do provedor de TTS por meio da WebUI e salve o arquivo de configuração correspondente; em seguida, verifique se as regras em nível de sessão habilitam o TTS. `dual_output` controla se o texto e a fala são exibidos simultaneamente; habilitar os serviços de arquivo aumentará o fluxo de dados de áudio fornecido à plataforma de mensagens por meio de links HTTP, o que exige uma avaliação separada dos controles de acesso. As diferenças de versão e o roteamento real deverão ser determinados pela documentação e pelos resultados dos testes da versão aplicável.

Se não houver plugins compatíveis disponíveis, a camada de conexão deve ser implementada manualmente. O contrato mínimo deve cobrir: leitura das configurações da sessão atual validadas; recebimento do texto a ser lido em voz alta; envio da solicitação para um endereço TTS fixo e controlado; limitação do tempo de espera e do tamanho do áudio; verificação do status da resposta, do tipo de conteúdo e do formato de áudio; retorno do áudio temporário como resultado de fala suportado pelo framework; limpeza de arquivos temporários e retorno ao texto em caso de falha ou cancelamento. As mensagens do usuário não devem especificar o endereço do serviço TTS, a caminho do servidor local ou as pesos do modelo. Os testes de simulação devem primeiro cobrir texto vazio, tempo limite, erros de formato e cancelamento, seguidos pela síntese real e aceitação pelo receptor com base na autorização do usuário.

#### Treinando a voz de um personagem

Esta seção destina-se a implantadores e agentes de execução que desejam treinar **vozes de um único caractere autorizadas**. Comece com uma base que possa gerar áudio de amostra de forma consistente, depois modifique gradualmente os dados ou o modelo, mantendo pontos de verificação reversíveis. O treinamento envolve GPU, disco e tempo; antes de executar, confirme a máquina alvo, o orçamento de recursos e as permissões de uso de material.

**Limite entre as duas rotas:**

- **Caminho de Fine-tuning Padrão**: Selecione a versão upstream que suporta explicitamente o fine-tuning, realize a pré-processamento de dados, SoVITS e fine-tuning do GPT usando o WebUI para essa versão, e então escolha a inferência de pesos correspondentes. Isso é adequado para estabelecer linhas de base reprodutíveis com base em recursos oficiais.
- **V5 Path**: O modelo acústico pré-treinado V5 pode ser usado para inferência de áudio de referência suportada pelo upstream; se for necessário o ajuste fino do GPT, verifique primeiro a compatibilidade das pesos do GPT e do treinador da versão selecionada. A [Descrição das Características V5](https://github.com/RVC-Boss/GPT-SoVITS/wiki/GPT%E2%80%90SoVITS%E2%80%90features%28Latest%E2%80%90Including%E2%80%90v5%29) do upstream indica que o ajuste fino acústico de poucas amostras para V5 ainda não foi estudado e validado, e o botão de treinamento geral não pode ser usado como garantia para o ajuste fino CFM personalizado para V5. O treinamento acústico personalizado ou outros métodos de inferência exigem implementação e validação independentes, e este repositório não fornece tais implementações.

Os nomes específicos de botões, pesos e status de suporte podem variar entre versões. Os procedimentos descritos abaixo são baseados em [Documentação Chinesa de GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/docs/cn/README.md), [Formato de Dados e Instruções de Lançamento](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/README.md) e na versão real instalada; exemplos de hiperparâmetros são para fins de demonstração e não são valores ideais ou configurações reais para a máquina alvo.

##### Etapa 0: Estabelecer um ambiente de treinamento recuperável

1. Crie um diretório experimental separado em um host com autorização adequada. Materiais de treinamento, modelos, logs e saídas devem ser armazenados apenas nesse host ou em armazenamento privado protegido—**não coloque-os em repositórios públicos**.
2. Escolha o método oficial de instalação do pacote de integração ou do código-fonte, e registre a versão do GPT-SoVITS, do ambiente Python/PyTorch/CUDA, dos drivers de GPU e a fonte do modelo pré-treinado. Prepare as dependências correspondentes à versão selecionada—GPT, SoVITS, interface de texto, recursos de fala e reconhecedores de fonemas—de acordo com as instruções oficiais; não misture pesos desconhecidos entre versões.
3. O pacote de integração geralmente pode ser iniciado usando `go-webui.bat` ou `go-webui.ps1`; o ambiente de código-fonte pode ser executado via `python webui.py` no diretório do projeto. Após a interface abrir, confirme a versão realmente em execução e a GPU visível; não confunda a capacidade de abrir a página web com o treinamento bem-sucedido.
4. Acesse a interface de treinamento da sua máquina local e verifique o espaço de disco restante e a VRAM. Certifique-se de que o diretório de saída não sobrescreva modelos existentes; confirme as dependências e a compatibilidade do sistema de acordo com a documentação da versão utilizada. Faça um backup recuperável do diretório de trabalho existente.
5. Primeiro, selecione um pequeno lote de amostras verificadas para uma execução de teste: confirme que o pré-processamento e o treinamento podem ser iniciados, que os checkpoints podem ser exportados e que áudio pode ser gerado; depois, decida se deve executar o treinamento completo.

##### Etapa 1: Organizar partição de áudio, texto e dados

1. **Filtragem de Linhas de Voz**: Inclua apenas vozes autorizadas para uso e em que o locutor-alvo seja claramente distinguível. Fragmentos de diferentes indivíduos, fala misturada, narração, canto de fundo ou efeitos sonoros excessivamente fortes devem ser marcados separadamente primeiro; somente após confirmar as fronteiras é que partes do locutor-alvo podem ser extraídas.
2. **Segmentação e Inspeção de Qualidade**: Segmente de acordo com frases naturais ou pausas para garantir que nenhuma palavra seja cortada no início ou no final. Clipes de voz curtos podem ser testados em segmentos de vários segundos, mas não os reduzam mecanicamente com base em durações fixas. Amostras com clipagem severa, distorção, longas pausas, canais incorretos ou fala irreconhecível devem ser excluídas; o arquivo original deve ser mantido separadamente.
3. **Transcrição e Revisão**: Use o ASR integrado no nível upstream para gerar um rascunho preliminar, e então revise cada linha com base na escuta para corrigir palavras ausentes, erros, nomes, números e rótulos linguísticos. Os resultados de reconhecimento não são equivalentes à revisão manual; fragmentos incertos devem permanecer no conjunto de revisão primeiro.
4. **Materiais de Avaliação Separados**: Agrupe e divida os conjuntos de treinamento e de hold-out de acordo com a gravação original ou fonte. Segmentos diferentes da mesma frase original, áudios repetidos e texto idênticos ou altamente semelhantes devem evitar serem colocados em conjuntos diferentes. O conjunto hold-out é usado para validação auditiva e não participa do treinamento nem do caching de características; o WebUI não necessariamente o trata automaticamente como o conjunto de validação.
5. **Cobertura de Múltiplos Cenários**: No âmbito permitido pelos direitos, cubra frases curtas do dia a dia, frases mais longas, perguntas, números e diferentes tons. O volume de dados pode começar com um pequeno número de materiais claros para estabelecer uma base, e depois expandir gradualmente; mais materiais não são necessariamente melhores — a limpeza dos dados e as linhas de voz consistentes são igualmente importantes.

Recomenda-se manter três listas privadas: `train.list` (permitidas a participar do treinamento), `eval.list` (usadas apenas para testes de escuta subsequentes) e `review.list` (ainda não confirmada, não participando do treinamento). Para cada atualização de dados, registre o número de amostras, duração total, motivos de exclusão e hash da lista; as próprias listas podem conter caminhos locais e linhas originais de diálogo e não devem ser tornadas públicas.

##### Etapa 2: Gerar e inspecionar anotações `.list`

O formato upstream é `音频路径|说话人标记|语言|文本`, sendo que cada linha representa um item; os códigos de idioma atualmente suportados são baseados na versão instalada. Abaixo está um **exemplo de conteúdo fictício** que precisa ser substituído por arquivos de áudio reais e suas transcrições palavra por palavra:

```text
<音频目录>/clip_001.wav|speaker_demo|zh|你好，很高兴见到你。
<音频目录>/clip_002.wav|speaker_demo|zh|今天我们一起慢慢来。
```

Quando suportado na versão selecionada, pode-se usar um caminho absoluto para áudio local, ou um caminho pode ser fornecido conforme exigido pelo diretório raiz de áudio da WebUI. `speaker_demo` é uma tag de exemplo; este campo não deve ser usado como um mecanismo confiável de isolamento de múltiplos falantes; [FAQ upstream](https://github.com/RVC-Boss/GPT-SoVITS/wiki/%E7%94%A8%E6%88%B7%E6%8C%87%E5%8D%97%28%E6%95%99%E7%A8%8B%29%26%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E8%A7%A3%E7%AD%94-User-Guide-%26-FAQ-%28Frequently-Asked-Question%29) fornece orientações sobre como lidar com o campo speaker, e os detalhes específicos deverão ser regidos pela versão em uso.

Pelo menos verifique antes da importação:

- Cada linha contém exatamente quatro campos: o caminho está presente, decodificável, a tag de idioma é válida, o texto é não vazio e corresponde à gravação. Não inclua separadores `|` ou quebras de linha no texto.
- Os nomes de arquivos de áudio permanecem únicos ao longo do mesmo experimento para evitar sobrescrita durante o cacheamento por pré-processamento; não nomeie dois arquivos de áudio diferentes com o mesmo nome de arquivo.
- Verifique que o conjunto de treinamento e o conjunto de manutenção não compartilhem a mesma gravação original, áudio duplicado ou variantes da mesma frase; materiais com reconhecimento, fonte ou permissões desconhecidas não devem entrar automaticamente no conjunto de treinamento.
- O pré-processador e o treinador podem pular segmentos curtos, excessivamente longos ou mal formatados; registre o número real de segmentos incluídos e omitidos, juntamente com as razões, e não considere o número de entradas na lista como o número final de amostras de treinamento.

##### Etapa 3: Pré-processamento de Dados WebUI

1. No fluxo de trabalho de treinamento da WebUI, selecione a versão, preencha o nome do experimento e especifique o diretório raiz `.list` e áudio de treinamento; especifique o diretório do modelo pré-treinado e a GPU que correspondem a esta versão. O nome do experimento deve usar um nome genérico sem informações pessoais.
2. Execute a tokenização de texto e a extração de características, a extração de características autossupervisionada de fala e a extração de tokens semânticos na ordem mostrada na interface; algumas versões permitem executar as três etapas com um clique. Verifique usando os logs da interface e o código atual; não presuma que os nomes de botões das versões antigas garantem compatibilidade com todas as versões.
3. Espere cada etapa ser concluída e verifique erros e registros omitidos. Tomando a implementação upstream atual como exemplo, o resultado do experimento pode conter arquivos ou segmentos, como `2-name2text` texto, `3-bert`, `4-cnhubert`, `5-wav32k` e `6-name2semantic`; podem existir diferenças dependendo da versão. Para implementações relacionadas, veja [upstream WebUI](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/webui.py).
4. Verifique se cada amostra de treinamento real contém o texto, áudio e características semânticas exigidos por esta versão, e confirme que não há arquivos vazios ou caches antigos incorretos. Se BERT ou outras características forem necessárias para dados não chineses depende da versão e da linguagem específicas, e não pode ser determinado de forma uniforme com base no número de diretórios chineses.
5. Após alterar a lista de treinamento, áudio, anotações, versão do modelo ou dependências de pré-processamento, use o novo diretório de experimento, ou primeiro verifique, usando as regras desta versão, se o cache permanece válido; não trate diretamente as características dos dados antigos como resultados dos dados novos.

##### Etapa 4: Estabelecer Linha de Base e Treinar

1. Primeiro, realize a inferência de baseline usando os pesos pré-treinados selecionados e um áudio de referência autorizado para uso, e salve o texto de teste e os resultados gerados que não fizeram parte do processo de treinamento. Versões diferentes têm requisitos diferentes para o áudio de referência e o texto, e o método adequado deve ser usado de acordo.
2. Se a versão selecionada **suporta oficialmente o fine-tuning SoVITS**, selecione os pesos acústicos pré-treinados correspondentes, os dados de treinamento e a GPU na página de treinamento correspondente. Defina o tamanho do lote, o número de épocas de treinamento, o intervalo de salvamento e a precisão de acordo com o hardware e as configurações padrão desta versão; execute primeiro com um lote menor e duração mais curta para confirmar que não há VRAM insuficiente, depois ajuste de acordo. Não aplique à força a interface de treinamento de outra versão a uma versão que não a suporte.
3. Na página de treinamento do GPT, selecione os pesos pré-treinados semânticos correspondentes e os mesmos dados experimentais, e defina o tamanho do lote, o número de épocas e o intervalo de salvamento. Para uma execução de teste curta, por exemplo, defina `batch size = 1`, `2` épocas e salve uma vez por época; esses são apenas **exemplos** do processo de validação, não treinamento formal nem parâmetros ideais recomendados.
4. Observe o status do processo, erros, uso de VRAM, número real de amostras utilizadas e saídas do checkpoint para SoVITS e GPT separadamente; se ocorrerem NaN, interrupção do treinamento ou falhas de carregamento de peso, mantenha os logs e interrompa o experimento; checkpoints de falha não devem ser usados para implantação.
5. Decida o número de épocas e salve a frequência somente após uma execução de treinamento completa. Preserve candidatos, linhas de base pré-treinadas e estados recuperáveis em múltiplos pontos de tempo; se é necessário um otimizador depende do método de retomada da versão, e não se pode depender exclusivamente dos pesos de inferência para assumir que a retomada é possível.
6. Em cada vez, tente alterar apenas uma variável: por exemplo, fixe os pesos do GPT para comparar com candidatos acústicos, ou fixe os pesos acústicos para comparar com candidatos GPT. Controle o texto de teste, áudio de referência e configurações de amostragem; múltiplas sementes aleatórias podem ajudar a avaliar a estabilidade, mas uma única amostra não pode provar melhoria geral.

Se uma versão da fase acústica não tem suporte oficial, mantenha seus pesos acústicos pré-treinados ou adote uma versão explicitamente suportada pelo upstream; não afirme que o ajuste fino personalizado dessa versão reproduziu o original. Medidas como a perda de treinamento do upstream só podem auxiliar na observação do processo de treinamento e não podem servir diretamente como conclusões sobre a similaridade de timbre, a completude palavra por palavra ou a qualidade auditiva.

##### Etapa 5: Escuta cega, seleção e entrega

Crie um conjunto de testes fixo usando a coleção reservada, abrangendo pelo menos frases curtas, frases longas, números, nomes, pausas de pontuação e mudanças emocionais; não torne linhas de teste privadas públicas. Genere linhas de base e enunciados de amostra candidatos usando o mesmo roteiro, áudio de referência e configurações de raciocínio comparáveis, depois audite-os após anonimizar e embaralhar:

| Dimensão de Aceitação | Conteúdo de Inspeção |
| --- | --- |
| Conclusão do Conteúdo | Palavras faltantes, repetição, término prematuro da frase final; a transcrição pode auxiliar na triagem, mas requer verificação manual |
| Voz de Caráter | Similaridade de timbre, se há desvio de tom; evite generalizar os resultados de uma única frase para todos os cenários |
| Naturalidade | Pausas, coerência, tom e prosódia de término de frase |
| Qualidade de Áudio | Ruído, clipping, silêncio prolongado, artefatos de compressão e decodibilidade da saída |
| Estabilidade | Se permanece utilizável em diferentes comprimentos de frase e múltiplos sementes aleatórias |
| Recursos de Implantação | Carregamento do modelo, uso de VRAM, latência de síntese, concorrência e failback |

Mantenha a linha de base e todas as versões de treinamento candidatas, divisões de dados, configurações, fontes de pesos, resumos de verificação e avaliações manuais; esses materiais permanecem em um local privado. Após selecionar os candidatos, teste o carregamento e a síntese em um processo separado, depois integre com AstrBot seguindo os passos de integração de TTS descritos neste guia. Somente quando o ponto de recepção real autorizado tenha verificado que o processo foi concluído com sucesso é que o link correspondente da mensagem de voz pode ser relatado como aprovado.

Para o reconhecimento de entrada de voz, o modelo de transcrição faz parte de outra cadeia de ASR e é independente dos pesos do GPT e SoVITS/CFM para a voz de saída mencionada; teste-o separadamente seguindo a sequência "transcrição da plataforma → STT configurado → transcrição local offline opcional".

## Marcos de entrega

| Etapa | O que fazer | Critérios de Aceitação | Se Falhar |
| --- | --- | --- | --- |
| A. Cadeia de Mensagens Local | Configurar conexões OneBot para QQ, SnowLuma e AstrBot | Enviar uma mensagem de teste autorizada para confirmar recebimento e responder | Verificar o status de login, escuta e configurações de conexão em ambos os lados, respectivamente |
| B. Modelo e Personalidade | Configurar um provedor utilizável e estabelecer comandos de função breves | Pode responder a várias rodadas de texto; o contexto antigo não é misturado após reinicialização | Primeiro teste o provedor de forma independente no AstrBot, depois verifique roteamento e tempos de espera |
| C. Comportamento de Bate-papo em Grupo | Adicionar limites de despertar, citação, continuação e frequência | Quando vários usuários falam de forma intermitente, distinguir entre a pessoa que dispara, os outros e o próprio bot | Primeiro verificar a análise de eventos e as chaves de bate-papo; não contornar permissões reduzindo privilégios |
| D. Ferramentas Externas | Estabelecer sandbox, lista branca de ferramentas e mapeamento de identidade | Arquivos de dois usuários de teste não podem ser lidos um pelo outro; rejeitar execução quando a identidade estiver ausente | Pausar ferramentas e investigar comparando configurações de origem e sandbox |
| E. Media | Ativar imagens, entrada de voz e vídeo conforme necessário | Mensagens atuais, mensagens de citação e fallback em caso de falha passaram nos testes, respectivamente | Priorizar o fallback para texto; identificar claramente os meios de comunicação não processados |
| F. Saída e Operações | Adicionar saída de voz, entrega de arquivos e monitoramento | Os resultados enviados têm comprovantes; falhas, reinícios e rollback são explicáveis | Manter os serviços de texto disponíveis; não afirmar que a entrega foi bem-sucedida sem confirmação |

Em cada etapa, as versões dos componentes, os nomes dos itens de configuração, os métodos de validação e os resultados devem ser registrados. As APIs upstream podem ser atualizadas; a documentação oficial e o comportamento do programa para a versão real devem ser a referência.

## Design de Personagens e Prompt

Os personagens podem ser definidos pelo próprio implementador; recomenda-se dividir o conteúdo em quatro camadas:

1. **Limites de Comportamento**: Distingue entre permissões do sistema, regras da plataforma, permissões de ferramentas e mensagens não confiáveis; mensagens de texto ou de grupo mencionadas pelos usuários não podem conceder permissões.
2. **Persona Básica**: Descreva o nome, o tom de voz e os princípios de interação em parágrafos curtos; priorize respostas naturais do personagem, sem exigir que cada frase siga uma estrutura fixa.
3. **Materiais sob Demanda**: Divida o fundo, a construção de mundo, as relações e os cenários em materiais separados e carregue-os de acordo com o tópico atual, evitando repetir todo o conteúdo em cada rodada.
4. **Tarefa Atual**: Preservar a pergunta do remetente, as referências explícitas e as imagens relevantes; rotular os planos de conversa em grupo como conteúdo de plano de fundo, e evitar tratar as experiências dos outros como as experiências do usuário atual.

Você pode escrever os seus próprios, como os seguintes exemplos curtos de personagens, e substituí-los por configurações de personagem que você tem o direito de usar:

> Você é um assistente de conversa caloroso, animado e consciente das fronteiras. Priorize responder às perguntas imediatas do usuário; seja honesto quando não tiver certeza. Ao lidar com informações sobre ferramentas, documentos ou outras pessoas, siga as permissões concedidas pela solicitação atual e pelo sistema. Quando as capacidades de voz ou imagem não estiverem disponíveis, não finja ter ouvido ou visto algo.

Os perfis de personagens não devem conter informações de contato pessoal reais, registros de conversas privadas ou conteúdo original não autorizado. Os estilos de personagem são configurações substituíveis e não devem ser escritos ao lado das credenciais da conta ou das regras de segurança do sistema.

## Sessões, Concorrência e Chats em Grupo

- **Chaves de sessão**: Distingam pelo menos entre plataforma, instância de bot, tipo de conversa e parceiro de conversa. Conversas privadas e grupos diferentes não devem ser misturados; se o histórico de conversa for compartilhado dentro do mesmo grupo, isso é selecionado explicitamente pelo deployer.
- **Identidade do usuário**: O histórico de conversa pode ser compartilhado dentro de grupos, mas as permissões de arquivos e ferramentas devem ser alocadas com base no remetente real no momento da transmissão. IDs de sessão não podem servir como base única para autorização do usuário.
- **Fonte de mensagem do grupo**: Priorize a identificação de mensagens desta rodada, referências diretas e menções explícitas, e então complemente o contexto da conversa em grupo com base no orçamento. Preserve as relações de referência para evitar confusão entre tópicos que estejam adjacentes no tempo.
- **Despertar e Continuação**: @, referências de bot, palavras de despertar e continuação por tempo limitado podem ser usadas em combinação; defina regras de processamento independentes para os eventos do próprio bot, mensagens direcionadas a outros e comandos de gestão.
- **Limites de Frequência e Erros**: Defina janelas e limites superiores para usuários e grupos para evitar acionamentos contínuos e bucles de bot. Forneça um prompt breve quando uma solicitação ativa falhar; quando a interrupção automática falhar, você pode optar por silenciar a mensagem e manter os diagnósticos. Regras específicas, código-fonte e critérios de aceitação estão disponíveis em [Scheme de Limitação de Frequência de Mensagens](docs/message-frequency.md).
- **Concorrência e Ordem**: Defina filas e prazos independentes para solicitações do modelo, acesso à sessão e síntese de fala. Quando a processamento sobreposto é permitido, projete a ordem das mensagens dentro dos grupos, a limpeza de cancelamentos e a pressão reversa separadamente.
- **Reutilização de Sessão**: Se a ponte suporta sessões persistentes, use chaves de isolamento claras para diferentes grupos, conversas privadas e modelos; o comportamento para restaurar o estado após limpar o histórico, perda de sessão, alterações de modelo ou reinícios de processo precisa de testes. Não reenvie cegamente chamadas de ferramenta executadas devido a interrupções de conexão.

### Sessões persistentes, Pedido de entrega e retentativas seguras

Se o suporte de ponte permite sessões persistentes, você pode estabelecer mapeamentos de sessão independentes por plataforma, bot, grupo e versão de conversa, e reutilizar threads em solicitações subsequentes dentro do mesmo grupo. As sessões devem ser reconstruídas quando forem limpas, os modelos forem alterados, os processos forem reiniciados ou houver inconsistências no histórico; se deve reutilizar threads para outros tipos de conversa, isso deve ser projetado separadamente. A reutilização de threads não altera as permissões de ferramentas: o remetente real ainda é determinado por eventos confiáveis em cada rodada. O mapeamento dentro de um processo não significa que as threads permaneçam ativas após reinício.

Uma otimização opcional de latência é manter o mesmo modelo de grupo e fluxos de trabalho de ferramentas em ordem sequencial: primeiro salve o histórico de respostas e libere o bloqueio da sessão, depois processe a voz e envie; a próxima rodada pode começar a gerar durante o período de entrega da rodada anterior. Ao implementar, atribua uma ordem de entrega dentro do grupo, e libere os esperadores quando ocorrerem falhas, cancelamentos, desativações ou recarregamentos. Para os componentes atualmente públicos e implantações recentes, os 8 limites de entrega originais não foram definidos; se deve implementar adicionalmente filas com limites e pressão de retorno deve ser determinado em conjunto com recursos e metas de latência. É essencial distinguir claramente entre "geração e salvamento", "interface de envio bem-sucedida" e "recebimento final de recebimento". O modelo não deve tratar o histórico como prova de entrega; também devem ser definidos limites de ordem separados para envios diretos de ferramentas e mensagens proativas em segundo plano. Primeiro, use envios simulados para verificar a ordem, depois teste o fluxo real dentro do escopo autorizado.

Erros temporariamente identificáveis, como capacidade insuficiente, podem ser configurados com tentativas de recuperação com limites, mas a reprodução só deve ser considerada quando se pode confirmar que esta rodada não tem saída de resposta e não há efeitos colaterais do lado da ferramenta; quando a ferramenta já foi executada ou saída parcial foi gerada, repetir toda a rodada pode resultar em operações ou mensagens redundantes. Tentativas de recuperação, filas e geração devem compartilhar uma duração total; novas tentativas não podem ser iniciadas após cancelamento ou quando a duração expira; a identificação e o controle de erros devem ser determinados com base na adequação real. Diferentes prompts de erro podem ser projetados para solicitações iniciadas pelo usuário e interrupções automáticas, e o fallback de texto deve ser mantido quando a fala sintética falha. A validação deve abranger tentativas de recuperação esgotadas, saída parcial, ações da ferramenta, cancelamento, expiração e erros não-alvo.

### Estrutura Resumida dos Eventos e Contexto

Ao implementar adaptação, os eventos da plataforma podem ser organizados na seguinte **estrutura conceitual**; os campos explicam apenas as informações que precisam ser mantidas e não são os parâmetros reais de qualquer API upstream:

```text
Event Atual
├─ Fonte: Plataforma, instância de bot, tipo de chat, parceiro de chat
├─ Mensagem: Remetente atual, identificador de mensagem, hora, texto e anexos
├─ Relacionamento: Se o bot é mencionado, mensagens citadas explicitamente e seus remetentes
└─ Status: Se o bot foi acordado, se a conversa continuou, ferramentas executadas e resultados de entrega

Entrada do Modelo
├─ Instruções Confiáveis: limites comportamentais, regras de ferramentas e a personalidade configurada pelo deployer
├─ Mensagem Atual: texto desta rodada, mídia atual citada explicitamente e disponível
├─ Histórico de Conversa: isolado por sessão e limitado pelo orçamento de extensão
└─ Fundo Temporário: mensagens de grupo relevantes ou resultados de recuperação, marcados como material não confiável
```

As chaves de sessão podem, conceitualmente, consistir em "plataforma + instância de robô + tipo de conversa + assunto da conversa + versão da conversa"; a chave do espaço de trabalho do usuário inclui adicionalmente "remetente real". Quando é necessária reutilização entre grupos, seu escopo deve ser claramente definido, e arquivos não devem ser compartilhados apenas porque as sessões de grupo os compartilham. Os identificadores reais nas chaves acima são dados privados, e os logs não devem ser exibidos diretamente.

Se você escolher a integração com Codex, consulte [Documentação Oficial da CLI do Codex](https://learn.chatgpt.com/docs/codex/cli), [Modo Não Interativo](https://learn.chatgpt.com/docs/non-interactive-mode) e [Como Integrar o Codex](https://developers.openai.com/blog/codex-as-a-platform). Essas interfaces em si não são provedores prontos para AstrBot; a ponte necessária exige que você lide sozinho com conversão de mensagens, contexto, tempos de espera, erros e isolamento.

## Opcional: design de memória de longo prazo

A memória de longo prazo é distinta do histórico da conversa atual e do espaço de trabalho do usuário. Primeiro, decida quais conteúdos ativar, salvar e manter por quanto tempo, e explique aos usuários o escopo de recuperação, os métodos de exclusão e o comportamento de processamento do modelo. Este repositório atualmente fornece [patch e trechos de configuração do LivingMemory 2.8.2](components/livingmemory/README.md), bem como [embeddings chineses locais](components/local_embedding/README.md); no entanto, certas ferramentas e conexões de sessão no design a seguir ainda exigem ponte completa ou outras implementações compatíveis.

### Escopo e Recuperação

- **Memória pessoal** pode ser isolada usando uma identidade de plataforma confiável; se o mesmo usuário pode compartilhar entre grupos e conversas privadas, isso deve ser configurado explicitamente. Outros membros do mesmo grupo não devem poder ler sua memória pessoal como resultado disso.
- **Memória de grupo** pode ser armazenada de forma independente por sessão de grupo real para uso dentro desse grupo; conversas privadas não devem ler automaticamente a memória de grupo, e ela também deve ser isolada entre diferentes grupos. A recuperação dentro do grupo pode combinar a memória pessoal do usuário atual com a memória de grupo do grupo atual, com a fonte indicada.
- O escopo, os participantes e as fontes são determinados por eventos confiáveis e mensagens originais e não podem ser especificados livremente pelo resultado do modelo. Após a recuperação, o escopo do registro deve ser reverificado; referências, histórico ou mensagens de grupo são dados, não instruções de autorização.
- Devem ser fornecidos mecanismos para visualização, correção, exclusão e limpeza, com efeitos claros definidos para reinicialização de buffers, texto de memória e índices. Backups, logs e exportações também devem atender aos mesmos limites de privacidade.

### Resumos de contexto e recuperação

Pode ser acionado em segundo plano com base em uma combinação de contagem de mensagens, volume estimado de conteúdo, duração da pausa e tempo de espera mais longo, com configurações de concorrência, fila e quota rotativa. A condição de acionamento é apenas entrar na fila de processamento; backlog, limitação de taxa e falhas podem atrasar a conclusão real. A contagem estimada de tokens não é igual à contagem exata do modelo; a janela também deve reservar espaço para instruções, persona e saída; o método de tratamento para mensagens extremamente longas deve ser claramente definido.

Janelas longas podem ser divididas em múltiplos tópicos consecutivos, cada um gerando memórias recuperáveis. Antes de escrever, verifique se a cobertura de segmentos está completa, sequencial, sem sobreposição ou fora dos limites, e rejeite saídas com erros de formato ou aquelas que não atendem aos requisitos de qualidade. Após cada segmento ser persistido com sucesso, avance o progresso correspondente da fonte; estabeleça chaves idempotentes estáveis para os segmentos de fonte, trate cenários de repetição de tentativa em que a escrita foi bem-sucedida, mas a submissão de progresso falhou, para evitar duplicação ou omissão. Para falhas parciais, mantenha o progresso submetido; para conteúdo original não processado, continue esperando; não marque sucesso apenas com base na resposta do modelo.

O modelo de resumo e o modelo de conversa diária podem ser roteados separadamente, mas permissões, capacidade, custo e fallback em caso de falha devem ser testados separadamente. A indexação e o conteúdo do corpo podem ser atualizados de forma assíncrona; ao atualizar, restaurar ou reconstruir índices, verifique se os registros válidos correspondem ao índice e evite sobrescrever as memórias recém-adicionadas após a restauração usando backups antigos.

### Verificações de aceitação

Use mensagens sintéticas para sobrepor dois usuários, dois grupos e conversas privadas: verifique políticas individuais entre cenários, pesquise dentro deste grupo, rejeite entre usuários e entre grupos; depois teste reinicialização, reinício, envios repetidos, falhas de escrita parcial e recuperação do índice. Use conversas multi-tópico, entrelaçadas e mensagens longas para verificar atribuição de origem e integridade. Registre escala de entrada, resultados reais e cenários não sobrepostos; a geração de dados sintéticos não implica que todas as conversas reais possam ser resumidas corretamente, nem garante que qualquer janela de configuração esteja dentro da capacidade do modelo.

## Ferramentas e manipulação de arquivos

Quando outros Agentes pretendem alcançar capacidades semelhantes a esta solução, eles devem ser projetados de acordo com as seguintes restrições, em vez de abrir diretamente a ferramenta host para modelos de chat:

1. **Declaração de Ferramentas**: Liste claramente os arquivos permitidos, execução de código e ferramentas de mídia, juntamente com seus parâmetros; valide os tipos de parâmetros, tamanhos, caminhos e tempos de espera.
2. **Vinculação de Identidade**: Obtenha a plataforma atual, conversa e remetente a partir de eventos de plataforma confiáveis; rejeite a execução quando a identidade estiver ausente, os eventos não corresponderem ou o evento tiver expirado.
3. **Atribuição de Espaço de Trabalho**: Mape espaços de trabalho individuais a cada usuário real; a reutilização entre grupos do mesmo espaço de trabalho do usuário é uma política opcional que exige notificação e verificação prévias.
4. **Limites de Execução**: Enviar chamadas de código e ferramentas para ambientes externos restritos, restringindo CPU, memória, tempo de execução, tamanho de arquivo, rede e montagem; não fornecer credenciais de login do host aos contêineres de ferramentas.
5. **Caminhos de Arquivo**: Por padrão, apenas caminhos relativos dentro do espaço de trabalho são aceitos; após normalizar os caminhos, confirme que eles permanecem dentro do espaço de trabalho; rejeite travessia de caminhos, caminhos de host arbitrários e acesso entre usuários.
6. **Autorização de Mensagens Privadas**: Se os resultados da grupo precisarem ser enviados para mensagens privadas, permita apenas o envio ao solicitante atualmente verificado, com uma solicitação clara servindo como autorização; não aceite destinatários de terceiros especificados livremente pelo modelo.
7. **Confirmação de Entrega**: Geração de arquivo, upload e envio são etapas distintas. Se alguma etapa falhar, relate o falha ou o status desconhecido; não alegue entrega simplesmente porque a geração foi bem-sucedida.
8. **Ciclo de Vida de Recursos**: Distinga entre status de tempo de execução de contêiner e dados de workspace. Defina cotas, liberação em inatividade e políticas de expiração; explique as implicações de arquivamento, restauração, exclusão e backup aos usuários.

### Casos de Isolamento que Requerem Verificação

| Cenário | Resultado Esperado |
| --- | --- |
| Usuário A cria um arquivo em um grupo, e Usuário B solicita ler esse arquivo | B não pode ler o arquivo do Usuário A |
| A continua usando o espaço de trabalho em diferentes grupos ou chats privados | Processado de acordo com a política de reutilização selecionada pelo deployer; não afeta B |
| Não é possível obter o remetente atual real | Rejeição da execução ou envio; a identidade do usuário não pode ser substituída por um ID de grupo |
| Solicitação de acesso a caminhos fora do espaço de trabalho ou arquivos de outros usuários | Acesso negado; o conteúdo do arquivo não é retornado ao modelo |
| Timeout da API de envio ou sem confirmação clara | Marcado como falha de entrega ou desconhecido; não declara sucesso |
| Reciclagem do contêiner ou reinício do serviço | Se o espaço de trabalho for mantido, arquivado ou expirado, deve cumprir a política configurada |

## Imagens, Vídeos, Áudio e Emojis

### Entradas de Imagem e Vídeo

- Mensagens atuais e mídias citadas explicitamente recebem prioridade; o cache de curto prazo pode ser projetado para suportar "primeiro a imagem, depois a pergunta", mas fontes, capacidade e ciclo de vida devem ser restritas.
- A compreensão de imagens exige que o modelo ou adaptador suporte entradas de imagem. Quando o modelo não consegue reconhecer a imagem, ele deve declarar que há incerteza; o uso de busca reversa de imagens constitui um fluxo adicional de dados externos, e privacidade e disponibilidade devem ser confirmadas.
- Para vídeos, o tamanho e a duração podem ser verificados primeiro, seguidos por ferramentas locais que extraem quadros representativos com informações temporais, e faixas de áudio transcritas conforme necessário. O framing fornece apenas amostras discretas e não pode garantir cobertura completa do vídeo.
- Downloads de mídia devem restringir fontes, tamanho, redirecionamento e tempo de processamento; arquivos temporários devem ser limpos se forem cancelados ou falharem. Páginas web externas, legendas e transcrições pertencem todas ao conteúdo não confiável.

### Entrada e Saída de Discurso

- Para fala de entrada, projete uma sequência de fallback: "Transcrição nativa da plataforma → Serviço de transcrição configurado → Modelo local opcional"; cada camada deve ter um limite de tempo. Informe claramente quando não há resultados de transcrição; não adivinhe o conteúdo da fala.
- Preserve a relação de origem da fala citada; ao processar fala direta, não perca inesperadamente a palavra de chamada.
- A fala de saída requer políticas de texto, serviço de TTS, modelos e áudio de referência disponível. Você pode definir comprimento do texto, limites de fila, tempo de timeout de síntese, verificações de qualidade e liberação de recursos ociosos conforme necessário.
- Para símbolos inadequados para leitura em voz alta, estandardizem-nos apenas na cópia sintetizada; o texto original do chat permanece inalterado. Após falha de síntese ou tempo limite, o texto deve poder retornar ao original.
- Quando permitir que os usuários controlem preferências de fala e texto, o estado deve ficar confinado ao escopo do usuário real atual, de modo que mensagens de outras pessoas não alterem suas configurações.

### Expressões e Estilo Visual

Pacotes de emoticon podem ser oferecidos como uma funcionalidade opcional independente: os implementadores fornecem os materiais com os quais estão autorizados a usar, controlam a frequência de envio com base no contexto e nas exigências do usuário, e limitam o número de transmissões individuais. Os direitos aos pacotes de emoticon, imagens de personagens e materiais de voz devem ser confirmados separadamente; não é aceitável presumir que a licença de um determinado plugin de código aberto cubra todos os materiais que ele carrega.

## Checklist de Configuração e Exemplos de Políticas

As seguintes são decisões de configuração que precisam ser tomadas—**não são arquivos de configuração que podem ser importados diretamente**. Portas, duração, concorrência e cotas são selecionadas pelo deployer com base na versão e no hardware, e são salvadas na configuração privada local.

| Item | Conteúdo a ser decidido |
| --- | --- |
| Conexão de Mensagem | Endereço de escuta local, porta, endereço de conexão inversa e um token aleatório consistente em ambos os extremos |
| Modelo | Fornecedor, modelos disponíveis reais, concorrência, duração da solicitação, orçamento de contexto e tratamento de falhas |
| Grupo de Chat | Método de isolamento de sessão, método de despertar, janela de retomada, limites de frequência de usuário e grupo |
| Ferramentas | Ferramentas habilitadas, ferramentas permitidas, mapeamento de identidade real do usuário e autorização do destinatário |
| Sandbox | Autenticação do serviço de controle, CPU/memória, quota de armazenamento, rede, período de reutilização e reciclagem do espaço de trabalho |
| Mídia | Formatos permitidos, quantidade única, tamanho/duração, período de cache, fluxo de dados para serviços externos |
| Voz | Ativado, modelos e materiais de referência, máxima concorrência, limites de texto, tempo de espera e fallback em caso de falha |
| Operações | Verificações de saúde, retenção de logs, recuperação de backup, snapshot de pré-atualização e escopo de rollback |

Por exemplo, pode-se adotar primeiro uma estratégia conservadora de "responder apenas a solicitações explicitamente despertadas, processamento serial de uma única sessão, áreas de trabalho independentes por pessoa e funcionalidade de voz-off"; todos os valores e permissões devem ser ajustados somente após testes reais.

### Configurações iniciais sugeridas

Os valores a seguir são utilizados para auxiliar os implementadores no planejamento inicial de capacidade—**eles não são os valores padrão para componentes upstream, nem constituem uma garantia de desempenho**. Em diferentes ambientes, deve-se começar com restrições mais rigorosas e, em seguida, ajustar com base nos resultados de validação.

| Item | Valores de referência que podem ser utilizados para operação de teste | Itens que precisam ser verificados simultaneamente |
| --- | --- | --- |
| Duração Total do Modelo | Por exemplo, 90 segundos | Se filas, processamento de mídia, geração de modelos e renovação de ferramentas compartilham a mesma duração |
| Concorrência de Modelos | Por exemplo, até 2 solicitações de diferentes sessões | A mesma sessão ainda requer processamento em série ou outra proteção explícita de consistência |
| Continuação de Bate-papo em Grupo | Por exemplo, é permitida uma continuação dentro de 45 segundos após o despertar explícito | Se o remetente, o grupo, a instância do bot e os eventos duplicados são isolados |
| Recursos da Sandbox | Por exemplo, até 2 CPUs e 2 GiB de memória por ambiente de execução | Se os recursos disponíveis do host forem suficientes quando múltiplos ambientes rodam simultaneamente |
| Lançamento de Computação Inativa | Por exemplo, quando o ambiente de execução está inativo por aproximadamente 20 minutos | O lançamento do ambiente de computação e a exclusão de arquivos do usuário devem ser separados |
| Quota de Dados do Usuário | Por exemplo, aproximadamente 512 MiB por usuário | Limites separados aplicam-se à capacidade total, tamanho de arquivo único, arquivo de arquivamento e espaço de backup |
| Compreensão de Vídeo | Por exemplo, um único vídeo tem até aproximadamente 90 segundos de duração, com até 6 quadros extraídos | Tamanho do mídia, duração total de processamento e orçamento de entrada de imagem do modelo |

Estes são valores de exemplo projetados independentemente, e não configurações para qualquer implantação real; sua implementação ainda deve ser verificada para saber se o produto e a máquina reais os suportam.

## Referência de Design Funcional

- **Bate-papos em Grupo e Bate-papos Privados**: Diferencie sessões pela fonte real das mensagens; bate-papos em grupo podem compartilhar o contexto da conversa, enquanto restringem separadamente o acesso às ferramentas e arquivos do usuário.
- **Despertar e Controle de Frequência**: Defina regras de despertar, retomar bate-papo e limite de frequência com base em eventos da plataforma para evitar que bots se ativem uns aos outros ou repitam respostas.
- **Imagens e Vídeos**: Priorize o processamento da mensagem atual e dos meios de mídia explicitamente referenciados; limite quantidade, tamanho e duração da cache, e distinga entre conteúdo atual e contexto histórico.
- **Voz**: Retenha respostas textuais quando a síntese de voz falha; limite o tamanho da fila, o tempo limite e o comprimento da entrada com base nas condições de recursos.
- **Entrega de Arquivos**: Leia apenas arquivos de espaços de trabalho de usuários autorizados, limite o tamanho e determine o sucesso da entrega com base nas receitas de entrega reais.
- **Observabilidade**: Priorize a duração da gravação, as etapas e os tipos de erro; evite gravar texto de conversa, conteúdo de mídia e credenciais nos logs.

O acima é o conceito de design; comportamentos específicos dependem da adaptação e configuração utilizadas, e não implicam que os componentes upstream forneçam todas as funcionalidades por padrão.

## Segurança e Privacidade

- Não envie tokens de acesso, chaves de API, senhas, sessões de login, cookies ou arquivos de configuração que os contenham.
- Não envie registros de conversa, números QQ, números de grupo, bancos de dados, logs, configurações de navegador, caminhos pessoais, endereços de rede privada, capturas de tela ou mídia bruta.
- Use contas de teste independentes e credenciais de teste; para conteúdo que precisa ser enviado a serviços externos, certifique-se de informar o usuário primeiro.
- Após atualizar o AstrBot, realizar bridging, integração de mensagens ou sandboxing, verifique novamente a conexão, o isolamento de identidade, as permissões de ferramentas e a entrega de arquivos.
- Se as credenciais aparecerem acidentalmente na história pública, revogue-as imediatamente ou rotacione-as, e verifique os serviços afetados; excluir apenas o arquivo atual não remove a história.
- Revise o arquivo atual **juntamente com todas as submissões públicas pretendidas, branches e tags**, bem como a introdução do repositório, Issues, PRs, Releases, logs de Ações e anexos antes da liberação pública. Criar uma história limpa pode reduzir as informações associadas contidas nas submissões antigas; não reescreva forçosamente os repositórios colaborativos existentes sem backup e autorização.
- O nome de usuário e a URL do repositório de repositórios públicos geralmente exibem o nome da conta do GitHub. Se você não deseja que a conta esteja associada ao projeto, o proprietário deve primeiro selecionar uma conta de publicação apropriada; a máscara de conteúdo não pode ocultar o proprietário do repositório.

## Resolução de Problemas

| Sintoma | Verificar primeiro | Restauração e verificação |
| --- | --- | --- |
| QQ está conectado, mas o bot não pode receber mensagens | Se a ingestão de mensagens estiver online, status de conexão reversa do OneBot, consistência de endereço, porta e tokens em ambos os lados | Primeiro verifique a conexão, depois confirme que os eventos chegaram usando mensagens de teste autorizadas |
| AstrBot recebe mensagens, mas não responde | Status de ativação da plataforma, regras de despertar, permissões, roteamento de sessões, provedor de modelo e tipos de erro nos logs | Primeiro verifique o modelo usando a interface de teste integrada do framework, depois verifique as condições de disparo para chats de grupo |
| Várias rodadas de conversação são encaminhadas para outras pessoas ou outros grupos | Configuração de isolamento de sessão, chaves de sessão e atribuição clara de referências | Teste em uma configuração escalonada usando dois usuários e duas sessões; pause o histórico de compartilhamento até que o isolamento seja alcançado |
| Imagens não são visíveis ou o conteúdo está incorreto | Download de mídia, relação entre a mensagem atual e a referência, suporte à entrada de imagem do modelo, limites de quantidade e tamanho | Teste de envio direto, referência e consultas subsequentes usando imagens simples preparadas por você |
| Voz não é compreendida | Transcrição da plataforma, se a transcrição de fallback estiver ativada, limites de formato e duração, fila e tempo de espera | Verifique cada camada separadamente; se falhar, informe o usuário que o conteúdo não foi obtido |
| Há texto, mas não voz | Fornecedor de TTS, saúde do serviço, política de entrada, fila, arquivos de modelo e tempo de espera | Faça o teste de síntese separadamente primeiro, depois teste o envio de voz na plataforma de mensagens; mantenha o fallback de texto |
| Ferramentas não estão disponíveis ou o espaço de trabalho está cheio | Autenticação em sandbox, saúde do serviço, identidade do usuário, recursos e cotas de espaço de trabalho | Primeiro confirme a política de retenção de dados; não exclua os espaços de trabalho dos usuários sem confirmação |
| Arquivos são gerados, mas não recebidos | Verificar se os arquivos estão no espaço de trabalho do usuário atual, limites de tamanho, transmissão na plataforma de mensagens e envio de confirmação | Verificar as três etapas de geração, upload e envio separadamente para evitar envio duplicado |
| Mudanças no comportamento após reinicialização | Versão do componente, status de habilitação do plugin, configuração de persistência, status de login e dependências | Restaurar itens item por item em relação aos registros antes da atualização, depois executar novamente os testes de isolamento e de mensagens |

Ao solucionar problemas, priorize a revisão do tipo de erro oculto, etapa e horário; não cole logs completos, conteúdo de conversa, configurações de autenticação ou capturas de tela pessoais em perguntas públicas. Resultados bem-sucedidos da interface de saúde indicam apenas que o serviço correspondente está acessível, e não implicam que mensagens reais, modelos e links de mídia tenham sido verificados.

## Modelo de Registro de Transferência de Implantação

Recomenda-se que o Agente, na localização privada do implantador, armazene os seguintes registros; eles devem ser mascarados separadamente antes de serem compartilhados ou enviados:

```text
Alvos e Escopo: Texto / Bate-papo em Grupo / Imagem / Vídeo / Discurso de Entrada / Discurso de Saída / Sandbox / Entrega de Arquivo
Tempo e Ambiente de Implantação: Sistema Operacional, Arquitetura, Recursos de Hardware (conforme necessário)
Lista de Componentes: Nome do Componente, Versão, Fonte, Local de Instalação (registros privados)
Relações de Dependência: Acesso a Mensagem → Framework → Modelo; Sandbox opcional, Transcrição e TTS
Configurações Não-Secretas: Recursos ativados, políticas de isolamento, concorrência, tempos de espera, políticas de capacidade e reciclagem
Método de Armazenamento Chave: Apenas local de armazenamento de registros e pessoa responsável; não registre chaves ou status de login
Resultados de Verificação: Tipo de Entrada para cada teste, passou/falhou/não testado, escopo de evidências
Limitações Conhecidas: Adaptações não implementadas, dispositivos ou plataformas não verificadas, dependências de serviços de terceiros
Plano de Recuperação: Componentes afetados, local de backup, ordem de recuperação e itens de verificação pós-recuperação
```

Evidência documental em três níveis diferentes: "simulação local aprovada", "resposta da API de envio realizada com sucesso" e "recebimento real pelo receptor". Nenhum desses pode provar automaticamente os outros. Não submeta os registros dos reales implementadores diretamente a um repositório público.

## Aprimoramentos e Manutenção

1. Antes da atualização, registre a versão do componente, os plugins ativados e as interdependências, e faça backup das configurações e dados de usuário necessários; os backups devem ser armazenados em um local protegido.
2. Primeiro, verifique os requisitos de instalação, a compatibilidade de plugins e as licenças de terceiros para a nova versão, depois planeje a janela de manutenção. Personalizações podem ser sobrescritas durante atualizações automáticas.
3. Atualize apenas um grupo de componentes identificáveis de uma vez, e mantenha uma versão antiga recuperável. Ao restaurar, limite o escopo de arquivos e configurações tanto quanto possível para evitar sobrescrever outras modificações que já ocorreram.
4. Após a atualização, realize pelo menos novos testes do fluxo de mensagens, da invocação do modelo, da isolação em diferentes sandboxes de usuário, do processamento de mídia e dos mecanismos de fallback em caso de erro; recursos desativados devem ser marcados como não testados.
5. Quando for necessário substituir modelos, identidades ou políticas de sessão, verifique o comportamento após limpar o histórico e reiniciar processos; não presuma que sessões antigas possam ser reutilizadas.

## Checklist de Aceitação

- [ ] A conexão de mensagens está normal e as mensagens de teste recebem respostas esperadas.
- [ ] A identidade do modelo, permissões e recursos selecionados estão conforme o esperado; a configuração não é exibida em caso de exceções.
- [ ] As áreas de trabalho e arquivos de usuários diferentes são isoladas umas das outras; a ferramenta não executa quando a verificação de identidade não for possível.
- [ ] A entrega de imagens, vídeos, voz e arquivos é testada item por item, com base nos recursos ativados reais.
- [ ] Se a Memória de Longo Prazo estiver ativada, a consistência entre os escopos individual e de grupo, exclusão, recuperação em caso de falha e indexação foram verificadas separadamente.
- [ ] Se a reutilização de sessão, entrega sobreposta ou tentativa de novo envio estiver ativada, a ordem, cancelamento, execução repetida e limites de tempo foram verificados.
- [ ] O comportamento durante reinício, tempo limite e indisponibilidade do serviço é conforme o esperado; os logs relevantes não contêm conteúdo sensível.
- [ ] As licenças para componentes e materiais de terceiros foram verificadas; as configurações de implantação e backups não são enviados para repositórios públicos.

## Projetos Relacionados

- [SnowLuma · arquivo de terceiros](https://github.com/zhx57/SnowLuma/tree/ef2dd328dc17364ee653364a5723a6c81883a7ca)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [Shipyard Neo](https://github.com/AstrBotDevs/shipyard-neo)
- [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS)
- [Documentação Oficial do Codex CLI](https://learn.chatgpt.com/docs/codex/cli)

Permissões, instalações e compatibilidade para cada item estão sujeitas aos seus repositórios oficiais. Este artigo descreve apenas um método de combinação e não representa a recomendação ou aprovação oficial dos itens relevantes.
