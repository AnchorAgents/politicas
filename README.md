# Políticas — Kairós CyberSec

Páginas públicas exigidas pelo App Review da Meta para o app **Kairós CyberSec**
(App ID `941598331649631`).

| Página | URL |
|---|---|
| Política de Privacidade | https://politicas.anchorin.com.br/ |
| Exclusão de dados | https://politicas.anchorin.com.br/exclusao.html |
| Termos de Serviço | https://politicas.anchorin.com.br/termos.html |

Hospedagem: GitHub Pages (branch `main`, raiz), domínio customizado `politicas.anchorin.com.br`
com CNAME apontando para `anchoragents.github.io` **em modo DNS only** no Cloudflare
(proxy laranja quebra a emissão do certificado do GitHub).

## Onde essas URLs são usadas

App Dashboard → Configurações do app → Básico:

- **URL da política de privacidade** → a primeira
- **URL das instruções de exclusão de dados** → a segunda

## Editar

Conteúdo em `index.html` e `exclusao.html`, estilo em `assets/style.css`, sem build.
Commit na `main` publica em ~1 minuto.

O canal de privacidade hoje é `leonardorpimentel@gmail.com` (o mesmo e-mail de contato do app).
Se `privacidade@anchorin.com.br` for criado, trocar nas duas páginas.
