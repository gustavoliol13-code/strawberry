# 🍓 Strawberry Wordle

Um Wordle romântico e artesanal, feito à mão. Seis palavras, seis lembranças, uma
cartinha no final. Tudo em português, com música, animações e um tema morango.

O jogo é **um único arquivo HTML autossuficiente**: fontes, imagens, trilha sonora e
o runtime já estão embutidos dentro do próprio arquivo. Não precisa de build, nem de
`npm install`, nem de servidor. Basta abrir o `index.html` no navegador — ou publicar
o arquivo em qualquer hospedagem estática.

## ▶️ Rodar localmente

Só abrir o arquivo `index.html` no navegador (duplo clique já funciona).

Se quiser servir por HTTP local (recomendado, porque alguns navegadores tratam
`file://` de forma mais restrita):

```bash
# com Python (já vem instalado na maioria dos sistemas)
python3 -m http.server 8080
# depois abra http://localhost:8080 no navegador
```

## 🚀 Deploy na Vercel

Não há configuração especial: é um site estático com `index.html` na raiz, então a
Vercel detecta e publica automaticamente.

### Opção A — pelo site da Vercel (mais simples)

1. Suba este repositório para o GitHub (passo a passo abaixo).
2. Entre em <https://vercel.com>, faça login com o GitHub.
3. Clique em **Add New… → Project** e selecione este repositório.
4. Em *Framework Preset*, deixe **Other** (nenhum framework). *Build Command* e
   *Output Directory* podem ficar em branco.
5. Clique em **Deploy**. Em poucos segundos você recebe uma URL pública.

### Opção B — pela CLI da Vercel

```bash
npm i -g vercel     # instala a CLI (só na primeira vez)
vercel              # faz o deploy de teste (preview)
vercel --prod       # publica em produção
```

## 📁 Estrutura do repositório

```
.
├── index.html      # o jogo inteiro, autossuficiente (~21 MB)
├── .gitignore
└── README.md
```

> Não há `vercel.json`, `package.json` nem etapa de build. É de propósito: como todo
> o jogo vive dentro do `index.html`, a Vercel só precisa servir esse arquivo estático.

## ⚠️ Observações honestas

- **Tamanho do arquivo (~21 MB).** Como a música (~10 MB) e as fotos estão embutidas
  em base64 dentro do HTML, o primeiro carregamento baixa tudo de uma vez. Funciona
  bem no desktop; em conexões móveis lentas pode demorar alguns segundos para abrir.
  Isso não impede o deploy — só é um ponto de atenção de performance.
- **Música e autoplay.** Os navegadores bloqueiam áudio automático até o usuário
  interagir com a página. O jogo já contorna isso: a música começa quando você
  clica em **"Começar"**. Isso é o comportamento esperado, não um bug.
- **GitHub e o arquivo de 21 MB.** Está bem abaixo do limite do GitHub (aviso em
  50 MB, bloqueio em 100 MB por arquivo), então um `git push` normal funciona —
  não precisa de Git LFS.

## 💡 Melhoria opcional (não obrigatória)

Se em algum momento você quiser deixar o carregamento mais leve, dá para extrair a
música e as fotos para arquivos separados (ex.: `assets/emotions.mp3`) e referenciá-los
por caminho relativo, em vez de deixar tudo embutido. Isso reduz o HTML de ~21 MB para
alguns KB e permite que o navegador faça cache dos arquivos pesados. É um passo à
parte, que mexe no jeito como o bundle foi montado — se quiser seguir por aí, me avise.
