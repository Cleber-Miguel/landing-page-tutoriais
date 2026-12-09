# Como publicar o site no GitHub (sem programar)

Repositório de destino: **Cleber-Miguel/landing-page-tutoriais**
Endereço final do site: **https://cleber-miguel.github.io/landing-page-tutoriais/**

## O que tem nesta pasta

```
index.html                      -> página inicial
guia-licenciamento/index.html   -> tutorial 1
copilot-creditos/index.html     -> tutorial 2 (4 imagens já embutidas)
down-upgrade/index.html         -> tutorial 3 (13 imagens já embutidas)
```

Os links da página inicial apontam para as pastas do próprio projeto
(`guia-licenciamento/`, `copilot-creditos/`, `down-upgrade/`). Os tutoriais 2 e 3
são as páginas originais salvas do site da Michele, sem alteração. As imagens
estão dentro dos próprios arquivos HTML, então não há pasta de imagens para subir.

## Publicar no GitHub (pelo navegador)

1. Entre em https://github.com/Cleber-Miguel/landing-page-tutoriais e faça login.
2. Descompacte o ZIP no seu computador.
3. No repositório, clique em **Add file** > **Upload files**.
4. Arraste para a janela o arquivo `index.html` e as três pastas
   (`guia-licenciamento`, `copilot-creditos`, `down-upgrade`). Arraste as pastas
   inteiras, para manter a estrutura. Este arquivo `.md` é opcional.
5. Embaixo, clique em **Commit changes**.
6. Vá em **Settings** > **Pages**. Em "Build and deployment", escolha
   **Deploy from a branch**, branch **main**, pasta **/ (root)**, e clique em **Save**.
7. Espere de 1 a 3 minutos e abra https://cleber-miguel.github.io/landing-page-tutoriais/

Se o upload recusar o `down-upgrade/index.html` (cerca de 1,1 MB), tente de novo
enviando só essa pasta. O limite do GitHub pelo navegador é de 25 MB por arquivo.

## Como conferir

- A página inicial abre e mostra os três cartões.
- Cada botão "Acessar Tutorial" abre o tutorial correspondente.
- Nos tutoriais, as abas e os passos abrem e fecham ao clicar.
- Nos tutoriais 2 e 3, as imagens aparecem em cada passo.

## Observações

- As páginas carregam fontes e estilos (Tailwind, Font Awesome, Google Fonts) da
  internet, como as originais. Precisam de conexão para ficar idênticas.
- O nome, o cargo e o e-mail que aparecem (Michele Souza Cezar,
  mcezar@softexpert.com) e o link do GitHub dela são os das páginas originais,
  mantidos de propósito. Se quiser trocar a autoria, é só pedir.
