# Início e preenchimentos (#367) — rascunho da definição

Estado: **conversa em andamento** com o usuário (14–26 nov 2026). Marcação "espera banco" = desenhar já, com o estado vazio de hoje.

## Decisões até aqui

- Planejar já telas e opções que esperam banco/contas (marcadas "espera banco").
- Telas desta rodada (14): Landing, Download, Instalador*, Abertura e atualização*, Início, Criar/entrar, Conectando, Porta, Sala, Perfil (espera banco), Comunidade (espera banco), Ajustes, Saída/reconectando/erros. (*novas; instalador espera decisão técnica da Mídia.) Perfil e Comunidade são telas próprias.
- Ordem: Início → Criar/entrar → Porta → Sala → Perfil, Comunidade, Ajustes, erros → Landing, Download, Instalador, Abertura.

## Início

- **Centro**: como hoje (Criar sala, Entrar com código). A pergunta central varia e fala com a pessoa: saudações com o nome ("Olá, X!", "Qual a boa, X?") e frases que valem sozinhas ("O de sempre?").
- **Salas**: uma lista, abas Recentes | Favoritas; fixadas sempre no topo. Cada sala: nome, cor, ícone (forma da família do Ponto), até 4 pontos de quem está dentro com "+N", "Chamar de novo". Favoritar e fixar são coisas diferentes. Quem está na sala exige consulta leve ao servidor.
- **Disposição (ideia do usuário, a validar no Design)**: principal no centro; ao abrir as salas, elas entram pela esquerda e **empurram** o principal para a direita, sem cobrir.
- **Perfil**: cartão pequeno com Ponto, nome e cor; abre a tela Perfil; nome editável ali. Foto de perfil em quadrado arredondado, com prévia ao escolher. Versão de teste só no aparelho (não vai para outras pessoas); a foto compartilhada espera conta e moderação (Jurídico antes).
- **Amigos, Novidades, Comunidade**: três atalhos pequenos com aviso discreto. Amigos e Comunidade espera banco (vazio e "Em breve").
- **Novidades**: só funções novas, bem explicadas; mudança pequena (cor de botão) não entra.
- **Preparar a sala antes de criar**: só o que os widgets não fazem na hora; lista de opções a definir.

## Vida e preenchimento do Início (decisões de 26 nov)

