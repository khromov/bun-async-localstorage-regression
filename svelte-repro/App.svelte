<script>
  import Card from './Card.svelte';
</script>

<!-- Several async children render concurrently within one render(), and the
     harness also runs renders concurrently — concurrency that makes Bun 1.4.0
     drop Svelte's render-context AsyncLocalStorage quickly and reliably. -->
{#each [0, 1, 2, 3] as i (i)}
  <Card />
{/each}
