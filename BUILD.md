# BUILD.md — passos para ambiente de produção

Recomenda-se usar uma pipeline com as etapas abaixo (exemplo usando Node.js + npm):

1. Instalar dependências
   - `npm install` (se houver ferramentas)
2. Linters e testes
   - `npm run lint`
   - `npm run test`
3. Build para produção
   - Minificar CSS/JS (ex.: cssnano, terser)
   - Gerar assets otimizados (imagem: imagemin)
   - Geração de sourcemaps (opcional)
4. Empacotar e deploy
   - Fazer tag `git tag -a v1.0.0 -m "v1.0.0"`
   - Deploy para um host estático (Netlify, Vercel, GitHub Pages)

Observação: este repositório já inclui versões minificadas básicas. Para produção real, substitua por builds gerados por ferramentas.
