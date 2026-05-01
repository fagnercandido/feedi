# feedi-site

Landing page e privacy policy do app **Feedi**, servido via GitHub Pages.

- Site: HTML estático em `docs/` (10 idiomas)
- Privacy policy: `docs/privacy.html` (URL exigida pelo App Store Connect)
- Sem build: `docs/` é hospedado tal-qual pelo Pages

---

## Pré-visualizar localmente

```bash
cd /Users/fagnercandido/Documents/development/sources/feedi-site
python3 -m http.server 4173 --directory docs
# abrir http://localhost:4173
```

Testar todos os idiomas no seletor do canto superior direito antes de publicar.

---

## Publicar no GitHub Pages (primeiro deploy)

> **Importante — escolha do nome do repositório**
>
> A `Privacy Policy URL` declarada em `ASCSubmission/metadata.md` (no projeto principal) é
> `https://fagnercandido.github.io/feedi/privacy.html`.
>
> - Se quiser **manter** essa URL: crie o repo no GitHub com o nome `feedi`.
> - Se preferir o nome `feedi-site`: a URL final vira `https://fagnercandido.github.io/feedi-site/privacy.html` e é preciso atualizar `metadata.md` (e o que estiver no App Store Connect, se já tiver submetido).
>
> O nome local da pasta (`feedi-site/`) é independente — só conta o nome no GitHub.

### Opção A — usando `gh` CLI (mais rápido)

Pré-requisitos: `brew install gh && gh auth login`.

```bash
cd /Users/fagnercandido/Documents/development/sources/feedi-site

git init
git add .
git commit -m "Initial commit"

# Trocar "feedi" por "feedi-site" se preferir o outro nome
gh repo create feedi --public --source=. --remote=origin --push

# Habilitar GitHub Pages a partir do diretório /docs na branch main
gh api -X POST repos/fagnercandido/feedi/pages \
  -f source.branch=main \
  -f source.path=/docs
```

A primeira build do Pages leva ~1–2 minutos. Verificar status:

```bash
gh api repos/fagnercandido/feedi/pages
```

Quando `status: built`, abrir:

- `https://fagnercandido.github.io/feedi/`
- `https://fagnercandido.github.io/feedi/privacy.html` ← URL exigida pela Apple

### Opção B — pela interface web

1. Criar o repo manualmente em <https://github.com/new> (nome: `feedi` ou `feedi-site`, público)
2. No terminal:
   ```bash
   cd /Users/fagnercandido/Documents/development/sources/feedi-site
   git init
   git remote add origin git@github.com:fagnercandido/<NOME-DO-REPO>.git
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git push -u origin main
   ```
3. No GitHub: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: `main` / `/docs`
   - Salvar e aguardar ~1–2 min

---

## Atualizações futuras

Qualquer mudança em `docs/` é publicada após `git push`:

```bash
cd /Users/fagnercandido/Documents/development/sources/feedi-site
# editar docs/...
git add docs
git commit -m "Update copy"
git push
```

O Pages republica em ~30s–2min. Verificar com:

```bash
gh run list --repo fagnercandido/<NOME-DO-REPO> --limit 3
```

---

## Domínio personalizado (opcional)

Se quiser usar `feedi.app` ou similar:

1. Comprar o domínio
2. Configurar DNS apontando pro GitHub Pages (4 registros A para `185.199.108.153`–`111.153`)
3. Em Settings → Pages → Custom domain, colar o domínio
4. Marcar **Enforce HTTPS** depois que o cert Let's Encrypt for emitido (~10 min)
5. Criar arquivo `docs/CNAME` com o domínio (uma linha) — o GitHub costuma criar sozinho
6. Atualizar todas as URLs em `ASCSubmission/metadata.md` e na privacy policy

---

## Estrutura

```
feedi-site/
├── README.md          ← este arquivo
├── .gitignore
└── docs/              ← raiz pública (servida pelo Pages)
    ├── index.html     ← landing EN (master)
    ├── style.css      ← estilos compartilhados
    ├── privacy.html   ← Privacy Policy (Apple exige)
    ├── pt/            ← traduções por idioma
    ├── es/  fr/  de/  ja/  ru/
    ├── ar/  hi/  zh-Hans/   ← copy antigo, pendente de revisão por nativo
    └── screenshots/   ← imagens dos mockups
```

---

## Checklist antes de submeter o app

- [ ] Repo criado e publicado no GitHub
- [ ] GitHub Pages habilitado (Settings → Pages → main / `/docs`)
- [ ] `https://fagnercandido.github.io/feedi/` carrega (não 404)
- [ ] `https://fagnercandido.github.io/feedi/privacy.html` carrega (testar em browser anônimo)
- [ ] Seletor de idioma funciona em pelo menos 3 idiomas (EN, PT + um terceiro)
- [ ] URL na metadata do App Store Connect bate com a URL real do Pages
