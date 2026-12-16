# SPH Turismo e Arte — prévia demonstrativa

Site demonstrativo de turismo receptivo em Poços de Caldas/MG, criado para apresentação ao cliente. Não é sistema de produção: não há backend, banco de dados real, pagamento real, envio de e-mail ou autenticação segura. O botão de WhatsApp abre uma conversa real com o número público configurado.

## Informações públicas do cliente incorporadas

Em 15/12/2026, Patrick informou que o cliente autorizou copiar informações e fotos dele para demonstrar como ficam neste layout. O uso registrado aqui é para esta prévia demonstrativa, com crédito à SPH Turismo e Arte. Não foram copiados código, tema ou estrutura do site atual.

Fontes públicas consultadas:

- Site oficial: https://sphturismo.com.br/
- Página pública do site: https://sphturismo.com.br/2026/10/09/eu-sou-guia-de-turismo-muito-mais-que-mostrar-lugares-eu-crio-memorias/
- Instagram oficial: https://www.instagram.com/sphtur/
- Facebook informado: https://facebook.com/sphturismo

Dados incorporados ao hero, sobre, serviços, roteiros, FAQ, contato, rodapé e padrões do admin:

- Nome: SPH Turismo e Arte.
- Agência de turismo receptivo em Poços de Caldas/MG.
- Passeios, city tours e experiências culturais, históricas e gastronômicas na cidade e região.
- Guias de turismo credenciados pelo Cadastur.
- Atendimento personalizado para famílias, grupos, escolas, empresas e visitantes.
- City tour de 3 a 4 horas, meio período, por R$ 400, com guia credenciado Cadastur, conforme valor público divulgado no site oficial.
- Avaliação no Google de 4,8 de 5 estrelas, com 34 avaliações, conforme divulgado no site oficial.
- Horário de atendimento: segunda a domingo, das 9h às 17h.
- WhatsApp público divulgado nos materiais oficiais do cliente: (35) 99264-1549. O widget usa por padrão `5535992641549`; o admin pode alterar ou remover, com a escolha salva no `localStorage`.
- Instagram @sphtur e Facebook facebook.com/sphturismo.
- Foto pública do site oficial `assets/cliente-grupo-sao-marcos.jpg`, de grupo em frente à Cristais São Marcos, usada na seção Sobre e na galeria com crédito “SPH Turismo e Arte” e registro de autorização segundo Patrick.
- A imagem principal do site oficial retornou HTTP 404 na verificação de download e não foi incorporada.
- A identidade visual foi atualizada a partir da análise do aplicativo público do cliente em https://sphturismo.com.br/app/: paleta preto, laranja queimado, verde WhatsApp e branco/off-white, títulos serifados e logo oficial do cliente enviada por Patrick, convertida para PNG com fundo externo transparente (`assets/logo-sph-turismo-arte.png`) e versão quadrada de perfil (`assets/logo-sph-turismo-arte-perfil.png`), usada no cabeçalho, rodapé, aplicativo, login/admin, WhatsApp e favicon.
- A seção **Aplicativo SPH** incorpora a experiência de PWA de receptivo ao mesmo site: instalação Android/iPhone, busca local com chips, roteiros em cards, orçamento de grupo que monta mensagem de WhatsApp, área de agências/parceiros, voucher demonstrativo, agenda cultural e de turismo/missas/Ao Vivo, prova social 4,8 no Google e guias Cadastur.
- Prévia demonstrativa publicada em https://psouzadeveloper.github.io/sph-tour/ (repositório https://github.com/psouzadeveloper/sph-tour).

Antes de produção, reconfirmar com o cliente preço, inclusões do city tour, horário, avaliação, contatos, autorização final de uso das fotos.

## Como abrir

Abra `index.html` no navegador ou rode um servidor local:

