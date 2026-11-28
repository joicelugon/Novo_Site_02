# Site Joice Lugon

Site estático em português. O conteúdo publicável está em `public/`; `public/index.html` é a página de entrada e a raiz do artefato do GitHub Pages. Não há etapa de build nem dependências de runtime.

## Visualização local

```sh
python3 -m http.server 8000 --directory public
```

## GitHub Pages

O workflow `.github/workflows/pages.yml` publica **somente quando acionado manualmente** em **Actions → Publicar site no GitHub Pages → Run workflow**. Ele envia o conteúdo de `public/`, de modo que `index.html` fica na raiz da publicação. Commits e pushes não disparam publicação.

Para usar o workflow, a fonte de Pages deve estar definida como **GitHub Actions** em **Settings → Pages → Build and deployment**. A integração disponível não conseguiu ler as configurações de Pages; esse passo deve ser feito pelo proprietário do repositório. O ajuste de fonte não exige trocar o domínio. Este repositório não inclui `CNAME`, e os metadados preservam o domínio atual `joicelugon.com.br`.

O repositório está privado. A disponibilidade de GitHub Pages para repositórios privados depende do plano GitHub; em contas Free, Pages está disponível para repositórios públicos. Mesmo quando Pages é permitido a partir de um repositório privado, o site publicado fica público. Não torne o repositório público sem revisar e autorizar essa mudança.

## Recursos e dependências externas

O logotipo e o retrato profissional são servidos pelos arquivos versionados em `public/assets/`. As fontes DM Sans e Lora são carregadas do Google Fonts; se o serviço externo estiver indisponível, o CSS oferece fontes de fallback. Os links de atendimento e serviços externos (WhatsApp, Hotmart, Instagram, TikTok e e-mail) permanecem como links, não como dependências para carregar a página.
