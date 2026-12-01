# Unidade 6 · Frameworks CSS e interfaces web

**CEUB · Desenvolvimento de Interface · Análise e Desenvolvimento de Sistemas**  
**Profa. Kadidja Valéria · Aula prática para iniciantes (2h30)**

## 1. Comece no papel

Você vai criar uma página que recebe duas notas e informa a média e a situação do estudante. Cada nota pode ir de 0 a 10. Para esta atividade, a partir de **7,0** a situação é **Aprovado**. Abaixo de 7,0, é **Em recuperação**.

Exemplo com as notas **8 e 6**:

1. Some as notas. **8 + 6 = 14**.
2. Divida por dois. **14 ÷ 2 = 7**.
3. Compare com a regra. A mensagem será **Média 7,0 · Aprovado**.

**Sua vez:** calcule no papel a média de **5 e 7**. Escreva a mensagem que espera ver na página.

## 2. Conheça as ferramentas

| Ferramenta | O que faz nesta aula |
|---|---|
| HTML | Define o título, os campos de nota e o botão. |
| Bootstrap | Framework CSS que oferece classes prontas para estilizar o botão e ajustar o layout ao tamanho da tela. |
| Vue | Guarda o que você digita, chama a função de cálculo e mostra o resultado. |

## 3. Monte a calculadora por etapas

Crie uma pasta chamada `calculadora-media` e, dentro dela, um arquivo `index.html`. Use o código completo da próxima seção como referência. Após cada etapa, salve o arquivo e atualize a página no navegador. O exemplo precisa de acesso à internet para carregar Bootstrap e Vue.

1. **Formulário.** Comece pela estrutura HTML e pelo conteúdo de `<main>`. Abra o arquivo e confira se os campos **Nota 1**, **Nota 2** e o botão **Calcular** aparecem. O cálculo entra na etapa 4.
2. **Aparência.** Adicione o link do Bootstrap no `<head>`. Confira o estilo dos campos (`form-control`) e do botão (`btn btn-primary`). Diminua a janela. As classes `col-12 col-md-6` fazem cada campo ocupar toda a linha em telas estreitas e metade a partir de 768 px.
3. **Valores digitados.** Adicione os scripts Vue antes de `</body>` e copie o bloco `data()`. Ele guarda as duas notas e a mensagem. Com `v-model.number="nota1"`, o Vue guarda o número digitado na variável `nota1`. Para verificar, escreva temporariamente `{{ nota1 }}` em um parágrafo dentro de `<main>`. Digite 8 e confira se 8 aparece.
4. **Envio e cálculo.** Complete o bloco `methods`. O formulário chama `calcular` ao ser enviado, e `.prevent` impede que a página recarregue. O `if` verifica se a média alcançou 7. Confira o resultado com 8 e 6 e retire o parágrafo temporário.
5. **Validação.** Veja se os dois campos têm `required`, `min="0"`, `max="10"` e `step="any"`. Teste com um campo vazio e com 11. Por último, altere uma nota depois de calcular e observe se `@input="limpar"` apagou a mensagem anterior.

## 4. Código completo de index.html

```html
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Calculadora de Média</title>
  <link rel="stylesheet"
        href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/css/bootstrap.min.css">
</head>
<body>
  <main id="app" class="container py-4">
    <h1>Calculadora de Média</h1>
    <p>Informe duas notas de 0 a 10. Os dois campos são obrigatórios.</p>

    <form class="row g-3" @submit.prevent="calcular">
      <div class="col-12 col-md-6">
        <label for="nota1" class="form-label">Nota 1</label>
        <input id="nota1" class="form-control" type="number"
               min="0" max="10" step="any" required
               v-model.number="nota1" @input="limpar">
      </div>

      <div class="col-12 col-md-6">
        <label for="nota2" class="form-label">Nota 2</label>
        <input id="nota2" class="form-control" type="number"
               min="0" max="10" step="any" required
               v-model.number="nota2" @input="limpar">
      </div>

      <div class="col-12">
        <button type="submit" class="btn btn-primary">Calcular</button>
      </div>
    </form>

    <p class="mt-3" role="status">{{ resultado }}</p>
  </main>

  <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
  <script>
    Vue.createApp({
      data() {
        return {
          nota1: '',
          nota2: '',
          resultado: ''
        }
      },
      methods: {
        limpar() {
          this.resultado = ''
        },
        calcular() {
          const media = (this.nota1 + this.nota2) / 2
          let situacao = 'Em recuperação'
          if (media >= 7) {
            situacao = 'Aprovado'
          }
          const mediaFormatada = media.toLocaleString('pt-BR', {
            minimumFractionDigits: 1,
            maximumFractionDigits: 20
          })
          this.resultado = 'Média ' + mediaFormatada + ' · ' + situacao
        }
      }
    }).mount('#app')
  </script>
</body>
</html>
```

## 5. Teste em dupla

| Entrada ou ação | Resultado esperado | O que observamos |
|---|---|---|
| 8 e 6 | Média 7,0 · Aprovado | |
| 6,5 e 7 | Média 6,75 · Em recuperação | |
| 0 e 10 | Média 5,0 · Em recuperação | |
| 11 e 8 | O navegador indica que 11 excede o limite. | |
| Primeiro campo vazio e 8 | O navegador solicita o preenchimento. | |
| Alterar uma nota depois de calcular | A mensagem anterior desaparece. | |
| Diminuir e ampliar a janela | Os campos passam de uma coluna para duas a partir de 768 px. | |

Para digitar decimais, use o separador aceito pelo navegador.

## 6. Entrega no GitHub

Publiquem um repositório por dupla com `index.html`, `README.md` e uma captura da janela estreita. No README, preencham os tópicos abaixo.

- **Integrantes** — nomes completos.
- **Como executar** — passos para abrir a página.
- **Testes** — resultados observados na tabela.
- **Responsividade** — captura em tela estreita e descrição do que mudou na tela larga.

## 7. Fechamento individual

React é uma biblioteca para construir interfaces. Angular é um framework para aplicações web. Assim como Vue, ambos permitem ligar campos a dados, tratar o envio e atualizar o resultado. A regra de cálculo pode ser reaproveitada nas três ferramentas.

**Responda:** qual classe do Bootstrap ajudou a organizar os campos? Qual instrução do Vue chamou o cálculo ao enviar o formulário?

[Slides da aula](https://chatgpt.com/space/page_293a08e090b48191a53c1b8da3cbaa06)