```bash
cd ~/workspace/projects/sph-tour
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Contas de teste

Senha para todas: `sph123`

| Área | Usuário |
|---|---|
| Admin | `admin@sph.local` |
| Cliente | `cliente@sph.local` |
| Guia | `guia@sph.local` |
| Restaurante | `restaurante@sph.local` |

As credenciais também aparecem na tela de login como demonstração. Nunca usar em produção.

## Fluxos demonstrados

- Página pública com hero, aplicativo/PWA, sobre, serviços, diferenciais, conheça Poços, história com linha do tempo, pontos turísticos, roteiros, como funciona, FAQ e orçamento.
- Guias e restaurantes aprovados aparecem nas abas públicas.
- Cadastro público de guia/restaurante entra como **pendente** e não aparece publicamente.
- Admin aprova/publica, suspende ou rejeita cadastros e registra validação por **pagamento mensal** ou **conversa pessoal**.
- Admin vê pedidos e altera status.
- Cliente solicita guia/serviço e acompanha pedidos.
- Guia/restaurante vê o status do próprio cadastro.
- Dados persistem apenas no `localStorage` do navegador.

Para reiniciar a demonstração, limpe os dados do site no navegador ou remova a chave `sph-tour-demo-v1` do `localStorage`.

## Fotos e créditos

Além da foto do cliente registrada acima, as demais fotos foram baixadas do Wikimedia Commons, com licenças confirmadas na API do Commons em 15/12/2026 e redimensionadas para a prévia. Nenhuma foto foi baixada diretamente do Instagram; o perfil oficial é apenas incorporado pelo embed público.

| Arquivo | Autor | Licença | Origem |
|---|---|---|---|
| `assets/cristo-entardecer.jpg` | NayaraRN | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:Cristo_Redentor_de_Po%C3%A7os_de_Caldas_ao_entardecer.jpg |
| `assets/praca-pedro-sanches.jpg` | Agnaldo Servo | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:Coreto_pra%C3%A7a_Pedro_Sanches_-_Po%C3%A7os_de_Caldas_-_20230304215506.jpg |
| `assets/cristo.jpg` | Agnaldo Servo | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:Cristo_Redentor_-_Po%C3%A7os_de_Caldas_-_20230304134828.JPG |
| `assets/palace-hotel.jpg` | Agnaldo Servo | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:Palace_Hotel_-_Po%C3%A7os_de_Caldas_-_20230304104154.jpg |
| `assets/thermas.jpg` | Paulo SP | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:Thermas_Ant%C3%B4nio_Carlos,_Po%C3%A7os_de_Caldas,_Minas_Gerais_-_2023-11-01_-_DSC00376.jpg |
| `assets/veu-das-noivas.jpg` | Renato J Muniz | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:Cachoeira_Veu_das_Noivas_PC-MG.jpg |
| `assets/fonte-dos-amores.jpg` | joao batista Shimoto | CC BY-SA 3.0 | https://commons.wikimedia.org/wiki/File:Detalhes,_Fonte_dos_Amores._-_panoramio.jpg |
| `assets/recanto-japones.jpg` | enioprado | CC BY-SA 3.0 | https://commons.wikimedia.org/wiki/File:Recanto_Japon%C3%AAs_-_panoramio.jpg |
| `assets/cascata-das-antas.jpg` | Fadbrício da Silva | CC BY 3.0 | https://commons.wikimedia.org/wiki/File:Po%C3%A7os_de_Caldas_-_Cachoeira_Cascata_das_Antas_-_panoramio.jpg |
| `assets/palace-casino.jpg` | Marciojpamaral | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:Casino_Palace_01.jpg |
| `assets/pedra-balao.jpg` | Vicente Eugenio | CC BY 2.0 | https://commons.wikimedia.org/wiki/File:Pedra_Bal%C3%A3o_-_Po%C3%A7os_de_Caldas,_MG_(5711812706).jpg |
| `assets/parque-jose-affonso-junqueira.jpg` | Thiagoca | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:Parque_Jos%C3%A9_Affonso_Junqueira_e_Pra%C3%A7a_Doutor_Pedro_Sanches_-_Po%C3%A7os_de_Caldas_-_20230521115652.jpg |
| `assets/queijo-minas.jpg` | Poetisando.imagens | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:Queijo_Minas_Artesanal_Patrim%C3%B4nio_Mundial.jpg |
| `assets/cafezal-sul-de-minas.jpg` | Jorge Colares | CC BY-SA 3.0 | https://commons.wikimedia.org/wiki/File:Carmo_de_Minas_MG_Brasil_-_Cafezal_Sul_de_Minas_-_panoramio.jpg |
| `assets/museu-historico.jpg` | Cecioka | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:Museu_Hist%C3%B3rico_e_Geogr%C3%A1fico_Po%C3%A7os_de_Caldas_21.jpg |
| `assets/zoo-das-aves.jpg` | Sturm | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:Zoo_das_Aves_(January_2024)_039.jpg |
| `assets/teleferico.jpg` | lourival c. lopes | CC BY 3.0 | https://commons.wikimedia.org/wiki/File:Telef%C3%A9rico_em_Po%C3%A7os_de_Caldas_-_panoramio.jpg |
| `assets/mercado-municipal.jpg` | Sturm | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:Po%C3%A7os_de_Caldas_(April_2018)_024.jpg |
| `assets/basilica-saude.jpg` | NayaraRN | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:Bas%C3%ADlica_de_Nossa_Senhora_da_Sa%C3%BAde.jpg |
| `assets/relogio-floral.jpg` | Mapio | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:Relogio_Floral.jpg |
| `assets/represa-bortolan.jpg` | enioprado | CC BY-SA 3.0 | https://commons.wikimedia.org/wiki/File:Represa_Bortolan_-_panoramio.jpg |

Observações honestas:

- `queijo-minas.jpg` é foto ilustrativa de queijo Minas artesanal, sem identificação de produtor de Poços de Caldas.
- `cafezal-sul-de-minas.jpg` foi fotografado em Carmo de Minas/MG e é usado apenas como imagem ilustrativa do café do Sul de Minas, com legenda explícita.
- Lacunas restantes: foto atual licenciada do interior/boxes do Mercado Municipal, close atual da escultura da Fonte dos Amores, produtor rural/café especificamente de Poços de Caldas e fotos reais de grupos, transfers, guias e restaurantes parceiros. Esses itens devem vir do cliente ou de licença/autorização expressa; não usar Instagram sem autorização.

## Limitações antes de produção

- Reconfirmar razão social, CNPJ, número do Cadastur, contatos, WhatsApp, preços/inclusões, políticas e parceiros reais antes de produção.
- Substituir contas demo por autenticação real com verificação de e-mail, recuperação segura e 2FA para admin.
- Criar backend/banco com permissões, auditoria, LGPD, upload seguro de documentos/fotos e moderação.
- Integrar pagamento somente após definir valores, provedor e regras de cancelamento/reembolso.
- Validar funcionamento, ingressos, acessibilidade e disponibilidade dos atrativos na data de cada roteiro.

## Prévia em arquivo único

Para abrir direto sem depender de CSS/JS/fotos relativos, use `~/workspace/your_files/SPH-Tour-previa.html`. Esse arquivo embute estilos, JavaScript e fotos otimizadas em base64, mantendo créditos e licenças no rodapé.

## Entrevistas e Live no YouTube

A prévia inclui seção **Entrevistas** com cards demonstrativos e área **Live no YouTube** com player incorporável, próximo programa demonstrativo, botões externos para assistir/chat e formulário de sugestão de pauta ou entrevistado. O canal oficial do cliente, **@sphturismo** (`https://youtube.com/@sphturismo`), já vem vinculado por padrão nos ícones sociais, Entrevistas, Ao Vivo, compartilhamento e painel admin. No painel é possível trocar a URL do canal e salvar URL específica de live/vídeo, título e horário anunciado; os dados ficam no `localStorage` e botões/embed são atualizados quando a URL específica é válida. Sem live/vídeo específico configurado, “Assistir no YouTube” e “Abrir canal” levam ao canal oficial, o chat fica desativado e nenhum vídeo real é inventado.

