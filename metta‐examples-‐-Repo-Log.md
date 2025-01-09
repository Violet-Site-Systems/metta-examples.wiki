`r format(Sys.Date(), "%Y-%m-%d")` 
`Current date: {{ "now" | date: "%B %d, %Y" }}`
`<script>`
  `const dateSpan = document.querySelector('[data-date]');`
  `const now = new Date();`
  `const formattedDate = now.toLocaleDateString();`
  `dateSpan.textContent = formattedDate;`
`</script>`