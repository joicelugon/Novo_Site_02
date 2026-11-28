# Auditoria de portabilidade — Joice Lugon

**Data:** 28/11/2026

**Repositório:** `joicelugon/Novo_Site_02` (branch `main`, privado)

## Resultado

O site em si é estático e não faz chamadas a APIs nem depende de serviços internos da Manus para renderizar ou operar. Os caminhos que antes dependiam de `/manus-storage/` foram substituídos por recursos locais. O artefato do GitHub Pages usa a pasta `public/` como raiz, onde `index.html`, CSS, JavaScript, logo e foto estão juntos.

Os arquivos estão preparados para publicação, mas **o Pages ainda não foi ativado nem testado por um deploy**. A integração GitHub não conseguiu ler as configurações de Pages (API respondeu 403). O workflow foi deliberadamente configurado para execução manual, evitando publicar automaticamente ao fazer commit. A elegibilidade depende do plano da conta porque o repositório é privado. O GitHub inclui Pages para repositórios públicos no plano Free e para repositórios privados no Pro; páginas publicadas são públicas mesmo quando o repositório permanece privado [1] [2].

## Arquivos revisados ou corrigidos

- `public/assets/FotoSentada.webp`: incluída a foto profissional original fornecida, em WebP, 1365 × 2048 px. A cópia foi conferida byte a byte contra `/home/ubuntu/upload/FotoSentada.webp`; a imagem não foi editada nem substituída.
- `public/assets/logo.png`: logo existente, preservado e reutilizado nas referências de marca e favicon.
- `public/index.html`: favicon, stylesheet, script, logo e retrato agora usam caminhos relativos dentro de `public/`, compatíveis com a URL de projeto do Pages (`/<repositório>/`). As imagens Open Graph/Twitter usam `https://joicelugon.com.br/assets/FotoSentada.webp`. O canonical, `og:url`, textos, identidade visual e links de WhatsApp, Hotmart, Instagram, TikTok e e-mail foram preservados.
- `public/.nojekyll`: adicionado para servir os arquivos estáticos sem processamento Jekyll.
- `.github/workflows/pages.yml`: workflow com validação dos arquivos necessários e publicação do conteúdo de `public/`; o único gatilho é `workflow_dispatch`, portanto push/commit não inicia deploy.
- `README.md`: instruções de pré-visualização e publicação manual, com aviso sobre privacidade e configuração pendente.

`public/styles.css` e `public/app.js` não precisaram de correções: o CSS não contém caminhos para imagens/fontes locais ausentes; o JavaScript só controla o menu mobile, Escape e o ano do rodapé, sem `fetch`, SDK ou API. `public/robots.txt` e `public/sitemap.xml` continuam apontando para `joicelugon.com.br`. Nenhum `CNAME`, DNS, canonical ou domínio foi trocado.

## Dependências externas e itens de plataforma

As famílias tipográficas DM Sans e Lora continuam carregadas de `fonts.googleapis.com`/`fonts.gstatic.com` para preservar a aparência. Se o serviço estiver indisponível, há fallbacks CSS (`Arial` e `Georgia`). WhatsApp, Hotmart, Instagram, TikTok e o endereço de e-mail são destinos de links, não serviços necessários para carregar o site.

`app.config.ts` e `public/manus-routes.json` são metadados do projeto Manus, não recursos usados pelo site estático. `app.config.ts` ainda guarda uma URL do CDN da Manus para a marca do projeto; o workflow envia apenas `public/`, e o HTML/JavaScript não a consultam. Esses itens não integram o runtime publicado.

## O que falta para publicar

1. Confirmar um plano elegível para Pages com o repositório privado; alternativamente, tornar o repositório público exigiria decisão explícita do proprietário e não foi feito.
2. Em **Settings → Pages → Build and deployment**, selecionar **GitHub Actions**, conforme a documentação oficial [2]. A integração atual não permitiu consultar ou alterar esse ajuste.
3. Quando houver autorização para publicar, iniciar manualmente **Actions → Publicar site no GitHub Pages → Run workflow**. Isso não altera o domínio; a configuração de domínio e DNS fica separada.

**Conclusão:** estrutura estática e workflow de publicação preparados; prontidão técnica do artefato confirmada. A publicação efetiva permanece pendente da elegibilidade/configuração de Pages e de uma execução manual. Nenhuma versão foi publicada nesta auditoria.

## Referências

[1]: https://docs.github.com/en/get-started/learning-about-github/githubs-products "GitHub plans and available products"
[2]: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site "Configuring a publishing source for GitHub Pages"
