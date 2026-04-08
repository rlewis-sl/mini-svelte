<script>
  let count = $state(0);
</script>

<main>
  <h1>Hello from mini-svelte!</h1>
  <button onclick={() => count++}>
    Count: {count}
  </button>
</main>

<style>
  main {
    font-family: sans-serif;
    text-align: center;
    padding: 2rem;
  }

  button {
    font-size: 1rem;
    padding: 0.5rem 1rem;
    cursor: pointer;
  }
</style>
