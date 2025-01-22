`<script>
  const dateSpan = document.querySelector('[data-date]');
  const now = new Date();
  const formattedDate = now.toLocaleDateString();
  dateSpan.textContent = formattedDate;
</script>`