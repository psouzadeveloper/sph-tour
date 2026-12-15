# SPH Tour — prévia demonstrativa

Site demonstrativo de turismo receptivo em Poços de Caldas/MG, criado para apresentação a cliente. Não é sistema de produção: não há backend, banco de dados real, pagamento real, envio de e-mail/WhatsApp ou autenticação segura.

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

- Página pública com hero, sobre, serviços, diferenciais, conheça Poços, história com linha do tempo, pontos turísticos, roteiros, como funciona, FAQ e orçamento.
- Guias e restaurantes aprovados aparecem nas abas públicas.
- Cadastro público de guia/restaurante entra como **pendente** e não aparece publicamente.
- Admin aprova/publica, suspende ou rejeita cadastros e registra validação por **pagamento mensal** ou **conversa pessoal**.
- Admin vê pedidos e altera status.
- Cliente solicita guia/serviço e acompanha pedidos.
- Guia/restaurante vê o status do próprio cadastro.
- Dados persistem apenas no `localStorage` do navegador.

Para reiniciar a demonstração, limpe os dados do site no navegador ou remova a chave `sph-tour-demo-v1` do `localStorage`.

## Fotos e créditos

Fotos baixadas do Wikimedia Commons, licenças confirmadas na API do Commons em 15/12/2026, todas CC BY-SA 4.0, redimensionadas para a prévia:

- `assets/cristo-entardecer.jpg` — NayaraRN — https://commons.wikimedia.org/wiki/File:Cristo_Redentor_de_Po%C3%A7os_de_Caldas_ao_entardecer.jpg
- `assets/praca-pedro-sanches.jpg` — Agnaldo Servo — https://commons.wikimedia.org/wiki/File:Coreto_pra%C3%A7a_Pedro_Sanches_-_Po%C3%A7os_de_Caldas_-_20230304215506.jpg
- `assets/cristo.jpg` — Agnaldo Servo — https://commons.wikimedia.org/wiki/File:Cristo_Redentor_-_Po%C3%A7os_de_Caldas_-_20230304134828.JPG
- `assets/palace-hotel.jpg` — Agnaldo Servo — https://commons.wikimedia.org/wiki/File:Palace_Hotel_-_Po%C3%A7os_de_Caldas_-_20230304104154.jpg
- `assets/thermas.jpg` — Paulo SP/Wikimedia — https://commons.wikimedia.org/wiki/File:Thermas_Ant%C3%B4nio_Carlos,_Po%C3%A7os_de_Caldas,_Minas_Gerais_-_2023-11-01_-_DSC00376.jpg
- `assets/veu-das-noivas.jpg` — Renato J Muniz — https://commons.wikimedia.org/wiki/File:Cachoeira_Veu_das_Noivas_PC-MG.jpg

Licença: https://creativecommons.org/licenses/by-sa/4.0/deed.pt

## Limitações antes de produção

- Confirmar razão social, CNPJ, Cadastur, contatos, WhatsApp, preços, políticas e parceiros reais.
- Substituir contas demo por autenticação real com verificação de e-mail, recuperação segura e 2FA para admin.
- Criar backend/banco com permissões, auditoria, LGPD, upload seguro de documentos/fotos e moderação.
- Integrar pagamento somente após definir valores, provedor e regras de cancelamento/reembolso.
- Validar funcionamento, ingressos, acessibilidade e disponibilidade dos atrativos na data de cada roteiro.

## Prévia em arquivo único

Para abrir direto sem depender de CSS/JS/fotos relativos, use `~/workspace/your_files/SPH-Tour-previa.html`. Esse arquivo embute estilos, JavaScript e fotos otimizadas em base64, mantendo créditos CC BY-SA 4.0 no rodapé.
