Auxilium-Humanitarium-API wiki!

## Hapi Git Repositorium
- <https://github.com/HXL-CPLP/Auxilium-Humanitarium-API>

## Datum

- 📝💾🧮💾📝
  - [Google Spreadsheet HXL-CPLP-Vocab_Auxilium-Humanitarium-API](https://docs.google.com/spreadsheets/d/1ih3ouvx_n8W5ntNcYBqoyZ2NRMdaA0LRg5F9mGriZm4/edit#gid=470146486)

### Trānslātiōnem Memoriam specificationem `tm.hxl`
- 🚧⛑️🚧
  - <https://github.com/HXL-CPLP/forum/issues/58>

## L10N
<!-- 🗣️📝💾 Localization [neolatīnum; de ISO639-3:eng] 💾📝🗣️ -->
### L10N Minimum
> {% \_🗣️ `l10n_codicem` 🗣️\_ %}

#### Exemplum
- 💾
  - <code>{% \_🗣️ dominium_publicum_nomen 🗣️\_ %}</code>
- 📝
  - 🌐🗣️lat-Latn🗣️🌐
    - `Dominium publicum`
  - 🌐🗣️por-Latn🗣️🌐
    - `Domínio público`
  - 🌐🗣️eng-Latn🗣️🌐
    - `Public domain`
  - 🌐🗣️spa-Latn🗣️🌐
    - `Dominio público`
  - 🌐🗣️+++-++++🗣️🌐
    - -> **Google Spreadsheet HXL-CPLP-Vocab_Auxilium-Humanitarium-API**
      - 😊
### Exemplum, linguam: {% \_🗣️ `📝hapi_linguam📝` `l10n_codicem` `📝hapi_linguam📝` 🗣️\_ %}
- 💾
  - <code>{% \_🗣️ 📝lat-Latn📝 dominium_publicum_nomen 📝lat-Latn📝 🗣️\_ %}</code>
- 📝
  - 🌐🗣️lat-Latn🗣️🌐 ;  🌐🗣️por-Latn🗣️🌐; 🌐🗣️eng-Latn🗣️🌐; 🌐🗣️spa-Latn🗣️🌐; 🌐🗣️+++-++++🗣️🌐
    - `Dominium publicum`

### Exemplum, non-codicem

> **\_[por] Aviso: esta funcionalidade ainda não está implementada 100%. [por]\_**

- 💾
  - <code>{% \_🗣️ 👁️lat-Latn👁️ _👂Dominium publicum👂_ 👁️lat-Latn👁️ 🗣️\_ %}</code>
- 📝
  - 🌐🗣️lat-Latn🗣️🌐
    - `Dominium publicum`
  - 🌐🗣️por-Latn🗣️🌐
    - `Domínio público`
  - 🌐🗣️eng-Latn🗣️🌐
    - `Public domain`
  - 🌐🗣️spa-Latn🗣️🌐
    - `Dominio público`
  - 🌐🗣️+++-++++🗣️🌐
    - -> **Google Spreadsheet HXL-CPLP-Vocab_Auxilium-Humanitarium-API**
      - 😊

-----


## Filtrum Collēctiōnem
> Trivia:
> - 'filtrum' (Latine linguam)
>   - https://en.wiktionary.org/wiki/filtrum#Latin
>     - 'Filter' (Lingua Anglica)
>       - https://en.wiktionary.org/wiki/filter
> - 'Collēctiōnem' (Latine linguam)
>   - https://en.wiktionary.org/wiki/collectio#Latin

### Shopify Liquid

- <https://shopify.github.io/liquid/>

### Jekyll Liquid

- <https://jekyllrb.com/docs/liquid/>
  - <https://gist.github.com/JJediny/a466eed62cee30ad45e2>
  - TODO: \_[por]Adicionar outros exemplos de documentação rápida [por]\_

### Hapi

#### L10N
- Archīvum: `_plugins/jekyll_hapi_translationem.rb`

#### `bellum_json`
- Archīvum: `_plugins/jekyll_liquify.rb`
- alternātīvum: Jekyll `jsonify` https://jekyllrb.com/docs/liquid/filters/#data-to-json

**Exemplum I, .json**
```html
<!-- json exemplum -->
{{ site.data.hapi | bellum_json | xml_escape }}
```

**Exemplum II, .html**

```html
<!-- html exemplum -->
<pre>{{ site.data.hapi | bellum_json | xml_escape }}</pre>
```


#### `liquify`
- Archīvum: `_plugins/jekyll_liquify.rb`

```html
{{- site.data['mappam-situm'] | bellum_json | liquify -}}
```



<!--

# _[por]TODO: remover a partir daqui, esta parte é um rascunho[por]_

<h2>L10N</h2>

<h3>🗣️📝💾 Localization [neolatīnum; de ISO639-3:eng] 💾📝🗣️</h3>
<p>
  <dl>
    <dt>Padrão (usa informações do contexto)</dt>
    <dt>{% raw %}<code>{% _🗣️ L10N_ego_summarius 🗣️_ %}</code>{% endraw %}</dt>
    <dd><output>...</output></dd>

    <dt>Explicitamente escreva em por-Latn, independente do contexto da página</dt>
    <dt>{% raw %}<code>{% \_🗣️ 📝por-Latn📝 L10N_ego_summarius 📝por-Latn📝 🗣️\_ %}</code>{% endraw %}</dt>
    <dd><output>...</output></dd>

    <dt>Imprima no idioma do contexto, porém a variável de entrada é spa-Latn, não um código</dt>
    <dt>{% raw %}<code>{% _🗣️ 👁️spa-Latn👁️ Idioma español (Alfabeto latino) 👁️spa-Latn👁️ 🗣️_ %}</code>{% endraw %}</dt>
    <dd><output>{% _🗣️ 👁️spa-Latn👁️ Idioma español (Alfabeto latino) 👁️spa-Latn👁️ 🗣️_ %}</output></dd>

    <dt>Conversa de spa-Latn para por-Latn</dt>
    <dt>{% raw %}<code>{% _🗣️ 📝por-Latn📝 👁️spa-Latn👁️ Idioma español (Alfabeto latino) 👁️spa-Latn👁️ 📝por-Latn📝 🗣️_ %}</code>{% endraw %}</dt>
    <dd><output>{% _🗣️ 📝por-Latn📝 👁️spa-Latn👁️ Idioma español (Alfabeto latino) 👁️spa-Latn👁️ 📝por-Latn📝 🗣️_ %}</output></dd>

  </dl>
</p>
<h3>🔎🐛💾Vēnandum īnsectum 💾🐛🔍</h3>
<p>
  <dl>

    <dt>Exemplum I</dt>
    <dt>{% raw %}<code>{% _🗣️ 🔎🐛🔍 🔎🆘🔍 L10N_ego_summarius 🔎🆘🔍 🔎🐛🔍 🗣️_ %}</code>{% endraw %}</dt>
    <dd><output>(...)</output></dd>
    <dt>Exemplum II</dt>
    <dt>{% raw %}<code>{% _🗣️ 🔎🐛🔍 👁️spa-Latn👁️ 📝por-Latn📝 Idioma español (Alfabeto latino) 📝por-Latn📝 👁️spa-Latn👁️ 🔎🐛🔍 🗣️_ %}</code>{% endraw %}</dt>
    <dd><output>TODO: implementar caso mais complexo (de idioma, nao apenas de código)</output></dd>

    <dt>Exemplum III</dt>
    <dt>_[por]Strings padrões de software (não deve ser usado para testes externos)[por]_</dt>
    <dd><output>{% _ I18N_إختبار_טעסט_测试_테스트_испытание_I18N _ %}</output></dd>
  </dl>
</p>
<h3>Debug context</h3>
<p>
  <dl>

    <dt>{% raw %}<code>{% __🆘__ %}</code>{% endraw %}</dt>
    <dd><output>{% __🆘__ %}</output></dd>

  </dl>
</p>
<p>
  <dl>

    <dt>{% raw %}<code>{% assign ego = '🆘' %}{% _🗣️ L10N_ego_summarius 🗣️_ %}{% assign ego = '' %}</code>{% endraw %}</dt>
    <dd><output>{% assign my_variable = false %}</output></dd>
    <dd><output>{% assign ego = '🆘' %}{% _🗣️ L10N_ego_summarius 🗣️_ %}{% assign ego = '' %}</output></dd>
  </dl>
</p>

<h2>Emoji (uso interno do CPLP para decidir os comandos)</h2>

{% raw %}
<ul>
  <li>🗣️ https://emojipedia.org/speaking-head/</li>
  <li>🖊️ https://emojipedia.org/pen/</li>
  <li>✏️ https://emojipedia.org/pencil/</li>
  <li>📝 https://emojipedia.org/memo/</li>
  <li>📣 https://emojipedia.org/megaphone/</li>
  <li>🔈 https://emojipedia.org/speaker-low-volume/</li>
  <li>🔉 https://emojipedia.org/speaker-medium-volume/</li>
  <li>🔊 https://emojipedia.org/speaker-high-volume/</li>
  <li>🔇 https://emojipedia.org/muted-speaker/</li>
  <li>👁️ https://emojipedia.org/eye/</li>
  <li>👀 https://emojipedia.org/eyes/</li>
  <li>🔍 https://emojipedia.org/magnifying-glass-tilted-left/</li>
  <li>🔎 https://emojipedia.org/magnifying-glass-tilted-right/</li>
  <li>🐛 https://emojipedia.org/bug/</li>
  <li>🚫 https://emojipedia.org/prohibited/</li>
</ul>
<p>
  https://blog.emojipedia.org/unicode-behind-the-curtain/
</p>
<p>
  https://blog.emojipedia.org/whatsapps-new-refugee-nation-flag/
</p>
<p>
  <img style="max-width: 600px;"src="https://blog.emojipedia.org/content/images/size/w2000/2017/04/xkcd-emoji.jpeg">
</p>
<pre>
  // Padrão (usa informações do contexto)
  {% _🗣️ L10N_ego_summarius 🗣️_ %}

  // Explicitamente escreva em por-Latn, independente do contexto da página
  {% _🗣️ 📝por-Latn📝 L10N_ego_summarius 📝por-Latn📝 🗣️_ %}

  // Imprima no idioma do contexto, porém a variável de entrada é spa-Latn, não um código
  {% _🗣️ 👁️spa-Latn👁️ Idioma español (Alfabeto latino) 👁️spa-Latn👁️ 🗣️_ %}

  // Conversa de spa-Latn para por-Latn
  {% _🗣️ 📝por-Latn📝 👁️spa-Latn👁️ Idioma español (Alfabeto latino) 👁️spa-Latn👁️ 📝por-Latn📝 🗣️_ %}
  {% _🗣️ 👁️spa-Latn👁️ 📝por-Latn📝 Idioma español (Alfabeto latino) 📝por-Latn📝 👁️spa-Latn👁️ 🗣️_ %}

  /// Debug habilitado
  {% _🗣️🔍🐛 L10N_ego_summarius 🐛🔍🗣️_ %}
  {% _🗣️🔎🐛 L10N_ego_summarius 🐛🔎🗣️_ %}
  {% _🗣️🔎🐛 L10N_ego_summarius 🐛🔍🗣️_ %}

  (...)
  {% _🗣️ 🔎🐛🔍 👁️spa-Latn👁️ 📝por-Latn📝 Idioma español (Alfabeto latino) 📝por-Latn📝 👁️spa-Latn👁️ 🔎🐛🔍 🗣️_ %}

  (...)
  // Inverso de debug (tente tolerar errors o máximo possível)
  // Talvez usar para proteger alterações novas em produção com termos que sabe que vão falhar
  {% _🗣️🔇 L10N_ego_summarius 🔇🗣️_ %}

</pre>
{% endraw %}

-->

