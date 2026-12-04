# Contribuição

Obrigado pelo interesse em melhorar o Placar de Bozó. Este guia explica como rodar o projeto, os padrões adotados e como publicar.

## Rodando localmente

Não há dependências nem build. Basta servir a pasta por HTTP, porque o service worker não funciona com `file://`:

```bash
git clone https://github.com/SchmittBR/boz-.git
cd boz-
python3 -m http.server 8000
```

Abra `http://localhost:8000`. Para testar como no celular, use o modo responsivo do navegador (390 × 844).

> Durante o desenvolvimento, o service worker pode servir uma versão antiga. No Chrome, use **DevTools → Application → Service Workers → Update on reload**.

## Padrões do código

- **Arquivo único**: HTML, CSS e JavaScript ficam em `index.html`. Cada seção da tela tem seu `<style>` logo antes do HTML.
- **Sem dependências externas**, além da fonte.
- **Segurança**: todo texto vindo do usuário ou de um backup passa por `esc()` antes de entrar no HTML. Não use `innerHTML` com dados sem escapar.
- **Armazenamento**: acesse o `localStorage` sempre pelas funções `lsGet` e `lsSet`, que tratam erros.
- **Acessibilidade**: botões com no mínimo 44px de altura, `aria-label` em botões só com ícone, foco visível, contraste adequado nos dois temas.
- **Mobile**: teste com 360px de largura, com o celular deitado e com a opção de texto maior.
- **Idioma**: textos da interface em português do Brasil, frases curtas e diretas.

## Checklist antes de publicar

- [ ] Partida completa com 2 ou mais jogadores, pelo modo Vez e pelo modo Tabela.
- [ ] Desfazer, empate, desempate no dado e revanche.
- [ ] Salvar, apagar, exportar e importar o histórico.
- [ ] Funcionamento offline: abrir, ativar o modo avião e recarregar.
- [ ] Nenhum erro no console.
- [ ] Constante `V` em `sw.js` incrementada.
- [ ] `CHANGELOG.md` atualizado.

## Commits

Mensagens no imperativo, em português, descrevendo o efeito:

```
Adiciona desempate por casas riscadas
Corrige cálculo da Seguida com dados repetidos
Atualiza documentação de instalação
```

## Publicando uma versão

1. Atualize `CHANGELOG.md` e a constante `V` em `sw.js`.
2. Faça commit e push na `main`. O GitHub Pages publica sozinho em 1 ou 2 minutos.
3. Crie uma tag e uma release:
   ```bash
   git tag v2.1.0
   git push origin v2.1.0
   ```

## Reportando problemas

Abra uma [issue](https://github.com/SchmittBR/boz-/issues/new/choose) usando o modelo de bug ou de sugestão.