- **Saudações**: lista fechada escrita por nós, com partes por regra (hora, nome, hábito; ex.: "O de sempre?" só após 3 entradas na mesma sala), sorteio fixo por dia. **Frases soltas** (memes, estilo splash do Minecraft) em lista separada, planejadas já; da comunidade só no futuro, com revisão humana, nunca ao vivo.
- **Visual de entrada**: um padrão fixo, que troca em datas festivas por tabela de datas no cliente (sem servidor). Ilustração: Design, com o amigo ilustrador do usuário se precisar.
- **Descartado**: Ponto que segue o cursor; salas favoritas "vivas" com quem fala (custo alto). Na lista de salas, só pontos e "+N"; "Ao vivo" quando há transmissão.
- **Fundo do Início**: pode ser pesado (só vale na tela inicial; na sala troca ou some), com opção de desligar para PC fraco, pausa ao transmitir e com Reduzir movimento. Quer ver amostras: gradientes com grão, curvas de nível, campo de fluxo, mancha de óleo/aurora, mais tipos populares. Pesquisa do `pesquisador` com pouca fonte; custos são estimativas.
- **Textura por tela**: token por tela/tema/claridade; o usuário quer ver no site antes de decidir.
- **Ajustes**: atalho (engrenagem) no Início. Hoje Ajustes mistura ajustes da sala; precisa separar pessoais, da sala e de conta (espera banco). Idiomas já planejados (ROADMAP, #168).

## O Ponto, fundos e Ajustes no Início (decisões de 26 nov, parte 2)

- **Fundos que o Design mostra** (amostras, sem escolha ainda): curvas de nível, campo de fluxo (o usuário quer ver também), cáustica (shader, custo opcional), 8 (padrão geométrico da marca: quadrado arredondado repetido, girando devagar; o "Ponto de verdade" D aparece nessa amostra), 7 (partículas flutuando), 6 (ondas em camadas). Óleo/aurora, mesh e grão não são amostras; texturas o usuário avalia no site.
- **Onde o Ponto mora no Início:** é o **ponto final das frases** e é bem vivo. Não há tela (palco) no Início, então não há disputa de atenção.
- **Gestos do Ponto com o corpo e o texto** (substituem anel/halo/órbita, descartados: o segundo ponto orbitando estranha): circular o texto e parar no fim; saltinhos e "bater a cabeça" na haste reta do "!" de "Olá, X!". Cada frase leva uma etiqueta de gesto; o Design inventa o vocabulário. Regra: o Ponto nunca deixa de ser um quadrado arredondado.
- **Olhar** (testar A e B): A, uma marca interna ("pupila") desliza para o mouse, e fecha/volta à forma original quando ele se move; B (testar também), inclinação 3D leve. Inclinar como cartão 3D fica guardado para outros momentos. Esticar em direção ao mouse e seguir cursor: descartados (parece querer alcançar).
- **Cenas** (aprovadas como direção): acordar (nasce no centro, salta até o fim da saudação, vira o ponto final), dormir (~2 min parado: respira devagar, afunda ~2 px, marca interna fecha; acorda ao toque), comemorar copiar (sem som, pulinho de ~200 ms + "Copiado").
- **Saíram:** atalho de teclado, colar link, "quem está online" nas salas (Amigos já mostra), resumo de sessão (quem anota é uma pessoa).
- **Badges** (espera banco): beta tester, horas transmitidas, amigos etc.; gamificação leve aceita. Sem exemplo de mercado achado: seria original.
- **Discord:** o modo compacto da sala (tela pequena + mudo) já é a issue do flutuante, e não é do Início. **Integrações com o Discord:** entrar com Discord vem com a conta (espera banco); convidar = copiar link, sem integração; 'assistindo no VIO' no status é arriscado (desconhecidos entram na sala), só se for opt-in; bot só vale com mais funções; importar amigos é bom (espera banco, com consentimento); nada mais útil por ora.
- **Ajustes:** barra de busca no topo; seção avançada em Acessibilidade para escolher quais animações manter ou tirar, com indicador de peso (extensão do #369).
- **Método:** nada de amostra do Design até listarmos todas as telas e necessidades; o Design faz tudo de uma vez e o usuário escolhe vendo.

## Criar/entrar (decisões de 26 nov, parte 3)

- **Campo de código:** campo único comum, sem caixinhas por caractere (o usuário não gosta do estilo Jackbox; pesquisa: caixinhas quebram autofill, colagem e leitor de tela). Sugestões de salas recentes ao digitar: descartado. Conferir com o Backend se o alfabeto do código evita I/L/O/U (Crockford).
- **Tipo de sala ao criar:** três opções visuais (aberta, pede entrada, só convidados), ícones na família do Ponto. Já existe um indicador hoje; vale ter a escolha clara.
- **Nome da sala:** gerado quando a pessoa não escreve; botão de sortear outro. Estilos: quase todos (adjetivo + objeto, frase de filme/meme, hora/dia); o ligado ao nome da pessoa não entra. Lista própria em português.
- **Entrar como convidada:** nome e cor, mas a pessoa **procura e muda por si só** (nada de popup quase obrigatório). Com conta (espera banco), vira "entrar como X".
- **Pré-visualização antes de entrar** (espera banco, decisão do Backend/Jurídico): só nome da sala e quantidade de pessoas; nunca nomes nem a tela da transmissão.
- **Criando a sala:** o Ponto constrói a tela de carregamento durante a transição e mostra que está carregando até criar a sala. Sem coreografia fixada: o Design imagina.
- **Entram:** convite com cartão (nome, código, QR; procurado, não imposto), vibração leve ao colar código válido (celular), sala rápida (cria e já copia o link), estado vazio caprichado nas Salas recentes, mensagens de erro distintas (não existe, cheia, trancada; convite expirado com conta).
- **Teste de som/microfone:** vive em Ajustes › Áudio, não antes da sala; a pessoa entra mudo.
- **Em dúvida/detalhar:** "voltar para a última sala".
- **Saudação sem nome:** frases que funcionam sem nome (lista solta) como padrão, com um convite discreto para colocar o nome; sem "convidada". Sem apelido gerado por ora.
- **Voltar para a última sala:** fica no rascunho; o usuário tira depois se não gostar.
- **Sala rápida:** botão/lugar separado de Criar sala.
- **Criar e Entrar viram telas separadas** (decisão do usuário); abre espaço para outras: procurar sala, procurar mods (a explorar).

## Porta (sala trancada, decisões de 26 nov, parte 4)

- **Tom:** linguagem amigável, de "brother", sem formalidade.
- **Espera:** o Ponto representa o carregamento da sala. Sem sugerir animação; o Design decide. **Sem fim definido** (sem limite de tempo).
- **Passatempo na espera:** ideia de mini jogo (estilo dinossauro do Chrome) enquanto espera entrar; o usuário "qualquer coisa", a explorar.
- **Quem bate** escreve **mensagem junto com a batida** (decidido). Dono e admins veem **nome e foto** de quem bateu e abrem o **perfil** (quando existir; espera banco).
- **Dono decide:** aceitar, recusar ou **fechar a sala** (recusa pedidos automaticamente).
- **Aviso sonoro** opcional ao dono quando alguém bate.
- **Entrada sem pedir** para quem já entrou antes: **opção configurável** pelo dono (espera banco).
- **"Deixar todos entrarem"** na lista de espera: pode existir, mas **pede confirmação** ("quer mesmo deixar todos entrarem?").
- **Em aberto:** a resposta "estou ocupado" e o tom exato da recusa.

## Navegação, Explorar e Comunidade (decisões de 26 nov, parte 5)

- **Entrar na sala é o foco principal** (quase sempre uma pessoa cria e as outras entram); **Criar sala é segundo foco**, opção clicada depois.
- **Criar sala** concentra a configuração: nome, cor, permissões de entrada, convidados e permissões da sala.
- **Salas públicas e "procurar sala": fora** (decisão do usuário; risco de menores e conteúdo ilegal sem conta nem idade).
- **Explorar** = achar mods, temas e widgets novos. **Comunidade** = o que você já tem/baixou e, no futuro, **grupos** (como os do Discord; a pensar). Duas abas: "o que tenho" e "procurar".
- **Temas podem mudar também os sons do VIO**, além de cor, layout, ícones, imagens e animações.
- **Mods:** tag **verificado** e **não verificado** (com aviso de possível perigo). Cartão padrão para mods, temas e widgets (prévia, autor, versão, o que mexe, permissões). Envio com revisão estilo Obsidian e selo verificado: detalhar com Backend/Segurança (decisão 004; declarar permissão não basta, sandbox real).
- **Perfil:** foto e nome aparecem na saudação do Início; clicar abre perfil + Ajustes, que ganha uma categoria só para conta e perfil.

### Disposição, permissões e selos (decisões de 26 nov, parte 6)

- **Disposição da navegação** (barra lateral, abas, ordem): **o Design decide**. Ideia aprovada: ícones que recolhem em janela pequena (opção D).
- **Mods não ficam limitados demais.** Um mod pode pedir algo que o VIO não permite por boa razão (deixar bonito, interessante). Devem poder existir; **sem verificação aparecem como não seguros, por conta e risco de quem instala**. Falta definir como pedir acesso extra e como verificar (Backend/Segurança; decisão 004 segue: sandbox real).
- **Selo, todas as ideias valem:** A autor confirmado · B versão revisada · C histórico limpo · D selo da casa.
- **Autor confirmado de verdade (ideia do usuário):** além de fama e vários mods, um nível em que a identidade do autor fica ligada à conta (talvez via VIP/assinatura), para rastrear em caso de crime. **Espera banco e conta; passa pelo Jurídico (LGPD, guarda de documentos) e pelo Backend.**

- **Decidido (27 nov):** permissões extras de mods por **pedido, item a item (A)** e **desligar o mod na hora (C)**; **pedido de verificação pelo autor (D)** como caminho para o selo, depois.
- **Degraus de autor (a definir):** o **VIP** (nome provisório; algo como Nitro do Discord ou verificado do Twitter, pago, com várias vantagens e perfil confirmado) é um degrau. **Autor confirmado** exige **mais pré-requisitos por segurança**; verificar identidade é só um dos passos. Pagamento (cartão) fica para mais adiante; verificação de identidade já foi conversada com o copiloto e deve ser **terceirizada**. Tudo espera conta e banco; Jurídico e Backend.

### Autor, VIP e selo (decisões de 27 nov, parte 7)

- **Qualquer pessoa pode fazer e publicar um mod** (sem selo, "não verificado"). Sem trava de quantidade de mods instalados nem de grupos: "mods são mods"; o VIO só **regulariza**.
- **Três níveis, nomes provisórios:**
  1. **Mod popular + contato:** se o mod fica muito popular e a equipe consegue chegar à identidade do autor (contato ou VIP), ele pode ganhar **autor verificado**.
  2. **VIP = conta confirmada** (identidade verificada por serviço terceirizado, pagamento depois): atalho que pula a fase da fama. Não dá o selo sozinho.
  3. **Selo VERIFICADO:** só quando alguém da **staff** cruzou contato com o criador e confirmou que é a pessoa mesma.
- **Pré-requisitos do selo de autor:** A identidade verificada · B tempo de conta · C primeiro mod revisado (pensado para o verificado) · D aceite dos termos de autor · **E contato de segurança e F histórico limpo entram depois**.
- **VIP:** nome provisório, tipo Nitro/verificado; pode haver versão baratinha como apoio, ou ser grátis se o VIO se sustentar sem. O VIO já deve ser bem livre e personalizável; Bordas, cor de nome, avatar e skin do VIO a comunidade baixa **sem VIP** (correção de 12 dez); o que o VIP dá a mais fica **a definir**. **Badges, selos e troféus** podem ser só de VIP em parte. **Apoio:** selo de quem apoia o VIO, sem poder. **Fora:** limite de mods, de grupos, de tempo ou de gente nas salas (salas como o Discord) e widgets exclusivos (a comunidade faz os melhores).
- Tudo espera conta, banco e pagamento; Jurídico e Backend.

## Sala (decisões de 12 dez, parte 8)

- **Entrar sozinho:** a sala já tem a **estrutura final**, tudo no lugar certo, sem mudar quando chegam pessoas. Convidar fica num canto; no máximo uma mensagem no foco dizendo que a sala está vazia. Sem espaço reservado para pessoas; se houver, é para **widgets e telas**. Entra direto na sala, **fora da chamada**; entrar na chamada é um clique. Sem teste de mic ao entrar (o teste fica nos Ajustes).
- **Tela limpa e vazia, elementos bem separados e localizados**, fácil de aprender e de modificar (skins podem mudar o VIO). Lista de coisas boas de ter (não são regras): convidar, espaços para tela e widgets, notificações, opção de layout, tempo da sala, código da sala (pode vir escondido, com mostrar/copiar e opção de manter escondido), ping, ver telas já compartilhadas (não aparece sozinho), tela cheia do canvas, flutuante, entrar na chamada, compartilhar tela, versão, Ajustes, sair, Sobre a sala (pessoas e detalhes avançados).
- **Ping:** repensar. Hoje mostra ping com todas as pessoas e com o servidor e confunde; o diagnóstico/Sobre a sala também precisa melhorar.
- **Chegar e sair:** aviso no **topo** da tela, testar também em tela cheia; **som suave** ligado por padrão.
- **Transmissão:** a tela **não** entra sozinha; a pessoa escolhe se assiste e se fica em foco. As pessoas não ficam sempre à mostra: vão num widget de pessoas e/ou em Sobre a sala. Sem transmissão, a sala mostra um **widget ou um espaço vazio "adicionar widget"**, como hoje (o VIO não é só tela).
- **Reações:** não haverá. Por cima da tela só **notificações** e uma **versão simplificada do pedido de um widget** (ex.: votação aberta pelo dono; vota sem sair da tela cheia ou do foco único), que some logo depois da ação principal.
- **Momento mais bonito:** a sala não chama atenção; o que deve encantar são os **widgets do VIO**: interativos, bonitos, com resposta e estímulo visual, mas simples.
- **Método:** para ver outras telas, analisar **prints** em vez de só pesquisar texto.

### Aprendizados dos prints do Discord (14 dez, entradas para o Design; não decidem layout)

- **Ping:** um chip pequeno (ex.: "19 ms") que, ao clicar, abre **um só gráfico** ao longo do tempo, com ping médio, último e perda de pacotes, e uma **explicação em palavras simples** de quando o áudio atrasa. Botões de depuração/enviar registros ficam no fundo. Serve de modelo para trocar o ping atual (por pessoa e servidor) e melhorar "Sobre a sala".
- **Menu da pessoa (botão direito):** pedir para transmitir, ver perfil, volume da pessoa (controle deslizante), silenciar, desativar vídeo, nota só para mim, apelido, bloquear (em vermelho). Informa o menu de pessoas do VIO e o "ver perfil de outra pessoa".
- **Opções de exibição** como caixas marcáveis no lugar (grade, mostrar minha câmera, mostrar quem está sem vídeo).
- **Foco:** um quadro grande e uma fileira de pequenos; em **tela cheia a barra de controle continua** e há "sair da tela cheia". Flutuante, tela cheia e convite têm lugares fixos nos cantos.
- **Chat como painel lateral** ao lado das pessoas (o VIO não tem chat de texto hoje; só referência).

## Perfil (decisões de 14 dez, parte 9)

- **Entra agora:** **cartão do perfil** (foto, nome, frase curta, selo, editável no lugar), **o que eu instalei** (mods, temas e widgets, em destaque os em uso) e **ver o perfil de outra pessoa**.
- **Espera banco/conta** (planejar e desenhar já, com o estado vazio de hoje): **vitrine de 3 espaços**, **troféus e selos**, **amigos e salas recentes**.
- **Privacidade:** configuração em Ajustes e/ou no próprio perfil; a pessoa escolhe **o que esconder e para quem**.
- **Perfil de amigo:** **cartão que abre por cima** da tela; não precisa ser tão pequeno.
- **Ainda a imaginar:** mais opções de personalização e como ficam dispostas (ver aprendizados dos prints abaixo e as perguntas em aberto).

### Aprendizados dos prints de perfil do Discord (14 dez; entradas para o Design, não decidem layout)

- **Cartão que abre por cima ao clicar numa pessoa:** faixa de cor ou imagem no alto; foto com indicador de estado e uma **"bolha de humor"** (ícone + frase curta) ao lado; nome, usuário e pronomes; etiqueta pequena; fileira de selos (+N); "amigos em comum"; bloco **"em chamada"** com botão para entrar (no VIO: a sala em que a pessoa está, com "entrar"; espera banco/amigos); cargos com "+"; campo de mensagem (o VIO não tem chat de texto, então não entra); moldura e efeito decorativos. Um menu "…" na faixa: ver perfil completo, compartilhar, convidar, ignorar, bloquear/denunciar (vermelho), copiar informações.
- **Editor do próprio perfil:** à esquerda o que se pode mudar (selo, foto e decoração, estilo do nome, tema e faixa, efeitos e molduras); no meio um **cartão grande de prévia ao vivo**; à direita uma aba **"Mural"** (Mural / Atividade / Lista de desejos) com "Seus widgets", sugestões, **itens em rotação** (até 5, cada um com etiquetas como "intermediário", "quero jogar", "querendo falar sobre") e "que eu gosto" (até 20). Venda de assinatura no topo: não copiar; no VIO os visuais são grátis.
- **Foto do VIO:** o Ponto nunca é círculo, então a foto e a moldura são **quadrado arredondado**, não o círculo do Discord.
- **Botão direito na pessoa (referência para a Sala):** volume, silenciar, silenciar efeitos, desativar vídeo, apelido, convidar, desfazer amizade, ignorar, bloquear (vermelho), cargos (caixas marcáveis) e um **bloco vermelho de moderação** (silenciar voz, desconectar, castigar, expulsar, banir), copiar ID. As ações de dono/admin na Sala ainda **não foram decididas**.

### Perfil: respostas de 14 dez (parte 2)

- **Personalização (tudo junto):** (A) a pessoa muda o **estado/bolha de humor** e a **descrição "sobre mim"** (com emojis) **no próprio cartão**; (B) existe também uma **tela de personalização avançada**; (C) o híbrido recomendado; (D) o perfil tem uma **versão só de ver** (cartão), e **no próprio perfil aparece "Editar perfil"** que leva à tela de edição.
- **Mural (vitrine):** entram **A "quero ver junto"** (inclusive jogos; **falta ver direitos autorais** de capas e nomes: Jurídico), **B "o que eu uso"** (mods e temas) e **D itens em rotação com etiquetas** (ótimo para ocupar pouco espaço). **Widgets do VIO não entram** em "o que eu uso" (os atuais são muito padrão; ninguém quer exibir a Roleta).
- **Selos e troféus (E):** os **selos aparecem perto do nome**, e a pessoa **escolhe quais exibir**; troféus podem seguir a mesma ideia. Uma categoria **"Galeria"** mostra todos. Cada selo **tem níveis** (ex.: 10 h, 100 h, 1000 h de transmissão) e a pessoa vê **o progresso e o próximo nível**. O **mesmo selo evolui** de nome (ex.: conta nova = "novato"; 5 anos = "ancião"). Nomes finais ficam para depois. **Espera banco e conta; contar horas e uso passa pelo Jurídico (LGPD).**
- **Privacidade do perfil:** o perfil mostra **só o que a pessoa escolheu**. **Ligados por padrão:** foto, "sobre mim", bolha de humor e nome; qualquer um pode ficar em branco. **Pronomes: campo opcional**, discreto: o perfil só se detalha quando a pessoa o detalha. **Outras opções:** não receber pedidos de amizade; **não mostrar perfil a estranhos (desligado por padrão)**; **sala atual desligada por padrão**; estado **online / offline / ocupado / ausente**; mais as que surgirem. **Aviso na tela:** não colocar nada confidencial ou pessoal.
- **Sala atual com botão "entrar" para amigos: descartado** (tira privacidade; só estar na lista de amigos não deve dar acesso à sala). Pode voltar **dentro de um grupo** (quem é do grupo vê a sala do grupo), no futuro.
- **Cartão de amigo:** entra o **menu "…"** (ver perfil completo, convidar, ignorar, bloquear/denunciar, copiar informações). O resto fica como o básico escolhido.

### Aprendizados dos prints do editor de perfil (14 dez; entradas para o Design)

- Esquerda: **placa de identificação** (a faixa que a pessoa tem na lista de pessoas), foto e decoração, **cor da faixa** (seletor de cor com código e cores prontas), **efeitos e molduras**, estilo do nome. Ao passar o mouse na faixa ou na foto aparece um **lápis** que abre um menu pequeno (mudar efeito, moldura, remover).
- Cada escolha abre uma **janela com grade de miniaturas**, **prévia grande ao vivo**, nome do item e **como foi obtido**, botões "Cancelar / Aplicar". Itens ainda não obtidos têm cadeado. Foto: "Enviar imagem", "Escolher GIF" e **fotos recentes**.
- Uma barra **"Não se esqueça de salvar suas alterações"** com Redefinir / Salvar aparece ao mexer.
- **Conexões:** grade de ícones de serviços (Steam, Spotify, GitHub, Twitch, YouTube, X, Reddit…) que aparecem no perfil como link. **Membro desde** aparece no cartão.
- **Prévia de assinatura:** o Discord deixa "experimentar" os visuais pagos. **Não copiar** (no VIO os visuais são grátis).

### Comunidade, "o que tenho" (decisão de 14 dez)

- **Misturar tudo:** cada cartão tem **uma chave liga/desliga** direto nele **e** clique para abrir detalhes. Separar por categorias e filtrar é bem-vindo, mas **fica para depois**: Perfil primeiro, Comunidade em seguida.

### Aprendizados dos prints de insígnias do Discord (14 dez; entradas para o Design)

- Cada insígnia tem **janela de detalhe**: arte grande, **nome do nível**, **raridade**, data em que foi obtida, **barra de progresso** ("mais 913 horas") e a **escada de níveis** com o que falta para cada um (cadeado nos que faltam). Há uma lista "Disponível para desbloquear".
- Os **nomes dos níveis têm tema próprio por insígnia** (o tempo de casa do Discord é botânico: semente, broto, arbusto… até primordial, de 1 a 10+ anos). **Não copiar o tema**: o VIO cria os seus.
- "Personalize suas insígnias": a pessoa **oculta as que não quer mostrar**; menu pequeno em cada uma (ver detalhes, ocultar).

### Perfil: respostas de 14 dez (parte 3)

- **Selos que existem (por ora):** **Tempo de casa, Transmissão, Criador e Apoiador**. Podem surgir outros depois. **Nomes dos níveis: em aberto**; o usuário quer nomes **mais legais que o padrão**, com um tema por selo, **sem copiar** o botânico do Discord (escada de 10 passos, de 1 ano a 10+ anos, no tempo de casa). Espera banco e conta; contar horas/uso passa pelo Jurídico (LGPD).
- **Faixa do cartão:** cor para todos; **imagem ou GIF só com VIP**.
- **Moldura da foto:** sempre **quadrado arredondado**. Feitas pela equipe do VIO e **baixáveis na Comunidade**. Quem baixou a moldura a vê; **para todos a verem, é preciso a versão VIP** da moldura. Molduras VIP da loja teriam requisitos, mas **a regra ainda é incerta** (pode ficar só a critério da equipe, ou totalmente grátis). **Foto de perfil: qualquer hora; GIF só para assinante (VIP).**
- **Cor de destaque:** entra e pode ser grátis, **sem conflitar com os temas** (#368).
- **Placa na lista de pessoas:** fica para depois, **numa variação própria** (não cópia do Discord); se não der, o básico.
- **Estilo do nome:** **padrão para todos, por enquanto**. **Nota de segurança:** o nome tem **limite de caracteres** (e aviso na tela).
- **Fundo do cartão:** textura ou padrão do **próprio VIO por ora**; algo mais complexo depois (provavelmente via **mods**).
- **Conexões:** **links livres descartados** (link malicioso). **Nenhuma agora**; **confirmar a conta** de verdade é o caminho certo e **espera conta** (Backend, Jurídico e verificação por terceiros). Fica anotado.
- **Estado (online, ocupado, ausente, offline, invisível):** a pessoa **escolhe à mão**; **offline** com o VIO fechado. **Só o "online" muda sozinho**: vira **ausente** após muito tempo parado e **volta a online** ao interagir. **Ausente, ocupado e invisível ficam como a pessoa pôs**, mesmo com atividade; **offline** só muda ao abrir o VIO. **"Ocupado" é do perfil, não da sala:** não recusa convite nem tem ligação com a Porta (para fechar a sala já existe a opção própria).

## Em aberto

Saudações (regras), grade (onde pode aparecer), Comunidade (o que temas/mods podem mexer; sons), Perfil (nomes dos níveis dos 4 selos, regra das molduras VIP, placa na lista de pessoas, quais fundos de cartão do VIO, conexões verificadas), Comunidade (categorias e filtro, depois do Perfil), Amigos, Novidades, preparar sala, integrações com Discord, tom da recusa na Porta, redesenho do ping e do diagnóstico, detalhes de layout da Sala (ficam com o Design), demais telas (Comunidade, Ajustes, erros, Landing, Download, Instalador*, Abertura). *Instalador espera a Mídia.
