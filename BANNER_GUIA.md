# 🖼️ Como Configurar o Banner (Imagem de Fundo)

## 📍 Onde Colocar o Banner

O banner é a **imagem de fundo que ocupa toda a tela** do seu site. Aqui está como configurar:

## Passo 1: Preparar a Imagem

1. Escolha uma imagem que você quer usar como fundo
2. Pode ser qualquer formato: `.jpg`, `.png`, `.gif`, `.webp`
3. **Recomendação**: Use uma imagem grande (mínimo 1920x1080px) para ficar nítida

## Passo 2: Adicionar a Imagem na Pasta `assets/`

1. Coloque sua imagem de banner na pasta `assets/`
2. Nomeie como: `banner.jpg` (ou outro nome que quiser)

**Exemplo de estrutura:**
```
gokuxultra3/
├── assets/
│   ├── profile.jpg      ← Sua foto de perfil
│   ├── banner.jpg       ← Sua imagem de fundo (NOVA!)
│   └── musica.mp3       ← Sua música
```

## Passo 3: Configurar no `config.js`

Abra o arquivo `config.js` e procure por:

```javascript
// Banner/Imagem de Fundo (ocupando toda a tela)
// Coloque a URL da imagem de fundo aqui
banner: "assets/banner.jpg",
```

**Altere para o nome do seu arquivo**, por exemplo:
- `banner: "assets/meu-banner.jpg"`
- `banner: "assets/fundo.png"`
- `banner: "assets/carro.jpg"`

## Passo 4: Ajustar a Opacidade (Transparência)

Se a imagem ficar muito escura ou muito clara, você pode ajustar a **opacidade** (transparência) do banner.

No `config.js`, procure por:

```javascript
cores: {
  primaria: "#ff0000",
  secundaria: "#00ff00",
  fundo: "#000000",
  texto: "#ffffff",
  opacidadeBanner: 0.4       // ← Altere este valor
}
```

**Valores de opacidade:**
- `0.1` = Muito transparente (quase invisível)
- `0.3` = Bem transparente
- `0.4` = Padrão (recomendado)
- `0.6` = Menos transparente
- `0.8` = Bem escuro
- `1.0` = Completamente opaco (sem transparência)

**Exemplo:**
```javascript
opacidadeBanner: 0.5  // 50% de transparência
```

## Passo 5: Mostrar Banner na Tela de Entrada

Se quiser que o banner apareça também na tela "CLICK TO ENTER...", deixe assim:

```javascript
bannerNaEntrada: true   // Mostra o banner na tela de entrada
```

Se quiser apenas na página principal:

```javascript
bannerNaEntrada: false  // Oculta o banner na tela de entrada
```

## 🎨 Exemplos de Configuração

### Exemplo 1: Banner com Transparência Média
```javascript
banner: "assets/banner.jpg",
cores: {
  opacidadeBanner: 0.4
},
bannerNaEntrada: true
```

### Exemplo 2: Banner Bem Escuro
```javascript
banner: "assets/carro.jpg",
cores: {
  opacidadeBanner: 0.7
},
bannerNaEntrada: false
```

### Exemplo 3: Banner Bem Transparente
```javascript
banner: "assets/fundo.png",
cores: {
  opacidadeBanner: 0.2
},
bannerNaEntrada: true
```

## 📱 Como Fica na Prática

### Sem Banner:
```
[Tela preta com seu nome e links]
```

### Com Banner:
```
[Imagem de fundo semitransparente]
[Seu nome e links por cima]
```

O conteúdo (nome, foto, links, player) fica **por cima** da imagem de fundo, com um fundo semi-transparente para melhor legibilidade.

## ✅ Checklist

- ✅ Imagem de banner está em `assets/banner.jpg`
- ✅ Arquivo `config.js` aponta para o caminho correto
- ✅ Opacidade está ajustada (0.1 a 1.0)
- ✅ Banner na entrada está configurado (true/false)

## 🚀 Pronto!

Seu site agora terá um **banner/fundo personalizado** ocupando toda a tela! 🎉

Se a imagem não aparecer, verifique:
1. O caminho está correto em `config.js`?
2. O arquivo existe em `assets/`?
3. O arquivo foi enviado para Square Cloud?
