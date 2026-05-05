# 🚀 Guia Completo: Hospedar na Square Cloud

## Passo 1: Acessar Square Cloud

1. Abra o navegador e vá para: **https://squareweb.app**
2. Clique em **"Sign Up"** (ou **"Criar Conta"** se estiver em português)
3. Crie sua conta com email e senha

## Passo 2: Criar um Novo Projeto

1. Após fazer login, clique em **"New Project"** ou **"Novo Projeto"**
2. Escolha um nome para seu projeto (pode ser `gokuxultra3`)
3. Selecione **"Node.js"** como runtime
4. Clique em **"Create"** ou **"Criar"**

## Passo 3: Fazer Upload dos Arquivos

Existem 2 formas de fazer upload:

### Opção A: Upload via Interface Web (Mais Fácil)

1. Na dashboard do seu projeto, procure por **"Files"** ou **"Arquivos"**
2. Clique em **"Upload"** ou **"Enviar Arquivos"**
3. Selecione e envie os seguintes arquivos:
   - `index.html`
   - `config.js`
   - `app.js`
   - `package.json`
   - `css/styles.css`
   - `js/main.js`
   - `assets/profile.jpg` (sua imagem)
   - `assets/musica.mp3` (sua música)

### Opção B: Upload via Git (Recomendado)

1. Na dashboard, procure por **"Git"** ou **"GitHub"**
2. Conecte seu repositório GitHub
3. Faça push dos arquivos para o repositório
4. Square Cloud fará deploy automaticamente

## Passo 4: Configurar o Domínio

1. Na dashboard do projeto, vá para **"Settings"** ou **"Configurações"**
2. Procure por **"Domain"** ou **"Domínio"**
3. Você verá um domínio padrão como: `seu-projeto-abc123.squareweb.app`
4. Para usar **`gokuxultra3.squareweb.app`**:
   - Clique em **"Custom Domain"** ou **"Domínio Personalizado"**
   - Digite: `gokuxultra3`
   - Clique em **"Save"** ou **"Salvar"**

## Passo 5: Configurar Variáveis de Ambiente (Opcional)

1. Em **"Settings"**, procure por **"Environment Variables"**
2. Se quiser, adicione:
   ```
   PORT=3000
   NODE_ENV=production
   ```
3. Clique em **"Save"** ou **"Salvar"**

## Passo 6: Fazer Deploy

1. Clique em **"Deploy"** ou **"Fazer Deploy"**
2. Aguarde a conclusão (geralmente leva 1-2 minutos)
3. Você verá uma mensagem de sucesso

## ✅ Pronto!

Seu site estará disponível em:
```
https://gokuxultra3.squareweb.app
```

## 🔧 Troubleshooting

### Se receber erro 404:
- Certifique-se de que `app.js` e `package.json` estão na raiz
- Verifique se `index.html` está no mesmo diretório que `app.js`

### Se a música não toca:
- Certifique-se de que `assets/musica.mp3` foi enviado
- Verifique o caminho em `config.js`: `musica: { url: "assets/musica.mp3" }`

### Se a imagem não aparece:
- Certifique-se de que `assets/profile.jpg` foi enviado
- Verifique o caminho em `config.js`: `imagemPerfil: "assets/profile.jpg"`

### Se o site não carrega:
- Clique em **"Logs"** ou **"Registros"** para ver erros
- Verifique se `app.js` está correto
- Tente fazer deploy novamente

## 📝 Resumo dos Arquivos Necessários

```
gokuxultra3/
├── app.js                 ✅ Obrigatório
├── package.json          ✅ Obrigatório
├── index.html            ✅ Obrigatório
├── config.js             ✅ Obrigatório
├── css/
│   └── styles.css        ✅ Obrigatório
├── js/
│   └── main.js           ✅ Obrigatório
└── assets/
    ├── profile.jpg       ✅ Sua imagem
    └── musica.mp3        ✅ Sua música
```

## 🎉 Pronto!

Seu site estará online em **https://gokuxultra3.squareweb.app** com:
- ✨ Tela de entrada interativa
- 🎵 Música automática
- 🔗 Links de redes sociais
- 🌈 Efeitos visuais modernos

Divirta-se! 🚀
