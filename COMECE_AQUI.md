# 🚀 COMECE AQUI - Guia Rápido

Bem-vindo! Aqui está tudo que você precisa fazer para usar o site:

## 📝 Passo 1: Editar o `config.js`

Abra o arquivo **`config.js`** e altere:

```javascript
nome: "seu-nome-aqui",
descricao: "sua-descricao-aqui",
localidade: "🇧🇷 BRASIL",

// Links das redes sociais
redesSociais: {
  discord: { url: "seu-link-discord" },
  tiktok: { url: "seu-link-tiktok" },
  instagram: { url: "seu-link-instagram" }
},

// Caminho da música
musica: {
  url: "assets/musica.mp3",
  titulo: "Não Temos Medo",
  artista: "TZ da Coronel",
  duracao: "2:15"
},

// Caminho do banner
banner: "assets/banner.jpg"
```

## 📁 Passo 2: Adicionar Seus Arquivos na Pasta `assets/`

Coloque estes 3 arquivos na pasta `assets/`:

1. **`profile.jpg`** - Sua foto de perfil
2. **`musica.mp3`** - A música "Não Temos Medo"
3. **`banner.jpg`** - Sua imagem de fundo (que ocupa toda a tela)

```
assets/
├── profile.jpg    ← Sua foto
├── musica.mp3     ← Sua música
└── banner.jpg     ← Seu banner/fundo
```

## 🎨 Passo 3: Personalizar (Opcional)

- **Mudar cores**: Edite `config.js` na seção `cores`
- **Ajustar transparência do banner**: Altere `opacidadeBanner` (0.1 a 1.0)
- **Mudar mensagem de entrada**: Edite `mensagemEntrada`

## 🌐 Passo 4: Hospedar na Square Cloud

1. Acesse **https://squareweb.app**
2. Crie uma conta (se não tiver)
3. Crie um novo projeto Node.js
4. Faça upload de **TODOS** os arquivos (incluindo pasta `assets/`)
5. Vá em **Settings** → **Domain** → **Custom Domain**
6. Digite: `gokuxultra3`
7. Clique em **Deploy**

Seu site estará em: **https://gokuxultra3.squareweb.app**

## 📚 Arquivos Importantes

| Arquivo | O que é |
|---------|---------|
| `config.js` | **EDITE AQUI** - Suas informações pessoais |
| `index.html` | Página principal (não precisa mexer) |
| `css/styles.css` | Estilos (não precisa mexer) |
| `js/main.js` | Lógica (não precisa mexer) |
| `app.js` | Servidor (não precisa mexer) |
| `package.json` | Dependências (não precisa mexer) |
| `assets/` | **Coloque aqui**: foto, música, banner |

## 📖 Guias Completos

- **`README.md`** - Guia completo do projeto
- **`BANNER_GUIA.md`** - Como configurar o banner/fundo
- **`GUIA_SQUARE_CLOUD.md`** - Passo a passo para hospedar

## ✨ Características

✅ Tela de entrada com "CLICK TO ENTER..."  
✅ Música que toca automaticamente  
✅ Player completo (play, pause, progresso)  
✅ 3 botões de redes sociais  
✅ Banner/fundo personalizável  
✅ Efeitos visuais modernos  
✅ Responsivo (mobile, tablet, desktop)  

## 🎉 Pronto!

Você tem tudo que precisa. É só:
1. Editar `config.js`
2. Adicionar seus arquivos em `assets/`
3. Fazer upload para Square Cloud
4. Pronto! Seu site está online!

Dúvidas? Veja os guias completos nos arquivos `.md`

---

**Boa sorte! 🚀**