## Instagram na página inicial

No fim da home há a seção **Instagram da SPH Turismo e Arte**, conectada por padrão ao perfil oficial do cliente **@sphtur** (`https://www.instagram.com/sphtur/`). O botão “Seguir no Instagram”, o @ exibido e os links dos cards apontam para esse perfil. No painel admin demonstrativo é possível trocar o usuário/@ e/ou a URL oficial; os dados ficam no `localStorage` e atualizam a incorporação e os links.

A página tenta carregar o cartão público oficial do Instagram com `blockquote.instagram-media` e `https://www.instagram.com/embed.js`, sem login, token ou raspagem. Quando o Instagram entrega o iframe, a grade demonstrativa é ocultada. Se a conta ficar privada, desativar incorporações ou o script for bloqueado, permanece uma grade de reserva claramente identificada como demonstrativa, com fotos licenciadas e links reais para o perfil — sem inventar publicações.

Um feed personalizado, com layout próprio, quantidade maior de posts e mais controle, exigirá conta profissional autorizada pelo cliente via Meta/Instagram API ou serviço de embed autorizado, com permissões e revisão conforme as regras da Meta.

## Redes sociais do cliente

Ícones SVG acessíveis das redes sociais aparecem no topo (dentro do menu no mobile), na área de contato/orçamento e no rodapé, abrindo em nova aba com `rel="noopener noreferrer"`. Padrões: Instagram `https://www.instagram.com/sphtur/`, Facebook `https://facebook.com/sphturismo` e YouTube `https://youtube.com/@sphturismo`. No painel admin é possível editar as URLs de Instagram, Facebook, YouTube e TikTok; cada ícone só é exibido quando a URL salva é válida para a respectiva plataforma. Os dados ficam no `localStorage` desta prévia.

