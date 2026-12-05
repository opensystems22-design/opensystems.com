# Segurança do site Open Systems

O site é uma página estática: não tem login, banco de dados, pagamento nem servidor próprio.
Por isso só parte dos 20 itens da lista se aplica agora. O restante vira checklist para os sistemas que você construir para clientes.

## Já aplicado no site
- **5. HTTPS em tudo:** `upgrade-insecure-requests` + redirecionamento no servidor (`.htaccess`).
- **13. Sem redirecionamento aberto:** nenhum link ou formulário redireciona para endereço vindo de parâmetro; `base-uri` e `form-action` restritos.
- **17. Cabeçalhos de segurança:** política de conteúdo (CSP) no HTML; HSTS, X-Frame-Options, nosniff, COOP e Permissions-Policy em `_headers` / `.htaccess`.
- **Scripts e estilos protegidos por hash:** a CSP não usa `'unsafe-inline'` para scripts. Só o código do próprio site roda. Se você editar o HTML à mão, o hash muda e o site para de funcionar. Peça a regeneração do arquivo.
- **7. Sem modo debug:** nenhum console.log nem código de teste.
- Links externos com `rel="noopener noreferrer"`. Sem Tailwind via CDN: menos dependências de terceiros.

## Precisa ser feito na hospedagem
- Envie `_headers` (Cloudflare Pages / Netlify) ou `.htaccess` (Apache) junto com `index.html`.
- Ative HTTPS e "Always use HTTPS" no domínio.
- Depois de publicar, teste em securityheaders.com.

## Itens para sistemas com back-end
1 senha padrão · 2 duas etapas no admin · 3 banco fora da internet · 4 servidor só com chave SSH · 6 senha no site de teste · 8 login que não revela se o e-mail existe · 9 link de senha com prazo · 10 assinatura do token · 11 admin checado no servidor · 12 barrar pedidos forjados (CSRF) · 14 resgate em dobro · 15 pagamento no servidor · 16 limite nas listagens · 18 bibliotecas atualizadas · 19 bloqueio de quem erra muito · 20 alerta de atividade estranha.
