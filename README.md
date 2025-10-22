# RMV CallCenter - Site Institucional

Site institucional da RMV CallCenter, especialista em soluções de atendimento para provedores de internet.

## 🚀 Tecnologias

- HTML5
- CSS3 (Custom Properties, Flexbox)
- JavaScript (Vanilla)
- Google Fonts (Inter)

## 💡 Funcionalidades

- Design responsivo
- Animações suaves
- Otimizado para SEO
- Alta performance
- Acessibilidade

## 📦 Estrutura do Projeto

```
site/
├── assets/
│   ├── css/
│   │   └── styles.css
│   └── images/
│       └── logo.svg
├── index.html
└── about.html
```

## 🔧 Desenvolvimento Local

1. Clone o repositório:
```bash
git clone https://github.com/etmaduckso/rmv-callcenter-site.git
```

2. Abra o projeto em seu editor favorito (recomendamos VS Code)

3. Para visualizar, abra o arquivo `index.html` em seu navegador ou use um servidor local

## 📝 Licença

© 2022 RMV - CallCenter. Todos os direitos reservados.

Pequeno site estático de manutenção para subir uma página "Em construção" enquanto o site completo é desenvolvido.

Arquivos principais

- `index.html` - Página principal com conteúdo "Em construção" responsivo e acessível.
- `assets/css/styles.css` - Estilos base com paleta de cores assumida.
- `_headers` - Exemplo de headers para Netlify (ajustar no deploy final).

Paleta de cores (assumida)

- Azul escuro: `#0B3D91`
- Laranja: `#FF7A18`
- Branco: `#FFFFFF`
- Cinza claro: `#F5F7FA`

Como testar localmente

1. Abrir `index.html` no navegador (basta abrir o arquivo). Para teste mais verdadeiro, rode um servidor estático:

```powershell
# usando o Node http-server; instale primeiro se necessário
npm install -g http-server; http-server . -p 8080
```

Boas práticas incluídas

- Acessibilidade: foco visível, uso de roles e texto alternativo para logo quando aplicável.
- Segurança: metatags iniciais e arquivo `_headers` com recomendações. Cabeçalhos reais devem ser definidos no servidor ou CDN.
- Performance: cache para assets estáticos via `_headers` (Netlify) e compressão recomendada.
- DevOps: recomendamos usar CI/CD com GitHub Actions para build e deploy automático (exemplos abaixo).

Próximos passos recomendados

- Confirmar paleta de cores e texto de contato (email/telefone).
- Registrar o domínio e configurar DNS (A/ALIAS e registros CNAME conforme o provedor).
- Configurar pipeline de CI para deploy automático para Netlify ou GitHub Pages.
- Implementar validações de segurança mais rígidas (CSP restrito, cookies seguros, HSTS).

Exemplo simples de GitHub Actions (deploy para Netlify ou Pages) e instruções de DNS podem ser adicionados quando confirmar o provedor de hospedagem.

---

Créditos: Página gerada automaticamente pelo assistente para scaffolding inicial.

## Deploy e CI (exemplo)

- GitHub Pages: há um workflow de exemplo em `.github/workflows/deploy.yml` que publica a pasta `site` no branch `gh-pages`.
- Netlify: arraste o repositório para Netlify ou conecte via GitHub; o arquivo `_headers` será aplicado automaticamente por Netlify.

## Notas de segurança e boas práticas

- Sempre defina cabeçalhos de segurança no nível do servidor/CDN: HSTS, CSP (estrito), X-Frame-Options, X-Content-Type-Options.
- Use HTTPS obrigatório e renove certificados automaticamente via Let's Encrypt ou pelo provedor.
- Ative verificações básicas no CI: lint, build, varredura de dependências (Snyk/Dependabot) e testes unitários.
- Para produção, configure CSP removendo 'unsafe-inline' e servindo scripts/estilos via hashes ou nonces.

## Próximos passos

1. Confirme a paleta de cores e o texto de contato (email/telefone) que devem aparecer.
2. Decida provedor de hospedagem (Netlify, Vercel, GitHub Pages) para que eu ajuste o workflow.
3. Se quiser, eu já crio o pipeline de CI com lint/build e integração com DNS automático.