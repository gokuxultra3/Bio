# Goku Ultra 3 - Bio Link Site

Um site estilo **guns.lol** com tela de entrada interativa, player de música automático e efeitos visuais modernos. Pronto para hospedar na **Square Cloud**.

## 📁 Estrutura do Projeto

```
gokuxultra3/
├── index.html          # Arquivo principal do site
├── config.js           # ARQUIVO DE CONFIGURAÇÃO (edite aqui!)
├── css/
│   └── styles.css      # Estilos e animações
├── js/
│   └── main.js         # Lógica interativa
├── assets/
│   ├── profile.jpg     # Sua imagem de perfil
│   └── musica.mp3      # Sua música
└── README.md           # Este arquivo
```

## 🎨 Como Configurar

### 1. **Editar o arquivo `config.js`**

Abra o arquivo `config.js` e altere as seguintes informações:

```javascript
const CONFIG = {
  // Seu nome/username
  nome: "gokuxultra3",
  
  // Descrição/lema
  descricao: "noprocederdacaminhada.",
  
  // Localidade (com emoji de bandeira)
  localidade: "🇧🇷 BRASIL",
  
  // Caminho da imagem de perfil
  imagemPerfil: "assets/profile.jpg",
  
  // Links das redes sociais
  redesSociais: {
    discord: {
      url: "https://discord.gg/seu-servidor"
    },
    tiktok: {
      url: "https://tiktok.com/@seu-usuario"
    },
    instagram: {
      url: "https://instagram.com/seu-usuario"
    }
  },
  
  // Configuração da música
  musica: {
    url: "assets/musica.mp3",
    titulo: "Não Temos Medo",
    artista: "TZ da Coronel",
    duracao: "2:15"
  }
};
```

### 2. **Adicionar sua imagem de perfil**

- Coloque sua imagem na pasta `assets/` com o nome `profile.jpg`
- Ou altere o caminho em `config.js` se usar outro nome

### 3. **Adicionar sua música**

- Coloque o arquivo de áudio na pasta `assets/` com o nome `musica.mp3`
- Ou altere o caminho em `config.js` se usar outro nome
- Formatos suportados: `.mp3`, `.wav`, `.ogg`, `.m4a`

### 4. **Configurar os links das redes sociais**

Edite os URLs em `config.js`:

```javascript
redesSociais: {
  discord: {
    url: "https://discord.gg/seu-codigo"  // Seu servidor Discord
  },
  tiktok: {
    url: "https://tiktok.com/@seu-usuario"  // Seu TikTok
  },
  instagram: {
    url: "https://instagram.com/seu-usuario"  // Seu Instagram
  }
}
```

## 🚀 Como Hospedar na Square Cloud

### Passo 1: Preparar os arquivos

1. Crie uma pasta com todos os arquivos do projeto
2. Certifique-se de que tem:
   - `index.html`
   - `config.js`
   - `css/styles.css`
   - `js/main.js`
   - `assets/profile.jpg`
   - `assets/musica.mp3`

### Passo 2: Criar um arquivo `app.js` (para Square Cloud)

Crie um arquivo `app.js` na raiz do projeto:

```javascript
const express = require('express');
const path = require('path');
const app = express();

// Servir arquivos estáticos
app.use(express.static(path.join(__dirname)));

// Rota principal
app.get('/', (req, res) => {
  res.sendFile(path.join(__dirname, 'index.html'));
});

// Iniciar servidor
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Servidor rodando em http://localhost:${PORT}`);
});
```

### Passo 3: Criar arquivo `package.json`

```json
{
  "name": "gokuxultra3",
  "version": "1.0.0",
  "description": "Bio Link Site",
  "main": "app.js",
  "scripts": {
    "start": "node app.js"
  },
  "dependencies": {
    "express": "^4.18.2"
  }
}
```

### Passo 4: Fazer upload na Square Cloud

1. Acesse [squareweb.app](https://squareweb.app)
2. Crie uma nova aplicação
3. Faça upload dos arquivos do projeto
4. Configure o domínio como `gokuxultra3`
5. Deploy!

Seu site estará em: **https://gokuxultra3.squareweb.app**

## 🎵 Características

✅ **Tela de Entrada Interativa** - "CLICK TO ENTER..." com efeito glitch  
✅ **Música Automática** - Toca automaticamente ao entrar  
✅ **Player Completo** - Play, pause, progresso, tempo  
✅ **Redes Sociais** - Discord, TikTok, Instagram com ícones  
✅ **Efeitos Visuais** - Glitch text, gradientes, animações  
✅ **Responsivo** - Funciona em mobile, tablet e desktop  
✅ **Fácil de Configurar** - Tudo em um arquivo `config.js`

## 🎮 Personalizações Avançadas

### Mudar as cores

No arquivo `css/styles.css`, procure por `:root` e altere:

```css
:root {
  --cor-primaria: #ff0000;      /* Vermelho */
  --cor-secundaria: #00ff00;    /* Verde */
  --cor-fundo: #000000;         /* Preto */
  --cor-texto: #ffffff;         /* Branco */
}
```

### Mudar a mensagem de entrada

Em `config.js`:

```javascript
mensagemEntrada: "CLICK TO ENTER..."
```

### Adicionar mais redes sociais

Em `config.js`, adicione no objeto `redesSociais`:

```javascript
redesSociais: {
  // ... outras redes
  youtube: {
    nome: "YouTube",
    url: "https://youtube.com/@seu-canal",
    icone: "📺"
  }
}
```

E em `index.html`, adicione um novo botão:

```html
<a id="youtube-btn" href="#" class="botao-rede youtube" target="_blank">
  <i class="fab fa-youtube"></i>
</a>
```

## 📱 Suporte

Se tiver dúvidas ou problemas:

1. Verifique se os caminhos dos arquivos estão corretos em `config.js`
2. Certifique-se de que os arquivos de música e imagem existem em `assets/`
3. Teste localmente abrindo `index.html` no navegador
4. Verifique o console do navegador (F12) para erros

## 📄 Licença

Livre para usar e modificar conforme desejar!

---

**Criado com ❤️ para você!**
