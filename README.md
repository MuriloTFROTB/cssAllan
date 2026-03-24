# cssAllan
# 🎨 Conceitos de CSS

## 📌 O que é CSS?

CSS (Cascading Style Sheets) é a linguagem usada para estilizar páginas HTML. Com ele podemos definir cores, tamanhos, espaçamentos, alinhamentos e deixar o site visualmente mais bonito.

---

## 🧩 CSS Interno

O CSS interno é escrito dentro do próprio arquivo HTML, usando a tag `<style>` dentro da tag `<head>`.

### Exemplo:

```html
<style>
  body {
    background-color: lightgray;
  }
</style>
```

👉 Esse tipo de CSS é útil para páginas simples ou exercícios.

---

## 🌐 CSS Externo

O CSS externo é feito em um arquivo separado (por exemplo: style.css) e conectado ao HTML.

### Exemplo:

```html
<link rel="stylesheet" href="style.css">
```

👉 Vantagens:

* Código mais organizado
* Pode ser reutilizado em várias páginas
* Facilita manutenção

---

## 🎯 Seletores CSS

Seletores são usados para escolher quais elementos do HTML serão estilizados.

---

### 1. Seletor Universal

Seleciona todos os elementos da página.

```css
* {
  margin: 0;
  padding: 0;
}
```

---

### 2. Seletor de Tag

Seleciona todas as tags do mesmo tipo.

```css
h1 {
  color: blue;
}
```

---

### 3. Seletor de Classe

Seleciona elementos com uma classe específica.

```css
.titulo {
  color: red;
}
```

👉 No HTML:

```html
<h1 class="titulo">Exemplo</h1>
```

---

### 4. Seletor de ID

Seleciona um único elemento.

```css
#principal {
  text-align: center;
}
```

👉 No HTML:

```html
<body id="principal">
```

---

### 5. Seletor Descendente

Seleciona elementos que estão dentro de outros.

```css
section p {
  color: green;
}
```

👉 Isso aplica estilo apenas aos `<p>` que estão dentro de `<section>`.

---

## ✅ Conclusão

O CSS é fundamental para deixar páginas bonitas e organizadas.
Os seletores permitem aplicar estilos de forma específica e eficiente.
