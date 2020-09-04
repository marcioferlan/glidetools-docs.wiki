### analytics/counter

Cria um contador de acessos para o identificador informado.

**URL base**
```css
@import '//analytics.glidetools.ml/:app/counter?id=:id'
```

| Propriedade | Valor | Descrição |
| - | :-: | - |
| `app` | Texto | (Obrigatório) Identificador do seu aplicativo Glide (ex: ritual) |
| `id` | Texto | (Obrigatório) Identificador do contador de acessos (ex: Home) |

**IMPORTANTE:** 
1. O identificador do app deve corresponder ao seu app, pois será validado pelo script no lado do servidor.
2. Para não alterar os contadores do seu app enquanto estiver desenvolvendo, os acessos originados a partir do editor do Glide serão contados à parte do seu aplicativo real.

**Exemplos:**

- Criar um contador de visitas para a tela inicial do aplicativo da Ritual
```css
@import '//analytics.glidetools.ml/ritual/counter?id=Home
```

- Criar um contador de visitas para um produto anunciado no aplicativo da Ritual
```css
@import '//analytics.glidetools.ml/ritual/counter?id=6w9MJR4xRWaYkuoHcoKWWA'
```

**Código no Rich Text**

```html
<span id="contador">Total de acessos:</span>
<style>@import '//analytics.glidetools.ml/ritual/counter?id=Home'</style>
```

**Observações:**
- O texto a ser usado como label do contador pode ser alterado livremente (ex: Total de acessos, Total de visitas, etc)
- Caso deseje alterar a cor ou tamanho da fonte utilizada para o contador, basta utilizar a tag HTML `<font>`

Exemplo:
```html
<font size="1" color="red"><span id="contador">Total de acessos:</span></font>
```