## WhatsApp

O site tem widget flutuante profissional de WhatsApp com janela de conversa na página, saudação, campos de nome e mensagem e assuntos rápidos para roteiro, guia e orçamento. O número público padrão é (35) 99264-1549. No painel admin demonstrativo é possível alterar ou remover o número comercial e editar a mensagem padrão; os dados ficam no `localStorage`, com validação do formato.

Ao enviar, o visitante é direcionado para `wa.me/5535992641549` com a mensagem pré-preenchida e a equipe responde diretamente pelo WhatsApp. Se o admin remover o número, o widget volta ao modo demonstrativo e nenhum número fictício é usado.

Conversa bidirecional em tempo real dentro do próprio site, com respostas e histórico incorporados, exige integração oficial com a WhatsApp Business Platform/API ou provedor oficial, incluindo número comercial, permissões, webhooks, políticas da Meta e backend seguro.

## Jornal Turístico, miniplayers e compartilhamento

- **Agenda:** seção “Agenda de Poços de Caldas” (menu **Agenda**) recriada em código próprio a partir da programação pública do aplicativo do cliente, com selo “Atualizado em 15/12/2026”, 26 eventos de 16 a 30/12/2026 agrupados por dia, filtros Todos/Hoje/Esta semana/Gratuito/Coberto (chuva) com contador, cards com bloco de data, horário, local, selos Gratuito/Coberto/Hoje/ingresso, botões “Como chegar” (Google Maps pelo local) e “Perguntar à SPH” (WhatsApp com mensagem do evento), aviso de possíveis alterações e CTA para encaixar o evento no roteiro. Os eventos são editáveis no **Painel do cliente SPH** (um por linha: data ou período | título | horário | local | selos).
- **Jornal Turístico:** notícias oficiais de turismo da Prefeitura de Poços de Caldas (https://pocosdecaldas.mg.gov.br/categorias-noticias/turismo/) carregadas automaticamente no navegador — WP REST API pela taxonomia da categoria, com reserva para varredura das notícias recentes filtrando a categoria Turismo e para o RSS da categoria. Mostra título, data, resumo curto, imagem pública quando houver e link “Ler na Prefeitura”, com crédito à Prefeitura; não copia o texto integral. Cache local de 30 minutos e nova busca ao reabrir/voltar à aba; se a fonte falhar ou o navegador bloquear (CORS/offline), ficam as matérias demonstrativas da SPH como reserva. Busca, filtros (incl. “Prefeitura · oficial”), leitura em modal das matérias SPH e agenda “a confirmar” continuam. No admin é possível cadastrar, editar, publicar, voltar a rascunho e excluir matérias SPH no `localStorage`.
- **Miniplayer flutuante:** live configurada continua em janela flutuante ao sair da seção ou ao clicar em “Continuar assistindo”, com arrastar, minimizar/expandir, voltar e fechar. Entrevistas com URL configurada no admin abrem em miniplayer equivalente; sem URL, abrem placeholder demonstrativo. Sem URL válida de live, a seção mostra placeholder e não finge transmissão.
- **Compartilhamento:** site, matérias, entrevistas/live, guias e restaurantes têm WhatsApp, Facebook, Telegram, X, LinkedIn, Pinterest, e-mail, copiar link e compartilhamento nativo quando disponível. Instagram copia legenda + link e abre o Instagram, pois não há link direto web equivalente.
- **Mobile:** layout revisado para 360–430px, com menu claro, cards em uma coluna, botões grandes, formulários com fonte de 16px, imagens proporcionais, miniplayer sem cobrir o WhatsApp e sem rolagem horizontal intencional.

## Área do cliente SPH — editor de conteúdos (demonstração)

- Acesso pelo botão **Entrar** → conta de teste `admin@sph.local` / senha `sph123` (somente demonstração).
- O **Painel do cliente SPH** permite editar: nome/slogan, logo (URL https opcional; vazio mantém a logo oficial), cores, hero, sobre, avaliação/Cadastur/horário, seção aplicativo/PWA e instalação, serviços e roteiros com preço/duração, eventos da Agenda (data, título, horário, local e selos gratuito/coberto/ingresso), agenda/missas, títulos das entrevistas, rodapé/Cadastur.
- No mesmo painel já ficam: WhatsApp, Instagram/Facebook/YouTube/TikTok, entrevistas/live, Jornal Turístico manual (além das notícias oficiais da Prefeitura), guias/restaurantes com aprovações e pedidos de clientes.
- **Salvar:** alterações aplicadas na hora e guardadas no `localStorage` do navegador usado na demonstração.
- **Exportar/Importar:** botões no topo do editor geram e leem `sph-tour-configuracoes.json` (configurações, matérias, cadastros e pedidos). **Restaurar padrão** volta as configurações originais mantendo cadastros, pedidos e matérias.
- **Produção:** para editar de qualquer aparelho e sincronizar site, PWA e APK em tempo real é necessário backend com autenticação segura, permissões por usuário, banco de dados e API — o editor demonstrativo foi organizado para ligar nessa estrutura. Não usar a senha de teste em produção.

## Revisão mobile e vídeo do cliente (16/12/2026)
- Layout revisado para telas de 320–430px: cabeçalho em grade sem quebra do subtítulo, menu mobile rolável, hero com botões e selos empilhados, prévia do aplicativo sem cortes, formulários em uma coluna, filtros da Agenda/Jornal roláveis, cards em uma coluna e WhatsApp flutuante compacto sem cobrir o rodapé/CTAs ao rolar até o fim.
- Todas as ocorrências da logo oficial usam a mesma imagem quadrada transparente, com `object-fit: contain`, sem distorção ou corte: cabeçalho, rodapé, aplicativo, celular, voucher, WhatsApp, login e painel.
- Short público do cliente incorporado na seção Aplicativo em moldura vertical 9:16: “Aplicativo da SPH: conheça Poços de Caldas pelo celular” — https://www.youtube.com/shorts/R0YLrn9VZ30 — com link para o canal https://youtube.com/@sphturismo.
